<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">自定义 Resource、场景实例化与输入系统</h1>
          <p class="text-sm text-slate-500 mt-1">用 .tres 数据驱动武器与子弹，用 InputMap + Input 统一键鼠手柄输入</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第4节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. Resource 是什么 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span> 从脚本到数据：Resource 是什么 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 前面几节我们写的脚本都挂在节点上（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Node</code>）， 它们代表「场景里存在的东西」：玩家、敌人、摄像机、子弹。 但游戏里还有另一类东西——<strong>数据</strong>：一把剑的伤害、冷却、子弹速度、图标； 一个技能的耗蓝与描述；一份关卡配置。这些东西不需要每帧更新，只需要被读取、被复用、被编辑器编辑。 Godot 为它们准备的基类就是 <strong>Resource</strong>。 </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Node（节点）</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Resource（资源）</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200">职责</td> <td class="px-4 py-2 border border-slate-200">行为 + 生命周期（进入/离开场景树）</td> <td class="px-4 py-2 border border-slate-200">纯数据 + 少量计算属性</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">是否在场景树中</td> <td class="px-4 py-2 border border-slate-200">是，有 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code></td> <td class="px-4 py-2 border border-slate-200">否，不参与帧循环</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">磁盘文件</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">.tscn</code>（场景）/ <code class="bg-slate-100 px-1 rounded text-xs font-mono">.cs</code>（脚本）</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">.tres</code>（文本）/<code class="bg-slate-100 px-1 rounded text-xs font-mono">.res</code>（二进制）</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">能否在 Inspector 编辑</td> <td class="px-4 py-2 border border-slate-200">能（节点属性）</td> <td class="px-4 py-2 border border-slate-200">能（<code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code> 字段）</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">复用方式</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code> 生成新实例</td> <td class="px-4 py-2 border border-slate-200">默认<strong>共享同一份实例</strong>，需要独立时 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Duplicate(true)</code></td> </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 路径前缀 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">res://</code> 指向项目根目录（<code class="bg-slate-100 text-cyan-700 px-1 px-1.5 py-0.5 rounded text-xs font-mono">project.godot</code> 所在目录）。 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">res://data/weapons/sword.tres</code> 就是项目根下 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">data/weapons/sword.tres</code> 这个文件，大小写敏感，且导出后是只读的。 </p>

        <div class="mb-4">
          <Code language="text" :code="projectTree" title="📁 典型项目结构" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 自定义 Resource ≈ 前端项目里的 <strong>一份 JSON 配置 + TypeScript 类型定义</strong>： 你在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">sword.tres</code> 里填数值，就像在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">weapons.json</code> 里写配置； <code class="bg-purple-100 px-1 rounded text-xs font-mono">[Export]</code> 字段 ≈ 一个带类型的 schema， Godot 编辑器会自动给你生成表单（相当于白送的 JSON Schema 校验 + 可视化编辑）。 区别在于前端配置是死数据，而 Resource 可以挂 C# 方法、还能用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Duplicate()</code> 做结构化克隆（类似 <code class="bg-purple-100 px-1 rounded text-xs font-mono">structuredClone()</code>）。 </p> </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Custom Resource 就像 Go 后端里定义了一个配置结构体 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type WeaponConfig struct { Damage int; Cooldown float64 }</code>， 再把 JSON/YAML 反序列化进去；<code class="bg-teal-100 px-1 rounded text-xs font-mono">GD.Load</code> ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">os.ReadFile</code> + <code class="bg-teal-100 px-1 rounded text-xs font-mono">json.Unmarshal</code>， 只不过 Godot 的「JSON」是体积更小、还能引用其他资源路径的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">.tres</code>。 另外要注意：Go 里共享指针修改会影响所有持有者，Godot 默认的 Resource 也是这样—— 所以这里的「深拷贝」思维和 Go 里拷贝 map/slice 一模一样。 </p> </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> Node 像厨房里<strong>正在干活的厨师和设备</strong>（会动、会消耗时间）， Resource 像一本<strong>菜谱卡</strong>：写着「这道菜要多少克盐、炒几分钟」。 你可以把同一张菜谱卡交给十个厨师看（共享），也可以给某个厨师复印一张 （<code class="bg-orange-100 px-1 rounded text-xs font-mono">Duplicate</code>）让他在复印件上写「今天少放盐」—— 如果直接在那张公共菜谱卡上乱改，所有厨师都会跟着变咸。 </p> </aside>
      </section>

      <!-- 2. 自定义 Resource -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span> 自定义 Resource：WeaponData + .tres 资源文件 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 定义一个自定义资源只需要三步：继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Resource</code>、 加上 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[GlobalClass]</code> 特性、 给需要保存的字段加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Export]</code>。 <strong>类必须是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code></strong>—— Godot 的源码生成器会为它生成配套代码，少了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code> 编译直接失败。 </p>

        <div class="mb-4">
          <Code language="csharp" :code="weaponDataCode" title="WeaponData.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[GlobalClass]</code>：让这个类出现在编辑器「新建资源」对话框里，并且可以在 Inspector 中直接选择类型。没有它，编辑器不认识你的自定义资源类型。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Export]</code>：只有加了这个特性的字段/属性才会被序列化进 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.tres</code>、才能在 Inspector 里编辑。普通属性的值在加载时会回到 C# 默认值。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Export(PropertyHint.Range, "...")]</code>：给数值加上滑条和范围限制，策划改配置时不容易填出离谱的值。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>只读计算属性（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">DamagePerSecond</code>）不需要 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code>，但可以写在资源类里，调用方用起来更自然。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">在编辑器里创建 .tres</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">先让 C# 项目编译一次（Godot 顶部「构建」按钮或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet build</code>），新的资源类型才会注册进编辑器。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">在 FileSystem 面板右键 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://data/weapons</code> → 新建资源（New Resource）→ 搜索并选择 <strong>WeaponData</strong>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">命名为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sword.tres</code> 保存；选中它，在 Inspector 里填数值，并把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bullet.tscn</code> 拖到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletScene</code> 槽位。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">需要第二把武器？再建一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">wand.tres</code> 即可，<strong>代码一行不用改</strong>。</span> </li>
        </ol>

        <p class="text-slate-600 mb-2 leading-relaxed">生成的 <strong>sword.tres</strong> 本质是一个文本文件，展开来看长这样：</p>
        <div class="mb-4">
          <Code language="text" :code="tresCode" title="res://data/weapons/sword.tres" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 你看到的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ext_resource</code> 就是对脚本和子弹场景的<strong>引用</strong>—— <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 不仅能存数字字符串，还能存对别的资源的引用， 这让「武器数据 → 子弹场景」可以完全在编辑器里连线完成。 </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：.tres 靠脚本路径绑定类型，建好资源后别随便移动/重命名脚本</strong><br/> 即使你加了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[GlobalClass]</code>， <code class="bg-amber-100 px-1 rounded text-xs font-mono">.tres</code> 内部记录的仍然是脚本文件路径 （如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">res://scripts/data/WeaponData.cs</code>）。 如果在文件系统里把脚本拖到别的文件夹或改了文件名，已有资源会变成「找不到脚本」的损坏状态。 需要调整时，先在编辑器里移动脚本（Godot 会尝试更新引用），或者重新指定资源的 Script。</p> </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong> <code class="bg-blue-100 px-1 rounded text-xs font-mono">.tres</code> 是纯文本，很适合提交 Git、看 diff； 体积大或数据特别复杂时，编辑器也支持保存为二进制 <code class="bg-blue-100 px-1 rounded text-xs font-mono">.res</code>。 新手阶段统一用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">.tres</code> 就够，文本更利于排查问题。</p> </aside>
      </section>

      <!-- 3. 加载、保存与共享陷阱 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span> 资源加载、保存与「共享陷阱」 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 把资源读进代码有几种 API，各有适用场景。先看一张速查表： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">失败 / 注意</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GD.Load&lt;T&gt;(path)</td> <td class="px-4 py-2 border border-slate-200">最常用的泛型加载，内部就是 ResourceLoader.Load</td> <td class="px-4 py-2 border border-slate-200">失败返回 null 并在输出面板打印红色错误</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ResourceLoader.Load&lt;T&gt;(path, ...)</td> <td class="px-4 py-2 border border-slate-200">可指定缓存模式（Reuse / Ignore / Replace 等）</td> <td class="px-4 py-2 border border-slate-200">同样失败返回 null</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ResourceLoader.Exists(path)</td> <td class="px-4 py-2 border border-slate-200">加载前检查文件是否存在</td> <td class="px-4 py-2 border border-slate-200">可选第二参数做类型提示；只查存在不加载</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ResourceSaver.Save(res, path)</td> <td class="px-4 py-2 border border-slate-200">把 Resource 对象写回 .tres / .res 文件</td> <td class="px-4 py-2 border border-slate-200">返回 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Error</code>，要检查是否 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Error.Ok</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">res.Duplicate(subresources)</td> <td class="px-4 py-2 border border-slate-200">复制一份资源；<code class="bg-slate-100 px-1 rounded text-xs font-mono">true</code> 表示连子资源一起深拷贝</td> <td class="px-4 py-2 border border-slate-200">返回 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Resource</code>，需要强转回具体类型</td> </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 下面这个示例把加载、检查、共享修改、深拷贝、保存串成一条线。 注意观察第 4 步和第 5 步的对比。 </p>

        <div class="mb-4">
          <Code language="csharp" :code="resourceDemoCode" title="ResourceLibrary.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="text" :code="resourceDemoOutput" title="📟 输出" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">执行流程：GD.Load 背后发生了什么</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>把 <code class="bg-slate-100 px-1 rounded text-xs font-mono">res://...</code> 路径转换成实际文件位置；</li>
          <li>先查引擎的<strong>资源缓存</strong>（ResourceCache）：如果已经加载过且缓存模式是默认的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Reuse</code>，直接返回<strong>同一个对象实例</strong>；</li>
          <li>缓存没有命中：读取 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.tres</code> 内容，实例化脚本类 <code class="bg-slate-100 px-1 rounded text-xs font-mono">WeaponData</code>；</li>
          <li>把 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code> 字段的值写进去（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Damage = 18</code>），并解析其中的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ext_resource</code> 引用；</li>
          <li>对象放进缓存，返回给调用方。此后<strong>所有</strong>再次加载同一路径的代码拿到的都是它。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed"> 这就是「共享」的根源。第 4 步的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sword.Damage = 999</code> 修改的是缓存里那唯一一份对象，所以紧接着 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code> 读到的也是 999。而 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 用序列化再反序列化的方式造了一份全新对象（连它引用的子 Resource 也复制），改副本不会影响原件。 </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CacheMode</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">行为</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">使用场景</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Reuse（默认）</td> <td class="px-4 py-2 border border-slate-200">命中缓存就返回同一实例</td> <td class="px-4 py-2 border border-slate-200">绝大多数只读配置</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Ignore</td> <td class="px-4 py-2 border border-slate-200">不用缓存，从磁盘重新加载一个新实例（缓存里的旧对象不动）</td> <td class="px-4 py-2 border border-slate-200">调试/热重载配置，或需要独立可变实例</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Replace</td> <td class="px-4 py-2 border border-slate-200">重新加载并替换缓存中的对象</td> <td class="px-4 py-2 border border-slate-200">少用，容易让旧引用与新引用不一致</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">IgnoreDeep / ReplaceDeep</td> <td class="px-4 py-2 border border-slate-200">连子资源也强制重载，开销更大</td> <td class="px-4 py-2 border border-slate-200">极少使用</td> </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 警告：千万别在运行时直接改共享 Resource！</strong><br/> 玩家捡到「攻击 +2」的 Buff，如果你写的是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_weapon.Damage += 2</code> 而 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_weapon</code> 是直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Load</code> 来的， 那么<strong>所有</strong>持有这把武器的敌人、商店预览、下一局新开局都会一起变强，而且这个改动还会残留在当前运行会话的缓存里。 规则是：<strong>模板资源只读，运行时可变数值一律 Duplicate(true) 一份私有副本</strong>。 </p> </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 警告：导出后的游戏里 res:// 是只读的</strong><br/> 在编辑器里运行时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">ResourceSaver.Save</code> 可以写进 <code class="bg-amber-100 px-1 rounded text-xs font-mono">res://</code>； 但打包导出后，<code class="bg-amber-100 px-1 rounded text-xs font-mono">res://</code> 位于只读的 PCK 包中，写入会失败。 玩家存档、运行时生成的配置请保存到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">user://</code> （如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">user://saves/weapon.tres</code>）， 才是系统给每个玩家分配的<strong>可写</strong>目录。 </p> </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong> 把资源分成两类——「模板/定义」（武器基础数值、技能表）永远只读，可放心 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GD.Load</code> + 共享； 「运行时状态」（玩家当前武器、强化后的数值）在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready</code> 里 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Duplicate(true)</code> 成私有副本再修改。 加载前用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ResourceLoader.Exists</code> 做保护， 保存后用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">err == Error.Ok</code> 判断结果并打印错误，别静默失败。 </p> </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong> <code class="bg-blue-100 px-1 rounded text-xs font-mono">Duplicate(true)</code> 中的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">true</code> 是 <strong>subresources</strong> 参数：如果 WeaponData 里还嵌了其他自定义 Resource 字段， <code class="bg-blue-100 px-1 rounded text-xs font-mono">true</code> 会把子资源一并复制； <code class="bg-blue-100 px-1 rounded text-xs font-mono">false</code> 只复制外层，子资源仍共享。 对于只有一个数值字段的资源，两者差异不明显；一旦有嵌套资源，务必传 <code class="bg-blue-100 px-1 rounded text-xs font-mono">true</code>。</p> </aside>
      </section>

      <!-- 4. PackedScene 实例化 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span> PackedScene 场景实例化：把预制体变成真正的节点 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.tscn</code> 场景文件在磁盘上叫 <strong>PackedScene</strong>——它是「打包好的场景蓝图」，不是活的节点。 想让它出现在游戏里，必须调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Instantiate()</code> 生成节点实例，再用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddChild()</code> 挂进场景树。 子弹、敌人、掉落物、特效、飘字，全部走这套流程。 </p>

        <p class="text-slate-600 mb-4 leading-relaxed"> 最常见的写法是把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code> 作为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 属性，在 Inspector 里直接拖入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bullet.tscn</code>—— 这样不用硬编码路径，换预制体也不用改代码。 </p>

        <div class="mb-4">
          <Code language="csharp" :code="sceneSpawnerCode" title="BulletSpawner.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 几个关键方法逐个拆开看： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">scene.Instantiate&lt;T&gt;()</td> <td class="px-4 py-2 border border-slate-200">生成新节点实例并直接转成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">T</code>（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Bullet</code>）；泛型不匹配会在运行时报错，类型写对很省事</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AddChild(node)</td> <td class="px-4 py-2 border border-slate-200">把节点挂进场景树。<strong>进树之后</strong>才会触发 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code>、才会显示、才参与物理/输入</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">QueueFree()</td> <td class="px-4 py-2 border border-slate-200">请求在当前帧结束时安全删除节点。比 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Free()</code> 安全，推荐一律用它</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetTree().CurrentScene</td> <td class="px-4 py-2 border border-slate-200">当前正在运行的根场景节点。把子弹挂在它下面，子弹就不会跟着发射者移动</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GD.Load&lt;PackedScene&gt;(path)</td> <td class="px-4 py-2 border border-slate-200">按 <code class="bg-slate-100 px-1 rounded text-xs font-mono">res://</code> 路径加载场景。可缓存到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">static</code> 字段避免每次查找</td> </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="sceneCacheCode" title="SceneCache.cs（可选：静态缓存工具）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 静态缓存的意义：引擎本身对 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code> 已经做了资源缓存，所以每次调用返回的是同一个 PackedScene 对象，不会重复读磁盘； 但「字符串路径 → 缓存查找」仍有开销，且 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code> 在路径错误时会打印错误日志。<strong>高频生成</strong>（每帧几发子弹）时把 PackedScene 存成字段/静态字段更干净。 </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> <code class="bg-purple-100 px-1 rounded text-xs font-mono">PackedScene</code> ≈ React 里的组件定义（函数/类）， <code class="bg-purple-100 px-1 rounded text-xs font-mono">Instantiate()</code> ≈ 调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;Bullet /&gt;</code> 渲染出一个组件实例， <code class="bg-purple-100 px-1 rounded text-xs font-mono">AddChild()</code> ≈ 把元素真正挂到 DOM 树上（挂载前不显示、不跑 effect）， <code class="bg-purple-100 px-1 rounded text-xs font-mono">QueueFree()</code> ≈ 卸载组件（等当前渲染周期结束再清理，类似 Vue 的 nextTick 异步移除）。 而 <code class="bg-purple-100 px-1 rounded text-xs font-mono">[Export] PackedScene</code> 就像 props 里接收一个组件类型，父组件决定用哪种子弹。 </p> </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> <code class="bg-orange-100 px-1 rounded text-xs font-mono">.tscn</code> 是月饼模具， <code class="bg-orange-100 px-1 rounded text-xs font-mono">Instantiate()</code> 是拿模具压出一块新月饼， <code class="bg-orange-100 px-1 rounded text-xs font-mono">AddChild()</code> 是把月饼放进烤盘。 模具只有一个（PackedScene），但你可以压出成百上千块月饼（实例）， 每一块都可以单独撒芝麻（设置 <code class="bg-orange-100 px-1 rounded text-xs font-mono">Damage</code>、位置）， 互不影响。<code class="bg-orange-100 px-1 rounded text-xs font-mono">QueueFree()</code> 则是把被吃掉的月饼从烤盘拿走。 </p> </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 警告：只 Instantiate 不 AddChild = 孤儿节点</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">Instantiate()</code> 得到的节点<strong>不在场景树里</strong>： 看不见、<code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code>/<code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 都不会执行、 物理碰撞也不生效，而且没有父节点管理时容易泄漏。 反过来，<strong>进树之前不要调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GlobalPosition</code></strong>： 全局坐标依赖场景树里的父变换，正确顺序永远是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AddChild(bullet)</code> → 再设 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bullet.GlobalPosition = ...</code>。 </p> </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 警告：子弹别挂在玩家节点下面</strong><br/> 如果写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AddChild(bullet)</code> 而不指定父节点， 子弹会成为玩家的子节点——玩家移动/旋转时子弹跟着走，左上角坐标还会随玩家变化，看起来像「子弹粘在枪口上」。 平面射击游戏通常把子弹挂到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTree().CurrentScene</code>； 如果需要子弹随某个区域一起销毁，也可以加到关卡容器节点下，但要明确知道父子变换关系。 </p> </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong> 高频生成／销毁弹幕时，真正常见的瓶颈不是 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Instantiate</code> 本身， 而是 <code class="bg-blue-100 px-1 rounded text-xs font-mono">QueueFree</code> 后的内存分配抖动。 等基础功能跑通后，可以引入简单的<strong>对象池</strong>：子弹死亡时隐藏并放回列表，下次复用。 现阶段先用「生成 → 销毁」把逻辑写对，过早优化反而容易出 bug。</p> </aside>
      </section>

      <!-- 5. InputMap 与 Input 单例 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span> InputMap 与 Input 单例：统一键鼠手柄 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 直接判断「按了 D 键」是新手常见的坏习惯：换键位要改代码、手柄没法用、不支持重绑定。 Godot 的做法是<strong>动作（Input Action）</strong>： 先在项目设置里给「动作」绑定一串按键（键盘、鼠标、手柄按钮、摇杆轴都可以混绑）， 代码里只判断「动作 move_right 是否按下」，不关心玩家到底按的是 D 还是右方向键还是手柄。 </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">第一步：在项目设置里定义动作</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 菜单 <strong>项目 → 项目设置 → 输入映射（Input Map）</strong>，在顶部输入框新建 action，然后点右侧加号绑定按键。 本节约定以下 6 个动作（注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ui_*</code> 是引擎内置的界面动作，别覆盖它们）： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Action 名称</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">默认绑定</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">读取方式</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">move_left</td> <td class="px-4 py-2 border border-slate-200">A / ← / 左摇杆左</td> <td class="px-4 py-2 border border-slate-200">向左移动</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetVector</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">move_right</td> <td class="px-4 py-2 border border-slate-200">D / → / 左摇杆右</td> <td class="px-4 py-2 border border-slate-200">向右移动</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetVector</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">move_up</td> <td class="px-4 py-2 border border-slate-200">W / ↑ / 左摇杆上</td> <td class="px-4 py-2 border border-slate-200">向上移动</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetVector</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">move_down</td> <td class="px-4 py-2 border border-slate-200">S / ↓ / 左摇杆下</td> <td class="px-4 py-2 border border-slate-200">向下移动</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetVector</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">jump</td> <td class="px-4 py-2 border border-slate-200">空格 / 手柄 A</td> <td class="px-4 py-2 border border-slate-200">跳跃</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IsActionJustPressed</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">attack</td> <td class="px-4 py-2 border border-slate-200">鼠标左键 / J / 手柄 X</td> <td class="px-4 py-2 border border-slate-200">攻击</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IsActionJustPressed</code></td> </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">第二步：在代码里读取 Input 单例</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Input</code> 是全局单例，不需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code>，直接调静态方法。常用 API： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回值 / 含义</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.IsActionPressed(action)</td> <td class="px-4 py-2 border border-slate-200">bool：当前是否按住</td> <td class="px-4 py-2 border border-slate-200">持续移动、蓄力、连射</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.IsActionJustPressed(action)</td> <td class="px-4 py-2 border border-slate-200">bool：本帧/本物理 tick 是否刚按下</td> <td class="px-4 py-2 border border-slate-200">单次触发：跳跃、攻击、交互</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.IsActionJustReleased(action)</td> <td class="px-4 py-2 border border-slate-200">bool：本帧/本物理 tick 是否刚松开</td> <td class="px-4 py-2 border border-slate-200">可变跳跃高度、松开瞄准</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.GetVector(左, 右, 上, 下, 死区)</td> <td class="px-4 py-2 border border-slate-200">Vector2：合成二维方向，已处理死区与对角线归一化</td> <td class="px-4 py-2 border border-slate-200">平台/俯视角移动</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.GetAxis(负动作, 正动作)</td> <td class="px-4 py-2 border border-slate-200">float：单轴 -1~1 的原始强度</td> <td class="px-4 py-2 border border-slate-200">油门、缩放、简单水平移动</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.GetActionStrength(action)</td> <td class="px-4 py-2 border border-slate-200">float：0~1 的模拟量（手柄扳机/摇杆）</td> <td class="px-4 py-2 border border-slate-200">自适应扳机、精细控制</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.IsMouseButtonPressed(MouseButton.Left)</td> <td class="px-4 py-2 border border-slate-200">bool：鼠标按键当前状态</td> <td class="px-4 py-2 border border-slate-200">不经过 action 的直接鼠标读取</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.GetJoyAxis(设备, JoyAxis.LeftX)</td> <td class="px-4 py-2 border border-slate-200">float：-1~1 手柄轴原始值</td> <td class="px-4 py-2 border border-slate-200">需要单独读取摇杆时</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetGlobalMousePosition()</td> <td class="px-4 py-2 border border-slate-200">Vector2：鼠标在世界坐标中的位置（Node2D 方法）</td> <td class="px-4 py-2 border border-slate-200">瞄准、点击位置</td> </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">把移动、跳跃、攻击、鼠标、手柄放进一个完整的输入示例：</p>
        <div class="mb-4">
          <Code language="csharp" :code="inputDemoCode" title="PlayerInputDemo.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed"> 理解 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetVector</code> 的内部逻辑非常重要，很多人被「斜着走更快」坑过： </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>分别算 X 轴：<code class="bg-slate-100 px-1 rounded text-xs font-mono">GetAxis(左, 右)</code>，Y 轴：<code class="bg-slate-100 px-1 rounded text-xs font-mono">GetAxis(上, 下)</code>；</li>
          <li>对每个轴做<strong>死区过滤</strong>：绝对值小于 deadzone 的视为 0（过滤摇杆漂移和轻微误触）；</li>
          <li>合成向量后，如果长度大于 1，<strong>归一化</strong>到长度 1；</li>
          <li>返回结果。所以同时按住 D + S，得到的是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(0.707, 0.707)</code>，而不是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(1, 1)</code>。</li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="inputOutput" title="📟 输入效果说明" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> InputMap 就像前端的<strong>键位映射配置表</strong>（比如游戏网站的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">keybindings.json</code>）： 业务代码只监听「action = openInventory」，具体是 E 还是 Tab 由配置决定。 <code class="bg-purple-100 px-1 rounded text-xs font-mono">IsActionPressed</code> ≈ 持续按住的状态（类似 <code class="bg-purple-100 px-1 rounded text-xs font-mono">keydown</code> 期间一直为真）， <code class="bg-purple-100 px-1 rounded text-xs font-mono">IsActionJustPressed</code> ≈ 只在本帧触发一次的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">keydown</code> 事件（忽略长按产生的重复事件）， <code class="bg-purple-100 px-1 rounded text-xs font-mono">GetVector</code> ≈ 把四个方向键合成一个归一化的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Vector2</code>，省掉你手写 if/else 和归一化。 </p> </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> InputMap 很像 Go 后端的<strong>路由表</strong>：HTTP 请求带着 URL，但业务 handler 只绑定到「路由名」， 路由规则（<code class="bg-teal-100 px-1 rounded text-xs font-mono">router.Handle("POST /login", ...)</code>）集中配置。 键位重绑定 ≈ 热更新路由表；<code class="bg-teal-100 px-1 rounded text-xs font-mono">Input.IsActionJustPressed</code> ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Once</code> 的「只触发一次」意图， 而 <code class="bg-teal-100 px-1 rounded text-xs font-mono">GetVector</code> 的归一化 ≈ 对输入参数做<strong>统一校验收敛</strong>（不管客户端传多夸张的参数，服务端都 clamp 到合法范围）。 </p> </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：GetAxis 不会归一化，且默认死区是 0.5</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">Input.GetVector</code> 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">deadzone</code> 参数不传时默认是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">0.5</code>——对键盘没问题（按键输出 1.0）， 但对摇杆来说 0.5 的起始死区偏大，轻推摇杆会毫无反应。建议游戏里显式传 <code class="bg-amber-100 px-1 rounded text-xs font-mono">0.15f ~ 0.25f</code>。 另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetAxis</code> 返回的是原始差值（<code class="bg-amber-100 px-1 rounded text-xs font-mono">right - left</code>）， 两个方向同时按下会互相抵消变成 0，做二维移动时请优先用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetVector</code>， 用它之后不需要再手动 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Normalized()</code>。 </p> </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：移动逻辑放在 _PhysicsProcess，不要放 _Process</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">CharacterBody2D.Velocity</code> 和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code> 属于物理系统， 物理系统固定以 60Hz（默认）运行。若在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 里读输入并移动，帧率波动时速度会不一致，还可能出现穿墙。输入读取可以和物理移动一起放在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code>；纯 UI/表现层读取才放 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code>。 </p> </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong> Godot 自带的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ui_left</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">ui_accept</code> 等内置动作只用于 UI 控件导航， 不要拿它们做角色控制——它们的键位可能被编辑器或 UI 流程修改。游戏动作统一用自定义前缀（如 <code class="bg-blue-100 px-1 rounded text-xs font-mono">move_*</code>、<code class="bg-blue-100 px-1 rounded text-xs font-mono">attack</code>）， 含义清晰也不容易冲突。</p> </aside>
      </section>

      <!-- 6. _Input 与 _UnhandledInput -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span> _Input 与 _UnhandledInput：事件回调怎么选 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 除了在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 里「轮询」Input 状态， Godot 还允许节点通过重写回调函数<strong>接收</strong>输入事件。一个按键从操作系统到游戏逻辑，会经历这条路径： </p>

        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">操作系统把键鼠/手柄事件送进窗口，Viewport 接收。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">引擎先更新 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input</code> 单例里的动作状态（所以轮询能读到），然后分发事件。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">依次调用节点的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Input(InputEvent)</code>。任何一处调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetViewport().SetInputAsHandled()</code>，事件就<strong>停止传播</strong>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">GUI（Control 按钮、输入框等）有机会消费事件，比如点击按钮、输入文字。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600">尚未被处理的事件，才轮到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ShortcutInput</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledKeyInput</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput(InputEvent)</code>。</span> </li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">回调</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">收到哪些事件</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合做什么</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_Input</td> <td class="px-4 py-2 border border-slate-200">所有输入事件（早于 GUI）</td> <td class="px-4 py-2 border border-slate-200">全局快捷键、暂停键、调试控制台、相机缩放</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_UnhandledInput</td> <td class="px-4 py-2 border border-slate-200">GUI 没有消费的事件</td> <td class="px-4 py-2 border border-slate-200">角色攻击、交互、点击地面移动（点 UI 按钮时不会误触发）</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_Process 轮询</td> <td class="px-4 py-2 border border-slate-200">不区分事件来源；受帧率影响</td> <td class="px-4 py-2 border border-slate-200">无 UI 冲突的简单动作、调试开关</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_PhysicsProcess 轮询</td> <td class="px-4 py-2 border border-slate-200">固定物理帧，适合物理相关</td> <td class="px-4 py-2 border border-slate-200">移动、跳跃、物理驱动的动作</td> </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed"> 注意 C# 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event</code> 是关键字， 参数名要加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@</code> 写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@event</code>。 下面示例同时演示按键事件、鼠标事件、动作过滤和消费事件： </p>

        <div class="mb-4">
          <Code language="csharp" :code="inputCallbacksCode" title="InputRoot.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 几个容易混淆的点逐个说清： </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong><code class="bg-slate-100 px-1 rounded text-xs font-mono">@event.IsActionPressed("attack")</code></strong>：在事件对象上判断「这个事件是否让 attack 动作变为按下」。它比 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Input.IsActionJustPressed</code> 更精确——它只针对<strong>当前这一个事件</strong>，还能用第二个参数控制是否允许长按 Echo、第三个参数要求精确匹配组合键。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong><code class="bg-slate-100 px-1 rounded text-xs font-mono">InputEventKey</code></strong>：键盘事件。常用字段 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Pressed</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Echo</code>（长按自动重复）、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Keycode</code> 与 <code class="bg-slate-100 px-1 rounded text-xs font-mono">PhysicalKeycode</code>。物理键位按键盘位置识别，不受输入法/键盘布局影响，做游戏键位建议看 <code class="bg-slate-100 px-1 rounded text-xs font-mono">PhysicalKeycode</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong><code class="bg-slate-100 px-1 rounded text-xs font-mono">InputEventMouseButton</code></strong>：鼠标按钮事件，字段 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ButtonIndex</code>（<code class="bg-slate-100 px-1 rounded text-xs font-mono">MouseButton.Left</code> 等）、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Pressed</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">DoubleClick</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Position</code>（视口坐标）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetViewport().SetInputAsHandled()</code></strong>：告诉引擎「这个事件我处理了，别再往后传」。在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Input</code> 里用会拦住 GUI；在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_UnhandledInput</code> 里用则阻止后续节点的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_UnhandledInput</code>（例如避免两个都挂了脚本的对象同时响应同一个点击）。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">IsActionJustPressed 在 _Process / _Input 与 _PhysicsProcess 中的差异</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 这是面试和排错里都常遇到的问题。先说结论：<strong>Godot 4 中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.IsActionJustPressed</code> 在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里都能用</strong>， 因为引擎同时记录了「按下发生在哪个渲染帧」和「哪个物理 tick」，调用时会对照当前所处的帧类型。 但两者在使用细节上仍有差异： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">_Process / _Input 场景</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">_PhysicsProcess 场景</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200">调用频率</td> <td class="px-4 py-2 border border-slate-200">每个渲染帧一次（帧率不固定）</td> <td class="px-4 py-2 border border-slate-200">固定每秒 60 次（可配置）；一个渲染帧内可能执行 0 次或多次</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">为 true 的范围</td> <td class="px-4 py-2 border border-slate-200">仅事件到达的那个渲染帧</td> <td class="px-4 py-2 border border-slate-200">仅事件对应的那个物理 tick</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">是否受 UI 消费影响</td> <td class="px-4 py-2 border border-slate-200"><strong>不受</strong>：只要按钮按下，Input 单例状态就更新，哪怕事件已被 GUI 吃掉</td> <td class="px-4 py-2 border border-slate-200"><strong>不受</strong>：同上，轮询看不到「事件被谁处理了」</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">能否拿到事件细节</td> <td class="px-4 py-2 border border-slate-200">在 _Input/_UnhandledInput 中能拿到鼠标位置、按键码等完整信息</td> <td class="px-4 py-2 border border-slate-200">轮询拿不到事件对象，只能读 Input 单例的累积状态</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">适合的逻辑</td> <td class="px-4 py-2 border border-slate-200">UI 状态切换、菜单、纯表现层快捷键</td> <td class="px-4 py-2 border border-slate-200">跳跃、冲刺、生成子弹等改变物理状态的一次性动作</td> </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="justPressedTimingCode" title="TimingNote.cs（示意两种写法的差别）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 实际项目中推荐：<strong>与物理/战斗相关、且可能和 UI 点击重叠的动作（尤其鼠标左键攻击），用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@event.IsActionPressed</code></strong>； 简单跳跃、键盘动作可以在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.IsActionJustPressed</code>。 关键原则是：<strong>同一个动作只在一个地方处理</strong>，不要既在 _Input 又在 _PhysicsProcess 里各写一遍。 </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：轮询不认 UI 消费，鼠标左键攻击会误触</strong><br/> 你的 HUD 上有个「背包」按钮，玩家点它时左键按下。如果你在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 里轮询 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Input.IsActionJustPressed("attack")</code>， 它<strong>仍然返回 true</strong>（因为 Input 单例只看物理按键状态），角色会一边开背包一边挥刀。 改用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_UnhandledInput</code> 后， 按钮先把事件消费掉，攻击逻辑根本收不到，问题自然消失。 </p> </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：_Input 里不要忘了 @ 和 override</strong><br/> C# 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">event</code> 是保留关键字，写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Input(InputEvent event)</code> 会编译报错； 必须写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">public override void _Input(InputEvent @event)</code>。 另外虚方法签名要对：参数是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InputEvent</code>， 返回 <code class="bg-amber-100 px-1 rounded text-xs font-mono">void</code>，缺了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">override</code> 不会报错但永远不会被引擎调用，表现为「回调完全没反应」。 </p> </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong> 想在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Input</code> 里只处理「真实按下」而忽略长按自动重复， 记得检查 <code class="bg-blue-100 px-1 rounded text-xs font-mono">key.Echo</code>； 用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">@event.IsActionPressed("attack")</code> 时默认已经忽略 Echo（第二个参数 <code class="bg-blue-100 px-1 rounded text-xs font-mono">allowEcho</code> 默认为 <code class="bg-blue-100 px-1 rounded text-xs font-mono">false</code>）。 另外 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GetViewport().SetInputAsHandled()</code> 是<strong>当前视口</strong>的方法，别写成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GetTree().SetInputAsHandled()</code>（不存在）。</p> </aside>
      </section>

      <!-- 7. 运行时动态添加 InputMap action -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span> 运行时动态注册 InputMap action </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 大多数动作在项目设置的 Input Map 里配好就够了。但有些需求必须在<strong>运行时</strong>改动作： 玩家自定义键位、从配置文件读取键位、按 DLC/模式动态启用技能键、插件在启动时注册自己的输入。 Godot 把 InputMap 暴露成静态类 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InputMap</code>，可以直接增删动作和绑定。 </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputMap.HasAction(name)</td> <td class="px-4 py-2 border border-slate-200">动作是否已存在；注册前必查，避免重复 Add 报错</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputMap.AddAction(name, deadzone)</td> <td class="px-4 py-2 border border-slate-200">新建一个空动作（还没有任何按键绑定），第二个参数是默认死区</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputMap.ActionAddEvent(name, ev)</td> <td class="px-4 py-2 border border-slate-200">给动作追加一个事件绑定（键盘键、鼠标键、手柄按键/轴都可以）</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputMap.ActionEraseEvents(name)</td> <td class="px-4 py-2 border border-slate-200">清空该动作的所有绑定，重绑键位时常用</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputMap.ActionGetEvents(name)</td> <td class="px-4 py-2 border border-slate-200">获取该动作当前的所有绑定事件，用于显示键位提示或保存配置</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputMap.EraseAction(name)</td> <td class="px-4 py-2 border border-slate-200">删除整个动作（连同绑定）</td> </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="inputMapCode" title="InputBootstrap.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">一个常见的启动日志输出：</p>
        <div class="mb-4">
          <Code language="text" :code="inputMapOutput" title="📟 输出" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 第 1 步用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnsureAction</code> 保证动作存在，第 2 步构造事件对象并加进去。三种事件类型的字段差异： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件类型</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键字段</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputEventKey</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PhysicalKeycode</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Keycode</code></td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new InputEventKey { PhysicalKeycode = Key.Shift }</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputEventMouseButton</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ButtonIndex</code></td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new InputEventMouseButton { ButtonIndex = MouseButton.Left }</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputEventJoypadButton</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ButtonIndex</code>、可选 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Device</code></td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new InputEventJoypadButton { ButtonIndex = JoyButton.B }</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">InputEventJoypadMotion</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Axis</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">AxisValue</code>（1 或 -1）</td> <td class="px-4 py-2 border border-slate-200">把右摇杆绑定成镜头/瞄准动作</td> </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> <code class="bg-purple-100 px-1 rounded text-xs font-mono">InputMap.AddAction</code> ≈ 在运行时动态 <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener('keydown', ...)</code> 或向快捷键管理器注册一条新命令；<code class="bg-purple-100 px-1 rounded text-xs font-mono">ActionEraseEvents</code> + <code class="bg-purple-100 px-1 rounded text-xs font-mono">ActionAddEvent</code> ≈ 设置页里「点击重新绑定按键」： 先移除旧监听，再按用户新按的键注册。不同点在于 Godot 把「动作名」和「物理按键」解耦了， 你的游戏逻辑监听的是动作名，重绑定只动 InputMap，不用重新绑定游戏逻辑。 </p> </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 这就像 Go 服务启动时根据配置<strong>动态注册路由或中间件</strong>： <code class="bg-teal-100 px-1 rounded text-xs font-mono">EnsureAction</code> 相当于 <code class="bg-teal-100 px-1 rounded text-xs font-mono">if _, ok := mux.Get("dodge"); !ok { mux.Handle(...) }</code>， 防止重复注册 panic；<code class="bg-teal-100 px-1 rounded text-xs font-mono">ActionGetEvents</code> 则像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">mux.Walk()</code> 导出当前路由表给设置页展示。 </p> </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：重复 AddAction 会报错，且运行时注册不会持久化</strong><br/> 对已经存在的动作再次调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InputMap.AddAction("jump")</code> 会打印错误并忽略；一定先 <code class="bg-amber-100 px-1 rounded text-xs font-mono">HasAction</code> 判断。 另外，运行时对 InputMap 的修改只存在于<strong>当前进程内存</strong>， 关闭游戏后项目设置里的默认绑定不会变。做「自定义键位」需要自己把绑定保存到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">user://settings.cfg</code>（用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ConfigFile</code> 或 JSON）， 下次启动再重新注册。 </p> </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong> 把「注册动作」封装成幂等的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">EnsureAction</code> + 事件构造函数， 并集中放在一个自动加载（Autoload）节点或启动场景的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready</code> 里执行； 重绑键位时先 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ActionEraseEvents</code> 再添加新事件， 不要直接叠加导致一个动作绑了几十个键。用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">PhysicalKeycode</code> 绑定键盘，避免不同键盘布局（如 AZERTY）下键位错位。 </p> </aside>
      </section>

      <!-- 8. 完整实战 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span> 完整实战：武器 Resource 驱动攻击 + PackedScene 生成子弹 + 输入处理 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 现在把前三块拼成一个能跑的小系统： <strong>玩家读取输入 → 按 attack 触发攻击 → 从当前装备的 WeaponData 里读伤害/冷却/子弹速度 → 用 PackedScene 实例化子弹并挂进场景</strong>。 项目文件布局如下： </p>

        <div class="mb-4">
          <Code language="text" :code="fullExampleTree" title="📁 文件布局" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">① 子弹脚本 Bullet.cs</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 子弹自己负责飞行、寿命和命中通知。命中时发出上一节学过的 C# 信号，然后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code> 销毁自己。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletCode" title="Bullet.cs" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">② 玩家脚本 PlayerController.cs</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 注意三个细节：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里对武器做 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code>， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 里用事件触发攻击，子弹挂到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CurrentScene</code> 后再设全局坐标。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="playerControllerCode" title="PlayerController.cs" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">③ 在编辑器里搭场景</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://scenes/bullet.tscn</code>：根节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code> 挂上 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet.cs</code>，子节点加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code>（临时用图标即可）和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CollisionShape2D</code>（画个小圆）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">在 Inspector 的 Collision 区设置 Layer/Mask：让子弹能检测到敌人所在层（例如子弹 Mask 勾选敌人层，敌人不用检测子弹层）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://data/weapons/sword.tres</code>：类型选 <strong>WeaponData</strong>，填 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DisplayName = 烈焰短剑</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Damage = 18</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cooldown = 0.35</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProjectileSpeed = 720</code>，并把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletScene</code> 拖成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bullet.tscn</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">玩家场景：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D</code> 挂 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerController.cs</code>，加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CollisionShape2D</code>；Inspector 中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StartingWeapon</code> 拖入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sword.tres</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletScene</code> 拖入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bullet.tscn</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600">项目设置 → Input Map 确认有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">move_left/right/up/down</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">attack</code>，按 F5 运行。</span> </li>
        </ol>

        <p class="text-slate-600 mb-2 leading-relaxed">操作后的输出类似：</p>
        <div class="mb-4">
          <Code language="text" :code="fullExampleOutput" title="📟 输出" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🕹️ 实战：Blitz 里的对应思路</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> Blitz 的战斗系统把「技能数值/形态」抽成数据（技能定义与技能书），把「攻击判定、弹体、命中特效」拆成独立场景， 运行时按输入触发并实例化对应的场景节点——和本节的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeaponData</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletScene</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 是同一套结构。多写几把武器你会体会到数据驱动的威力：新增武器只需要在编辑器里新建一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code>，而不是复制粘贴一堆玩家脚本。 </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 警告：Inspector 拖入的 Export 引用必须判空</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export] public PackedScene BulletScene { get; set; } = null!</code> 里的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">null!</code> 只是告诉编译器「我在 Inspector 里会填」， 并没有真正赋值。如果忘了拖入，运行时它就是 null，调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Instantiate</code> 会抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">NullReferenceException</code>。 使用前加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (BulletScene is null)</code> 并输出明确提示， 比看一堆堆栈更容易定位。武器资源同理：<code class="bg-amber-100 px-1 rounded text-xs font-mono">StartingWeapon</code> 也应在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 判空。 </p> </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong> 把这个例子的三段职责分清楚——<strong>数据</strong>（WeaponData/.tres）、<strong>行为</strong>（PlayerController 读输入与冷却）、 <strong>投射物</strong>（Bullet 自己飞、自己销毁）。冷却时间由玩家脚本维护（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">_cooldownLeft</code>）， 不要写回 WeaponData，否则改一次冷却整局都被改掉。等到需要「强化武器」时，只改玩家手里的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_weapon</code> 副本即可；需要多把武器切换时，给玩家一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">WeaponData[]</code> 数组按输入切换。 </p> </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong> 玩家脚本里用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Rotation = toMouse.Angle()</code> 是为了让示例最短。真实项目里通常把「身体」和「武器/瞄准方向」拆成两个节点： <code class="bg-blue-100 px-1 rounded text-xs font-mono">Rotation</code> 只转武器挂点（<code class="bg-blue-100 px-1 rounded text-xs font-mono">Player.GetNode&lt;Node2D&gt;("Pivot")</code>）， 身体朝向单独处理，避免整个碰撞体跟着鼠标旋转造成移动手感怪异或卡墙。</p> </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span> 常见错误与排查表 </h2>

        <p class="text-slate-600 mb-4 leading-relaxed"> 这一节把 Resource、PackedScene、Input 三块最容易踩的坑集中列出来。遇到问题时先按「现象」对表： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 报错</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可能原因</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决办法</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200">「新建资源」里搜不到 WeaponData</td> <td class="px-4 py-2 border border-slate-200">缺 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[GlobalClass]</code>，或项目没编译成功</td> <td class="px-4 py-2 border border-slate-200">补上特性，先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet build</code> 再回编辑器刷新</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">编译报错：必须 partial / 源生成器错误</td> <td class="px-4 py-2 border border-slate-200">Godot 节点/资源类少了 <code class="bg-slate-100 px-1 rounded text-xs font-mono">partial</code></td> <td class="px-4 py-2 border border-slate-200">所有继承 Resource/Node 的类都写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public partial class</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">Inspector 里看不到字段 / .tres 没保存该值</td> <td class="px-4 py-2 border border-slate-200">字段没加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code>，或类型不被支持</td> <td class="px-4 py-2 border border-slate-200">加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code>；用 int/float/string/Vector2/Bool/Color/PackedScene/Resource 等 Godot 支持类型</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">GD.Load 返回 null，输出面板标红</td> <td class="px-4 py-2 border border-slate-200">路径拼错、大小写不一致、扩展名漏了；或资源类型不是 T</td> <td class="px-4 py-2 border border-slate-200">从 FileSystem 右键 Copy Path 粘贴；先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ResourceLoader.Exists</code> 检查</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">改了一次武器伤害，所有角色/下一局都变了</td> <td class="px-4 py-2 border border-slate-200">直接修改了共享 Resource</td> <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(WeaponData)res.Duplicate(true)</code> 得到私有副本再改</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">导出后 ResourceSaver.Save 失败</td> <td class="px-4 py-2 border border-slate-200">往只读的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">res://</code> 写文件</td> <td class="px-4 py-2 border border-slate-200">运行时保存改写到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">user://</code>，并检查返回的 Error</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">Instantiate 了但看不见、_Ready 不执行</td> <td class="px-4 py-2 border border-slate-200">忘了 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddChild</code>，节点不在场景树</td> <td class="px-4 py-2 border border-slate-200">挂到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetTree().CurrentScene.AddChild(bullet)</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">子弹跟着玩家跑 / 坐标乱跳</td> <td class="px-4 py-2 border border-slate-200">挂成了玩家子节点；或在 AddChild 之前设 GlobalPosition</td> <td class="px-4 py-2 border border-slate-200">挂到 CurrentScene；先 AddChild 再设 GlobalPosition</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">斜着走速度明显更快</td> <td class="px-4 py-2 border border-slate-200">用 GetAxis 分别拼 x/y 却没归一化</td> <td class="px-4 py-2 border border-slate-200">改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Input.GetVector(...)</code>，它自带归一化与死区</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">点 UI 按钮时角色也攻击 / 移动</td> <td class="px-4 py-2 border border-slate-200">在 _Process 里轮询 Input，没考虑 UI 消费事件</td> <td class="px-4 py-2 border border-slate-200">改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_UnhandledInput</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">@event.IsActionPressed</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">重写 _Input/_UnhandledInput 完全没反应</td> <td class="px-4 py-2 border border-slate-200">方法签名写错（漏 override / 参数类型不对），或节点 process_mode 被暂停</td> <td class="px-4 py-2 border border-slate-200">核对 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public override void _Input(InputEvent @event)</code>；检查 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ProcessMode</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">InputMap.AddAction 报错「action already exists」</td> <td class="px-4 py-2 border border-slate-200">动作已在项目设置或之前注册过</td> <td class="px-4 py-2 border border-slate-200">先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">if (!InputMap.HasAction(name))</code> 再 Add</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200">轻推手柄摇杆角色完全不动</td> <td class="px-4 py-2 border border-slate-200">GetVector 默认死区 0.5 偏大</td> <td class="px-4 py-2 border border-slate-200">显式传 <code class="bg-slate-100 px-1 rounded text-xs font-mono">0.2f</code> 之类的死区，并在摇杆校准后测试</td> </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：QueueFree 之后不要再用这个节点</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code> 不是立刻删除，而是排队等本帧结束。 如果在调用了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code> 之后同一帧里还去访问它的属性、 对它再 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AddChild</code>，或者一个子弹命中两个目标导致重复 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree</code>，容易得到警告甚至释放后访问异常。 更稳妥的做法是加一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_isDead</code> 标记，或用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IsInstanceValid(node)</code> 检查，命中后立刻 <code class="bg-amber-100 px-1 rounded text-xs font-mono">return</code>。 </p> </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong> 给三个系统各加一条「安全检查」：读取资源后判 null 并 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GD.PushError</code>； 实例化场景前检查 Export 引用是否为 null；输入处理只保留一个入口。这样 90% 的运行时崩溃在开发期就能立刻定位， 而不是等到打包后玩家报错再猜。调试时打开「输出」面板看第一条红色错误，通常就是根因。 </p> </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"> <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span> 小结 </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>自定义 Resource</strong>：继承 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass]</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code>，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 暴露字段，保存为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 在编辑器里可视化配置。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>加载与保存</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceLoader.Load&lt;T&gt;</code> 读，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceSaver.Save</code> 写，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceLoader.Exists</code> 查；导出后运行时写入用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">user://</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>资源共享是默认行为</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code> 默认返回缓存中的同一对象；要改数值先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 深拷贝。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>PackedScene</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] PackedScene</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate&lt;T&gt;()</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild()</code>；进树后再设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GlobalPosition</code>；用完 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>；子弹等独立对象挂到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().CurrentScene</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>InputMap + Input</strong>：动作与按键解耦；持续状态用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsActionPressed</code>，一次性用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsActionJustPressed</code>；二维移动首选 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetVector</code>（处理死区与对角线归一化），物理移动放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>事件回调</strong>：全局快捷键用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Input</code>，游戏内动作（尤其鼠标左键）用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 避免点 UI 误触；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@event.IsActionPressed</code> 判断，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetViewport().SetInputAsHandled()</code> 消费事件。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>运行时注册动作</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InputMap.HasAction</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddAction</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ActionAddEvent</code>；重绑先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ActionEraseEvents</code>；改动仅存活于本次运行，需自行持久化到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">user://</code>。</span> </li>
        </ul>

        <p class="text-slate-600 leading-relaxed"> 到这里，你已经拥有制作一个 2D 动作游戏的最小积木：数据驱动的武器/技能配置、可复用的子弹与特效场景、 统一的键鼠手柄输入。下一节我们把这些积木放进一个完整的 2D 游戏实战里—— 场景组织、玩家状态、敌人 AI 与简单战斗循环，开始真正做出一个「能玩」的关卡。 </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-8-3-godot-signals-csharp'" text="← 上一节：信号与事件" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-8-5-godot-2d-gameplay'" text="下一节：2D 游戏实战 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "Resource 是什么" },
  { id: "sec-2", name: "自定义 Resource" },
  { id: "sec-3", name: "加载、保存与共享陷阱" },
  { id: "sec-4", name: "PackedScene 实例化" },
  { id: "sec-5", name: "InputMap 与 Input" },
  { id: "sec-6", name: "_Input 与 _UnhandledInput" },
  { id: "sec-7", name: "动态注册 action" },
  { id: "sec-8", name: "完整实战" },
  { id: "sec-9", name: "常见错误排查" },
  { id: "sec-10", name: "小结" },
]

// 项目目录结构
const projectTree = `res://
├── project.godot
├── scenes/
│   ├── main.tscn
│   ├── player.tscn
│   └── bullet.tscn          ← PackedScene（预制体）
├── scripts/
│   ├── data/
│   │   └── WeaponData.cs    ← 自定义 Resource 类
│   ├── player/
│   │   └── PlayerController.cs
│   └── Bullet.cs
└── data/
    └── weapons/
        ├── sword.tres       ← WeaponData 资源实例
        └── wand.tres`

// WeaponData 资源类
const weaponDataCode = `using Godot;

// [GlobalClass] 让这个类出现在编辑器「新建资源」菜单里，
// 也让你可以直接在 Godot 里创建 .tres 文件并选它作为类型。
[GlobalClass]
public partial class WeaponData : Resource
{
    // 显示名称
    [Export] public string DisplayName { get; set; } = "木剑";

    // 每次命中伤害（限制在 1~999 之间，步进 1）
    [Export(PropertyHint.Range, "1,999,1")]
    public int Damage { get; set; } = 10;

    // 两次攻击间隔（秒）
    [Export(PropertyHint.Range, "0.05,5.0,0.05")]
    public float Cooldown { get; set; } = 0.45f;

    // 子弹飞行速度（像素/秒）
    [Export] public float ProjectileSpeed { get; set; } = 600.0f;

    // 子弹场景（.tscn），在 Inspector 里直接拖进来
    [Export] public PackedScene BulletScene { get; set; } = null!;

    // 没有 [Export] 的属性：不会保存进 .tres，也不会出现在 Inspector
    public bool IsEquipped { get; set; }

    // 只读计算属性：方便调用方直接拿到每秒伤害
    public float DamagePerSecond => Cooldown > 0.0f ? Damage / Cooldown : 0.0f;
}`

// sword.tres 文本格式
const tresCode = `[gd_resource type="Resource" script_class="WeaponData" load_steps=4 format=3]

[ext_resource type="Script" path="res://scripts/data/WeaponData.cs" id="1_script"]
[ext_resource type="PackedScene" path="res://scenes/bullet.tscn" id="2_bullet"]

[resource]
script = ExtResource("1_script")
DisplayName = "烈焰短剑"
Damage = 18
Cooldown = 0.35
ProjectileSpeed = 720.0
BulletScene = ExtResource("2_bullet")`

// 资源加载与共享示例
const resourceDemoCode = `using Godot;

public partial class ResourceLibrary : Node
{
    private const string SwordPath = "res://data/weapons/sword.tres";
    private const string WandPath = "res://data/weapons/wand.tres";

    public override void _Ready()
    {
        // 1) 最常用：GD.Load 泛型，路径不存在时返回 null 并打印错误
        WeaponData? sword = GD.Load<WeaponData>(SwordPath);
        if (sword is null)
        {
            GD.PushError($"武器资源加载失败: {SwordPath}");
            return;
        }
        GD.Print($"加载成功: {sword.DisplayName} 伤害={sword.Damage} DPS={sword.DamagePerSecond:F1}");

        // 2) ResourceLoader.Load：可控制缓存策略
        WeaponData? wand = ResourceLoader.Load<WeaponData>(
            WandPath,
            cacheMode: ResourceLoader.CacheMode.Reuse);

        // 3) 加载前先检查是否存在，避免刷一片红色报错
        const string MissingPath = "res://data/weapons/not_exist.tres";
        GD.Print($"文件存在? {ResourceLoader.Exists(MissingPath)}");

        // 4) 运行时修改 → 会污染全局共享的这个 Resource！
        sword.Damage = 999;
        WeaponData again = GD.Load<WeaponData>(SwordPath)!;
        GD.Print($"共享实例被改: {again.Damage}"); // 999

        // 5) 深拷贝：拿到一份独立副本，可以放心改
        WeaponData copy = (WeaponData)sword.Duplicate(true);
        copy.DisplayName = "烈焰短剑·试作型";
        copy.Damage = 18;
        GD.Print($"副本: {copy.DisplayName} 伤害={copy.Damage}");

        // 6) 保存成新的 .tres（编辑器内可以写 res://；导出后请写 user://）
        const string SaveDir = "res://data/generated";
        if (!DirAccess.DirExistsAbsolute(SaveDir))
            DirAccess.MakeDirRecursiveAbsolute(SaveDir);

        Error err = ResourceSaver.Save(copy, SaveDir + "/sword_copy.tres");
        GD.Print(err == Error.Ok ? "保存成功" : $"保存失败: {err}");
    }
}`

const resourceDemoOutput = `加载成功: 烈焰短剑 伤害=18 DPS=51.4
文件存在? False
共享实例被改: 999
副本: 烈焰短剑·试作型 伤害=18
保存成功`

// PackedScene 实例化示例
const sceneSpawnerCode = `using Godot;

public partial class BulletSpawner : Node2D
{
    // 方式 A：Inspector 拖入 .tscn（推荐，换预制体不用改代码）
    [Export] public PackedScene BulletScene { get; set; } = null!;

    // 方式 B：按路径加载，并用静态字段缓存
    private static PackedScene? _cachedEnemyBullet;

    public override void _Ready()
    {
        if (_cachedEnemyBullet is null)
            _cachedEnemyBullet = GD.Load<PackedScene>("res://scenes/enemy_bullet.tscn");
    }

    public void SpawnPlayerBullet(Vector2 position)
    {
        // 1) 从 PackedScene 生成一个全新的节点实例
        Bullet bullet = BulletScene.Instantiate<Bullet>();

        // 2) 进树之前先设普通属性；GlobalPosition 要等 AddChild 之后
        bullet.Damage = 15;
        bullet.Direction = Vector2.Right;

        // 3) 挂到当前场景根节点（不要挂在玩家下面，否则子弹会跟着玩家走）
        Node parent = GetTree().CurrentScene;
        parent.AddChild(bullet);
        bullet.GlobalPosition = position;
    }

    public void SpawnEnemyBullet(Vector2 localPosition)
    {
        if (_cachedEnemyBullet is null)
            return;

        Bullet bullet = _cachedEnemyBullet.Instantiate<Bullet>();
        AddChild(bullet); // 挂到本节点下，用局部坐标
        bullet.Position = localPosition;
        bullet.Direction = Vector2.Left;
    }

    public void ClearAllBullets()
    {
        foreach (Node child in GetChildren())
        {
            if (child is Bullet)
                child.QueueFree(); // 等当前帧结束再安全释放
        }
    }
}`

// 静态缓存工具
const sceneCacheCode = `using Godot;
using System.Collections.Generic;

// 普通静态类即可，不需要继承 Node
public static class SceneCache
{
    private static readonly Dictionary<string, PackedScene> Cache = new();

    public static PackedScene Get(string path)
    {
        if (Cache.TryGetValue(path, out PackedScene? scene))
            return scene;

        scene = GD.Load<PackedScene>(path);
        if (scene is null)
            GD.PushError($"场景加载失败: {path}");

        // 失败也缓存 null 没有意义，这里只在成功时写入
        if (scene is not null)
            Cache[path] = scene;

        return scene!;
    }
}`

// 输入示例
const inputDemoCode = `using Godot;

public partial class PlayerInputDemo : CharacterBody2D
{
    [Export] public float MoveSpeed { get; set; } = 220.0f;
    [Export] public float JumpVelocity { get; set; } = -420.0f;
    [Export] public float Gravity { get; set; } = 1200.0f;

    private int _attackCount;

    public override void _PhysicsProcess(double delta)
    {
        // 1) 持续输入：按住才为 true，适合移动
        //    死区显式传 0.2f，避免手柄轻推没反应
        Vector2 dir = Input.GetVector("move_left", "move_right", "move_up", "move_down", 0.2f);
        float x = dir.X * MoveSpeed;

        // 2) 单次触发：只在这个物理 tick 为 true
        if (Input.IsActionPressed("jump") && IsOnFloor())
            Velocity = new Vector2(x, JumpVelocity);

        // 可变跳跃高度：松开 jump 的瞬间提前减速
        if (Input.IsActionJustReleased("jump") && Velocity.Y < -200.0f)
            Velocity.Y = -200.0f;

        if (Input.IsActionJustPressed("attack"))
        {
            _attackCount++;
            GD.Print($"攻击 #{_attackCount}");
        }

        // 3) 单轴读取：GetAxis 返回 -1~1，不会帮你归一化
        float horizontal = Input.GetAxis("move_left", "move_right");
        if (horizontal != 0.0f)
            x = horizontal * MoveSpeed;

        // 4) 鼠标：按住左键时打印鼠标的世界坐标
        if (Input.IsMouseButtonPressed(MouseButton.Left))
            GD.Print($"鼠标按住中，世界坐标 {GetGlobalMousePosition()}");

        // 5) 手柄原始轴：第一个参数是设备编号
        float joyX = Input.GetJoyAxis(0, JoyAxis.LeftX);
        if (joyX > 0.5f && horizontal > 0.99f)
            GD.Print("键盘和左摇杆同时向右");

        // 重力 + 移动
        if (!IsOnFloor())
            Velocity.Y += Gravity * (float)delta;

        Velocity = new Vector2(x, Velocity.Y);
        MoveAndSlide();
    }
}`

const inputOutput = `按住 D 键                     → dir = (1.00, 0.00)，速度 220 px/s
同时按住 D + S                → dir = (0.71, 0.71)，总速度仍是 220 px/s
按住 A 键                     → dir = (-1.00, 0.00)
手柄左摇杆向右下推到底        → dir 长度被限制为 1，斜向不会更快
摇杆轻推 10%（小于死区 0.2）  → dir = (0, 0)，过滤漂移
GetAxis("move_left","move_right") → 只给 -1 或 1，二维斜向需自己归一化`

// 事件回调示例
const inputCallbacksCode = `using Godot;

public partial class InputRoot : Node
{
    public override void _Input(InputEvent @event)
    {
        // _Input：所有输入事件都会先到这里（包括即将被 UI 消费的）
        if (@event is InputEventKey key && key.Pressed && !key.Echo)
        {
            if (key.Keycode == Key.F11)
            {
                GD.Print("切换全屏");
                // 吞掉事件：后面的节点和 GUI 都收不到
                GetViewport().SetInputAsHandled();
            }
        }
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        // _UnhandledInput：只有没被 UI 消费的事件才到这里
        if (@event.IsActionPressed("attack"))
        {
            GD.Print("玩家攻击（点 UI 按钮不会触发）");
            GetViewport().SetInputAsHandled();
            return;
        }

        // 鼠标点击（排除双击和松开）
        if (@event is InputEventMouseButton mb
            && mb.ButtonIndex == MouseButton.Left
            && mb.Pressed
            && !mb.DoubleClick)
        {
            GD.Print($"视口坐标点击: {mb.Position}");
            // 需要世界坐标时可用 GetGlobalMousePosition()
        }

        // 长按产生的重复键盘事件：通常应当忽略
        if (@event is InputEventKey echoKey && echoKey.Pressed && echoKey.Echo)
        {
            GD.Print($"重复事件 Echo: {echoKey.Keycode}");
        }
    }
}`

// JustPressed 时机示意
const justPressedTimingCode = `using Godot;

public partial class TimingNote : CharacterBody2D
{
    // ✅ 写法一：物理动作在 _PhysicsProcess 里轮询（键盘跳跃）
    public override void _PhysicsProcess(double delta)
    {
        if (Input.IsActionJustPressed("jump") && IsOnFloor())
            Velocity = new Vector2(Velocity.X, -420.0f);

        MoveAndSlide();
    }

    // ✅ 写法二：易和 UI 冲突的动作（鼠标左键攻击）用事件回调
    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed("attack"))
        {
            GD.Print("攻击！");
            GetViewport().SetInputAsHandled();
        }
    }

    // ❌ 反例：在 _Input 里用 Input.IsActionJustPressed 判断事件
    //    此时应直接用 @event.IsActionPressed，否则拿不到事件细节，
    //    而且同一帧其他事件也可能让状态为 true，容易重复触发。
    public override void _Process(double delta)
    {
        // 不要同时在这里再判断一次 jump / attack，否则一次按键触发两次
    }
}`

// 动态 InputMap
const inputMapCode = `using Godot;

public partial class InputBootstrap : Node
{
    public override void _Ready()
    {
        // 动态注册项目设置里没有的 action
        RegisterKeyAction("dodge", Key.Shift);
        RegisterKeyAction("interact", Key.E);
        RegisterKeyAction("dodge", Key.K); // 同一个 action 追加第二个键
        RegisterMouseAction("shoot", MouseButton.Left);
        RegisterPadAction("dodge", JoyButton.B);

        GD.Print($"dodge 已注册? {InputMap.HasAction("dodge")}");
        foreach (InputEvent ev in InputMap.ActionGetEvents("dodge"))
            GD.Print($"  dodge 绑定: {ev.AsText()}");
    }

    private static void RegisterKeyAction(string action, Key key)
    {
        EnsureAction(action);
        var ev = new InputEventKey { PhysicalKeycode = key };
        InputMap.ActionAddEvent(action, ev);
    }

    private static void RegisterMouseAction(string action, MouseButton button)
    {
        EnsureAction(action);
        InputMap.ActionAddEvent(action, new InputEventMouseButton { ButtonIndex = button });
    }

    private static void RegisterPadAction(string action, JoyButton button)
    {
        EnsureAction(action);
        InputMap.ActionAddEvent(action, new InputEventJoypadButton { ButtonIndex = button });
    }

    private static void EnsureAction(string action)
    {
        // 已存在就复用，避免重复 AddAction 报错
        if (!InputMap.HasAction(action))
            InputMap.AddAction(action, deadzone: 0.5f);
    }

    // 重绑键位：先清空旧绑定，再加新绑定
    public static void RebindJump(Key newKey)
    {
        if (!InputMap.HasAction("jump"))
            InputMap.AddAction("jump");

        InputMap.ActionEraseEvents("jump");
        InputMap.ActionAddEvent("jump", new InputEventKey { PhysicalKeycode = newKey });
    }
}`

const inputMapOutput = `dodge 已注册? true
  dodge 绑定: K
  dodge 绑定: Shift
  dodge 绑定: Joypad Button B (Device 0)`

// 完整实战文件布局
const fullExampleTree = `res://
├── scenes/
│   ├── bullet.tscn          根 Area2D + Sprite2D + CollisionShape2D，挂 Bullet.cs
│   ├── player.tscn          根 CharacterBody2D，挂 PlayerController.cs
│   └── main.tscn
├── scripts/
│   ├── data/
│   │   └── WeaponData.cs
│   ├── Bullet.cs
│   └── PlayerController.cs
└── data/
    └── weapons/
        └── sword.tres       WeaponData 资源：填数值 + 拖入 bullet.tscn`

// Bullet.cs
const bulletCode = `using Godot;

public partial class Bullet : Area2D
{
    // 命中时发出信号，把被击中的节点交给监听者处理
    [Signal] public delegate void HitEventHandler(Node target);

    // 这些属性由发射者在 AddChild 之前设置
    public int Damage { get; set; } = 10;
    public float Speed { get; set; } = 600.0f;
    public Vector2 Direction { get; set; } = Vector2.Right;
    public float MaxLifetime { get; set; } = 2.5f;

    private double _age;

    public override void _Ready()
    {
        // 代码连接信号（上一节学过：C# 里直接用 +=）
        BodyEntered += OnBodyEntered;
        AreaEntered += OnAreaEntered;
    }

    public override void _PhysicsProcess(double delta)
    {
        // 用 GlobalPosition 移动，不受父节点缩放/变换影响
        GlobalPosition += Direction * Speed * (float)delta;

        _age += delta;
        if (_age >= MaxLifetime)
            QueueFree(); // 超时自动销毁，避免子弹永远留在场景里
    }

    private void OnBodyEntered(Node2D body)
    {
        EmitSignal(SignalName.Hit, body);
        QueueFree();
    }

    private void OnAreaEntered(Area2D area)
    {
        EmitSignal(SignalName.Hit, area);
        QueueFree();
    }
}`

// PlayerController.cs
const playerControllerCode = `using Godot;

public partial class PlayerController : CharacterBody2D
{
    [Export] public float MoveSpeed { get; set; } = 220.0f;
    [Export] public WeaponData StartingWeapon { get; set; } = null!;
    [Export] public PackedScene BulletScene { get; set; } = null!;

    private WeaponData _weapon = null!;
    private double _cooldownLeft;

    public override void _Ready()
    {
        if (StartingWeapon is null)
        {
            GD.PushError("StartingWeapon 未在 Inspector 中指定");
            return;
        }

        // 深拷贝一份私有副本：
        // 运行时改动（如攻击 +2 Buff）不会污染 sword.tres 这个共享资源
        _weapon = (WeaponData)StartingWeapon.Duplicate(true);
        GD.Print($"装备: {_weapon.DisplayName}，伤害={_weapon.Damage}");
    }

    public override void _PhysicsProcess(double delta)
    {
        // 移动：GetVector 自带死区与对角线归一化
        Vector2 input = Input.GetVector("move_left", "move_right", "move_up", "move_down", 0.2f);
        Velocity = input * MoveSpeed;
        MoveAndSlide();

        // 朝向鼠标（示例从简：直接转整个节点；实战建议只转武器挂点）
        Vector2 toMouse = GetGlobalMousePosition() - GlobalPosition;
        if (toMouse.LengthSquared() > 1.0f)
            Rotation = toMouse.Angle();

        // 冷却计时
        _cooldownLeft = System.Math.Max(0.0, _cooldownLeft - delta);
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        // 用事件而不是轮询：点击 UI 按钮时事件被 UI 消费，不会触发攻击
        if (@event.IsActionPressed("attack"))
        {
            TryAttack();
            GetViewport().SetInputAsHandled();
        }
    }

    private void TryAttack()
    {
        if (_cooldownLeft > 0.0)
            return;

        if (BulletScene is null)
        {
            GD.PushWarning("BulletScene 未在 Inspector 中指定");
            return;
        }

        _cooldownLeft = _weapon.Cooldown;

        // 1) 从 PackedScene 生成一颗新子弹
        Bullet bullet = BulletScene.Instantiate<Bullet>();

        // 2) 用武器资源驱动子弹数值
        bullet.Damage = _weapon.Damage;
        bullet.Speed = _weapon.ProjectileSpeed;
        bullet.Direction = Vector2.Right.Rotated(Rotation);

        // 3) 连接命中信号（C# 事件写法）
        bullet.Hit += OnBulletHit;

        // 4) 先挂到当前场景根节点，再设置世界坐标
        Node parent = GetTree().CurrentScene;
        parent.AddChild(bullet);
        bullet.GlobalPosition = GlobalPosition + bullet.Direction * 24.0f;

        GD.Print($"发射 {_weapon.DisplayName}，冷却 {_weapon.Cooldown:F2}s");
    }

    private void OnBulletHit(Node target)
    {
        GD.Print($"子弹命中: {target.Name}");
    }
}`

const fullExampleOutput = `装备: 烈焰短剑，伤害=18
发射 烈焰短剑，冷却 0.35s
子弹命中: Slime
发射 烈焰短剑，冷却 0.35s
子弹命中: Slime`
</script>

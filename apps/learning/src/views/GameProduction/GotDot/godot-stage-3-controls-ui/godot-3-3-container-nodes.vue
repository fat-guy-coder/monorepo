<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">容器布局</h1>
          <p class="text-sm text-slate-500 mt-1">VBox / HBox / Grid / Flow / Margin / Center——让容器替你算坐标</p>
        </div>
        <div class="flex items-center gap-3">
          <EditorLink file-path="apps/game/blitz/scripts/ui/bag_panel.gd" label="📝 bag_panel.gd" :is-admin="userStore.isAdmin" />
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 3-3</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <section id="sec-overview" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📐</span>
          结构总览：Blitz 储物袋的容器树
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看一棵真实的树。<strong>容器（Container）</strong>和普通 Control 的区别只有一句话：
          容器会在每帧结束时<strong>替子节点设定位置和大小</strong>。你只描述「谁和谁一排、隔多少、谁吃掉多余空间」，
          不用算任何一个像素坐标。
        </p>
        <svg viewBox="0 0 860 360" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <marker id="ctn-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
              <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8" />
            </marker>
          </defs>

          <rect x="330" y="16" width="200" height="40" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="2" />
          <text x="430" y="36" text-anchor="middle" dominant-baseline="central" font-size="14" font-family="monospace" font-weight="bold" fill="#ffffff">CanvasLayer 115</text>

          <line x1="430" y1="56" x2="430" y2="82" stroke="#94a3b8" stroke-width="2" marker-end="url(#ctn-arr)" />
          <rect x="330" y="86" width="200" height="40" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="430" y="106" text-anchor="middle" dominant-baseline="central" font-size="13" font-family="monospace" fill="#ffffff">Control (full rect)</text>

          <line x1="430" y1="126" x2="180" y2="152" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctn-arr)" />
          <line x1="430" y1="126" x2="430" y2="152" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctn-arr)" />

          <rect x="90" y="156" width="180" height="40" rx="6" fill="#e2e8f0" stroke="#94a3b8" stroke-width="1.5" />
          <text x="180" y="176" text-anchor="middle" dominant-baseline="central" font-size="12" font-family="monospace" fill="#334155">ColorRect 变暗层</text>

          <rect x="310" y="156" width="240" height="40" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="430" y="176" text-anchor="middle" dominant-baseline="central" font-size="12" font-family="monospace" fill="#ffffff">Panel (540×430 居中)</text>

          <line x1="430" y1="196" x2="430" y2="220" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctn-arr)" />
          <rect x="310" y="224" width="240" height="38" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="430" y="243" text-anchor="middle" dominant-baseline="central" font-size="12" font-family="monospace" fill="#ffffff">MarginContainer (20/14)</text>

          <line x1="430" y1="262" x2="430" y2="286" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctn-arr)" />
          <rect x="310" y="290" width="240" height="38" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="430" y="309" text-anchor="middle" dominant-baseline="central" font-size="12" font-family="monospace" fill="#ffffff">VBoxContainer (纵向)</text>

          <line x1="310" y1="328" x2="150" y2="328" stroke="#94a3b8" stroke-width="1" />
          <line x1="150" y1="328" x2="150" y2="344" stroke="#94a3b8" stroke-width="1" marker-end="url(#ctn-arr)" />
          <text x="150" y="358" text-anchor="middle" font-size="10" font-family="monospace" fill="#64748b">标题 / 分割线 / 说明</text>

          <line x1="550" y1="328" x2="700" y2="328" stroke="#94a3b8" stroke-width="1" />
          <line x1="700" y1="328" x2="700" y2="344" stroke="#94a3b8" stroke-width="1" marker-end="url(#ctn-arr)" />
          <text x="700" y="358" text-anchor="middle" font-size="10" font-family="monospace" fill="#64748b">GridContainer 6 列 × 24 格</text>
        </svg>
        <p class="text-xs text-slate-400 mt-2">
          竖着的一列交给 VBox，横向一排交给 HBox，等宽格子交给 Grid——每一层只回答一个排版问题。
        </p>
      </section>

      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么用容器：把坐标变成约束
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          手写坐标的问题是<strong>每改一个字都要重算一遍</strong>：标题换字号、格子加一行、面板加宽 20px，
          下面的所有 y 坐标都得跟着调。容器的做法是把这些关系写成约束——「标题在分隔线上方」、
          「24 个格子每行 6 个、间距 8」——改内容时布局自己重算。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>
            VBoxContainer ≈ <code>display:flex; flex-direction:column</code>；HBoxContainer ≈ 行方向 flex；
            GridContainer ≈ <code>display:grid; grid-template-columns:repeat(6,1fr)</code>；
            MarginContainer ≈ <code>padding</code>；CenterContainer ≈ <code>margin:auto</code> 居中。
            Godot 没有 CSS，但<strong>约束式布局的思路完全一样</strong>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>
            GridContainer 很像 <code>text/tabwriter</code>——你只管按顺序写单元格，列宽和对齐由它算。
            差别是 tabwriter 处理的是<strong>文本流</strong>，GridContainer 处理的是<strong>节点矩形</strong>；
            两者都避免了你手算每一个位置。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>
            自己算坐标像往墙上一个个钉钉子；容器像买了一个<strong>带隔板的鞋柜</strong>——
            你只说「6 列，每格放一双鞋」，隔板自己决定每格多宽。
          </p>
        </aside>
      </section>

      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">2</span>
          VBox / HBox：一维排列
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>VBoxContainer</strong> 把子节点从上到下排，<strong>HBoxContainer</strong> 从左到右排。
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">separation</code>
          控制间距；子节点的 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">size_flags_vertical = SIZE_EXPAND_FILL</code>
          表示「多余的空间给我」。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="boxCode" title="box_container.gd" /></div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">容器</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">排列方向</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border font-mono text-xs">VBoxContainer</td><td class="px-4 py-2 border">纵向一列</td><td class="px-4 py-2 border">面板「标题 → 内容 → 提示」</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">HBoxContainer</td><td class="px-4 py-2 border">横向一排</td><td class="px-4 py-2 border">血条 + 数字、按钮组</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">GridContainer</td><td class="px-4 py-2 border">二维网格</td><td class="px-4 py-2 border">背包格子、技能栏</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">FlowContainer</td><td class="px-4 py-2 border">满了自动换行</td><td class="px-4 py-2 border">标签云、不定长按钮列表</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 经验：</strong>
            一层容器只做一件事。储物袋的树是 VBox → （标题、分割线、Grid、说明、提示）——
            Grid 只负责 24 个格子，外层 VBox 只负责上下顺序，互不干扰。
          </p>
        </aside>
      </section>

      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">3</span>
          GridContainer：按键顺序自动填格子
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          GridContainer 只有一个关键参数 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">columns</code>。
          子节点按<strong>加入顺序逐行填满</strong>：第 0~5 个在第一行，第 6 个换行。<strong>行数由子节点数量决定</strong>，
          不需要（也没有）<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">rows</code> 参数。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="gridCode" title="grid_container.gd" /></div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            格子的最小尺寸由子节点的 <code>custom_minimum_size</code> 决定，不是由 Grid 决定。
            想让格子 74×64，就给每个 Panel 设 <code>custom_minimum_size = Vector2(74, 64)</code>；
            只设 <code>size</code> 会被容器下一次排版覆盖。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>
            <code>grid.columns = 6</code> 对应 <code>grid-template-columns: repeat(6, 74px)</code>；
            <code>h_separation / v_separation</code> 对应 <code>column-gap / row-gap</code>。
          </p>
        </aside>
      </section>

      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Margin / Center / Flow：三种常见外层
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          面板内容不能贴着边框，需要 <strong>MarginContainer</strong>；只有一个子节点想居中，用 <strong>CenterContainer</strong>；
          子节点数量不定又想自动换行，用 <strong>FlowContainer</strong>。它们都是「只调整子节点矩形」的薄容器。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>MarginContainer</strong>：四条边各加一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">margin_*</code> 主题常量，≈ CSS padding。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>CenterContainer</strong>：把子节点缩到最小尺寸并居中，≈ <code class="bg-slate-100 px-1 rounded text-xs font-mono">margin:auto</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>FlowContainer</strong>：一行放不下就换行，方向可横可纵，≈ <code class="bg-slate-100 px-1 rounded text-xs font-mono">flex-wrap:wrap</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>不设置尺寸</strong>的容器（如 Panel）不是布局容器——往 Panel 里直接加子节点，它们<strong>不会</strong>被自动排列。</span></li>
        </ul>
        <div class="mb-4"><Code language="gdscript" :code="marginCode" title="margin_center_flow.gd" /></div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            「面板 = Panel + MarginContainer + VBox」是最稳的三层结构。Panel 只管画底和边框，
            Margin 只管内边距，VBox 只管纵向顺序。想换边框样式时不会动到布局。
          </p>
        </aside>
      </section>

      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>
          实战：Blitz 储物袋——6×4 格子怎么搭
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">bag_panel.gd</code>
          是这套容器结构的完整例子：一个居中 Panel（540×430）、内衬 20/14 的 Margin、外面一层 VBox
          依次放标题、分割线、GridContainer、说明、操作提示。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="blitzCode" title="bag_panel.gd — _build() (精简)" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          每个格子都是 Panel + Margin + VBox + 两个 Label：上面是物品名，下面是 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">×N</code>。
          物品名用 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">ItemDB.color_of(id)</code> 上色，
          空格子显示一个灰点——<strong>固定槽位顺序</strong>让同一件东西永远在第几格。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="slotCode" title="bag_panel.gd — 单个槽位的结构（示意）" /></div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 真坑（v1.3 截图才逮到）：</strong>
            居中面板曾写成 <code>panel.size = PANEL_SIZE</code> 后接
            <code>panel.set_anchors_and_offsets_preset(PRESET_CENTER)</code>，结果面板变成 <strong>0×0</strong>。
            Control 默认 <code>clip_contents = false</code>，子节点照样溢出显示——文字和格子全在，
            唯独面板底板与描边不画，格子缝隙里直接透出游戏世界。正确做法是显式写四个锚点 + 四个 offset。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>
            固定槽位顺序 ≈ 后端把 <code>map</code> 先转成有序 <code>slice</code> 再渲染——
            遍历 map 的顺序不稳定，用户每次刷新都会看到格子跳位。Blitz 用
            <code>ItemDB.ITEMS.keys()</code> 的声明顺序当唯一顺序，和「API 输出数组而不是对象」是同一条思路。
          </p>
        </aside>
      </section>

      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚠️</span>
          常见错误
        </h2>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 在容器里设 size 不生效：</strong>
            VBox/HBox/Grid 每帧都会重算子节点矩形，你写的 <code>size</code> 会被覆盖。
            想控制大小用 <code>custom_minimum_size</code>（下限）+ <code>size_flags</code>（剩余空间怎么分）。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 把 Panel 当容器用：</strong>
            Panel 只负责绘制底和边框，不会排列子节点。内容全叠在左上角时，不是 Panel 坏了，
            是少了一层 MarginContainer/VBoxContainer。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 忘了撑开纵向空间：</strong>
            Grid 放在 VBox 里时，不设 <code>size_flags_vertical = SIZE_EXPAND_FILL</code>，
            它只会占最小高度，下面的说明文字贴着格子。想让格子区吃掉剩余高度就显式声明。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 子节点超出父容器不会被裁剪：</strong>
            <code>clip_contents</code> 默认是 <code>false</code>。它救过你（0×0 面板仍能显示内容），
            也会骗你（以为面板画出来了）。调试布局时先看父节点的 <code>get_rect()</code>。
          </p>
        </aside>
      </section>

      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>容器每帧替子节点算矩形</strong>——你给约束，它给坐标</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>VBox/HBox 管一维</strong>，Grid 管二维，Flow 管不定长换行</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>GridContainer 只认 columns</strong>，子节点按加入顺序逐行填充</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>尺寸用 custom_minimum_size</strong>，剩余空间用 size_flags，别在容器里硬设 size</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>Panel 不是容器</strong>——内容要自己套 Margin + VBox</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>Blitz 储物袋</strong>：Panel → Margin → VBox → Grid(6 列) → 24 个 Panel 槽位，一行代码不算坐标</span></li>
        </ul>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link route="godot-3-2-theme-system" text="← 上一节：Theme 主题系统" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! inline!" />
        <Link route="godot-3-4-label-richtext" text="下一节：Label 与 RichTextLabel →" animation="none" size="small" class="p-0! text-blue-600! font-medium! bg-transparent! border-none! inline!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, EditorLink, Link, Nav } from 'components'
import { useUserStore } from '@/stores/userProfle'

const userStore = useUserStore()

const navList = [
  { id: "sec-overview", name: "📐 结构总览" },
  { id: "sec-1", name: "为什么用容器" },
  { id: "sec-2", name: "VBox / HBox" },
  { id: "sec-3", name: "GridContainer" },
  { id: "sec-4", name: "Margin / Center" },
  { id: "sec-5", name: "🕹️ Blitz 实战" },
  { id: "sec-6", name: "⚠️ 常见错误" },
  { id: "sec-7", name: "📋 小结" },
]

const boxCode = `# VBox: 从上到下; HBox: 从左到右
func build_stat_row() -> HBoxContainer:
    var row: HBoxContainer = HBoxContainer.new()
    row.add_theme_constant_override("separation", 12)  # 子节点间距

    var name_label: Label = Label.new()
    name_label.text = "精力"
    row.add_child(name_label)

    var bar: ColorRect = ColorRect.new()
    bar.custom_minimum_size = Vector2(160.0, 8.0)      # 下限, 不是 size
    bar.size_flags_vertical = Control.SIZE_SHRINK_CENTER
    row.add_child(bar)

    var value_label: Label = Label.new()
    value_label.text = "45 / 100"
    row.add_child(value_label)
    return row

# VBox 里让某一项吃掉多余高度
var grid: GridContainer = GridContainer.new()
grid.size_flags_vertical = Control.SIZE_EXPAND_FILL
vbox.add_child(grid)`

const gridCode = `# 6 列 × 4 行 = 24 格; 行数由子节点数量自动决定
var grid: GridContainer = GridContainer.new()
grid.columns = 6
grid.add_theme_constant_override("h_separation", 8)
grid.add_theme_constant_override("v_separation", 6)

for i: int in range(24):
    var slot: Panel = Panel.new()
    slot.custom_minimum_size = Vector2(74.0, 64.0)   # 每格的最小尺寸
    grid.add_child(slot)                              # 第 7 个自动换到第二行

# 注意: 没有 grid.rows —— 给 24 个子节点, 它就是 4 行
#       想改行数就改子节点数量, 不要去找 rows 参数`

const marginCode = `# 面板内衬: 四条边各留 20 / 14
var margin: MarginContainer = MarginContainer.new()
margin.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
margin.add_theme_constant_override("margin_left", 20)
margin.add_theme_constant_override("margin_right", 20)
margin.add_theme_constant_override("margin_top", 14)
margin.add_theme_constant_override("margin_bottom", 14)

# CenterContainer: 让子节点缩到最小并居中
var center: CenterContainer = CenterContainer.new()
center.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
center.add_child(title_label)

# FlowContainer: 一行放不下就换行 (横/纵由 horizontal 决定)
var flow: FlowContainer = FlowContainer.new()
flow.add_theme_constant_override("h_separation", 6)
for tag: String in ["火", "冰", "雷", "毒", "风"]:
    var tag_label: Label = Label.new()
    tag_label.text = tag
    flow.add_child(tag_label)`

const blitzCode = `# bag_panel.gd (精简) —— 容器树: Panel → Margin → VBox → Grid
func _build() -> void:
    var panel: Panel = Panel.new()
    # ⚠️ 居中面板必须显式锚点 + offset, 不能 size + PRESET_CENTER 混用
    panel.anchor_left = 0.5; panel.anchor_top = 0.5
    panel.anchor_right = 0.5; panel.anchor_bottom = 0.5
    panel.offset_left = -PANEL_SIZE.x * 0.5
    panel.offset_top = -PANEL_SIZE.y * 0.5
    panel.offset_right = PANEL_SIZE.x * 0.5
    panel.offset_bottom = PANEL_SIZE.y * 0.5
    var sb: StyleBoxFlat = StyleBoxFlat.new()
    sb.bg_color = Color(0.055, 0.065, 0.10)       # 必须不透明
    sb.border_color = Color(0.35, 0.85, 1.0, 0.85)
    sb.set_border_width_all(2)
    sb.set_corner_radius_all(6)
    panel.add_theme_stylebox_override("panel", sb)
    _root.add_child(panel)

    var margin: MarginContainer = MarginContainer.new()
    margin.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    margin.add_theme_constant_override("margin_left", 20)
    margin.add_theme_constant_override("margin_right", 20)
    margin.add_theme_constant_override("margin_top", 14)
    margin.add_theme_constant_override("margin_bottom", 14)
    panel.add_child(margin)

    var col: VBoxContainer = VBoxContainer.new()
    col.add_theme_constant_override("separation", 8)
    margin.add_child(col)

    _title = _label("储物袋", 20, Color(0.98, 0.86, 0.45))
    col.add_child(_title)
    col.add_child(HSeparator.new())          # 标题和格子之间的横线

    _grid = GridContainer.new()
    _grid.columns = COLS                     # 6
    _grid.add_theme_constant_override("h_separation", 8)
    _grid.add_theme_constant_override("v_separation", 6)
    _grid.size_flags_vertical = Control.SIZE_EXPAND_FILL
    col.add_child(_grid)
    _build_slots()                           # 往里塞 24 个 Panel

    _detail = _label("", 13, Color(0.78, 0.86, 0.98))
    col.add_child(_detail)
    _hint = _label("↑↓←→ 选择   E 使用   B / Esc 关闭", 12, Color(0.62, 0.72, 0.86))
    col.add_child(_hint)`

const slotCode = `# 实际写在 _build_slots() 的 for i in range(24) 循环里; 这里抽成一段便于阅读
# 单个槽位: Panel → Margin → VBox → [名字, ×数量]
func _make_slot() -> Panel:
    var slot: Panel = Panel.new()
    slot.custom_minimum_size = SLOT_SIZE     # 74 × 64
    slot.add_theme_stylebox_override("panel", _style_empty)
    _grid.add_child(slot)

    var margin: MarginContainer = MarginContainer.new()
    margin.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    margin.add_theme_constant_override("margin_left", 4)
    margin.add_theme_constant_override("margin_right", 4)
    margin.add_theme_constant_override("margin_top", 4)
    margin.add_theme_constant_override("margin_bottom", 3)
    slot.add_child(margin)

    var col: VBoxContainer = VBoxContainer.new()
    col.add_theme_constant_override("separation", 0)
    margin.add_child(col)

    var name_label: Label = Label.new()
    name_label.horizontal_alignment = HORIZONTAL_ALIGNMENT_CENTER
    name_label.size_flags_vertical = Control.SIZE_EXPAND_FILL
    col.add_child(name_label)

    var count_label: Label = Label.new()
    count_label.horizontal_alignment = HORIZONTAL_ALIGNMENT_CENTER
    count_label.add_theme_font_size_override("font_size", 11)
    col.add_child(count_label)
    return slot`
</script>

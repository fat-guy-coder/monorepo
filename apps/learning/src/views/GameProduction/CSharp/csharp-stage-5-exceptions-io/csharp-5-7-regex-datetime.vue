<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 正则表达式与日期时间</h1>
          <p class="text-sm text-slate-500 mt-1">Regex 五大方法、分组与回溯防护，DateTime 家族、格式化解析与时区处理</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第7节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概述 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么正则和日期时间这么难缠
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          后端代码里有两类东西「语法看着都会，线上天天翻车」：<strong>正则表达式</strong>和<strong>日期时间</strong>。
          日志解析、参数校验、手机号/邮箱格式、订单号提取离不开正则；限流窗口、订单超时、定时任务、跨时区统计离不开时间。
          它们难的不是 API 数量，而是<strong>语义陷阱</strong>：正则可能因为一个嵌套量词把 CPU 打满（ReDoS），
          时间可能因为服务器时区、夏令时、文化格式差出 8 小时甚至半个月。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 类型 / 入口</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么问题</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">模式匹配</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Text.RegularExpressions.Regex</code></td><td class="px-4 py-2 border border-slate-200">校验、提取、替换、切分文本</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">时刻（instant）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTimeOffset</code></td><td class="px-4 py-2 border border-slate-200">全球唯一的时间点，适合存储与传输</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">墙上时间（wall time）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTime</code></td><td class="px-4 py-2 border border-slate-200">日历上的「某年某月某日几点」，带 Kind 标记</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">纯日期 / 纯时间</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateOnly / TimeOnly</code></td><td class="px-4 py-2 border border-slate-200">生日、营业日、闹钟、营业时间，不涉及时区</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">时长（duration）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TimeSpan</code></td><td class="px-4 py-2 border border-slate-200">超时、剩余时间、两个时刻的差</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code>Regex</code> 对应 JS 的 <code>RegExp</code>（<code>/pattern/flags</code>），<code>IsMatch</code> 约等于 <code>regex.test()</code>，<code>Match/Matches</code> 约等于 <code>exec()</code> / <code>matchAll()</code>；
          日期方面，JS 只有 <code>Date</code>（≈ 仓库里的 <code>DateTimeOffset</code>，但 API 更少），日常项目通常配 dayjs / date-fns，
          而 C# 标准库自带 <code>DateTimeOffset</code>、<code>DateOnly</code>、<code>TimeOnly</code>、<code>TimeZoneInfo</code>，相当于把 dayjs 的能力内置了一部分。
          两者共同的坑是：默认格式依赖运行环境的区域设置，跨地区就会解析错。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code>Regex</code> 对应 Go 的 <code>regexp</code> 包，但底层不同：Go 用 RE2 引擎，保证线性时间、不会回溯爆炸，代价是不支持环视和反向引用；
          .NET 默认是回溯引擎，功能全（环视、反向引用、命名分组）但必须自己设超时防 ReDoS。
          Go 的 <code>time.Time</code> 带 <code>Location</code>（类似 <code>DateTimeOffset</code> 的升级版），<code>time.Duration</code> 对应 <code>TimeSpan</code>，
          <code>time.Parse</code> 用固定参考时间 <code>2006-01-02 15:04:05</code>；C# 则用 <code>yyyy-MM-dd HH:mm:ss</code> 模板字符串，
          思路一样：<strong>解析和格式化永远显式指定格式与时区</strong>。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          正则像一本「模式化查字典的说明书」——你写「三个数字后跟一个横线」而不是列出所有号码，说明越泛化越好用，但也越容易写出一条让店员翻遍全店才能确认「没有」的死循环规则（回溯）。
          时间则像国际会议：<strong>全球统一用 UTC 记录开会时刻</strong>（时间点），但每个城市墙上挂的钟各不相同（本地时间），
          「下午 3 点截止」这种说法必须说清是哪个城市的下午 3 点。
          </p>
        </aside>
      </section>

      <!-- 2. Regex 五个核心方法 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Regex 五个核心方法：先会用，再谈快
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Regex</code> 的常用 API 只有五个静态方法，
          掌握它们就能覆盖 90% 的文本处理需求。所有方法都支持传入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RegexOptions</code> 和超时，下面先看最基础形态。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端等价</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Regex.IsMatch</code></td><td class="px-4 py-2 border border-slate-200">bool</td><td class="px-4 py-2 border border-slate-200">只要「是否匹配」，校验首选</td><td class="px-4 py-2 border border-slate-200"><code>regex.test(s)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Regex.Match</code></td><td class="px-4 py-2 border border-slate-200">Match</td><td class="px-4 py-2 border border-slate-200">只取<strong>第一个</strong>匹配及分组</td><td class="px-4 py-2 border border-slate-200"><code>s.match(re)</code>（非全局）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Regex.Matches</code></td><td class="px-4 py-2 border border-slate-200">MatchCollection</td><td class="px-4 py-2 border border-slate-200">取<strong>全部</strong>匹配</td><td class="px-4 py-2 border border-slate-200"><code>s.matchAll(re)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Regex.Replace</code></td><td class="px-4 py-2 border border-slate-200">string</td><td class="px-4 py-2 border border-slate-200">替换，支持 <code>$1</code> 分组引用或回调</td><td class="px-4 py-2 border border-slate-200"><code>s.replace(re, fn)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Regex.Split</code></td><td class="px-4 py-2 border border-slate-200">string[]</td><td class="px-4 py-2 border border-slate-200">按正则切分（分隔符不固定时）</td><td class="px-4 py-2 border border-slate-200"><code>s.split(re)</code></td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeRegexBasic" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outRegexBasic" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Match.Success</code> 是判断是否命中的唯一正确方式；没命中时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Match.Value</code> 是空字符串而不是 null。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Groups[0]</code> 是整个匹配，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Groups[1]</code> 起是捕获分组；命名分组用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Groups["name"]</code> 更可读，也支持 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Groups["name"].Success</code> 判断可选分组是否出现。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>替换字符串里 C# 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">$1</code> 引用编号分组，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">${name}</code> 引用命名分组（JS 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">$&lt;name&gt;</code>）；要替换成字面量 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">$</code> 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">$$</code>。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>静态方法 <code>Regex.IsMatch(input, pattern)</code> 内部会缓存最近用过的模式，偶尔用一次没问题；
          但在高频循环（每秒上万次）里，应把 <code>new Regex(pattern, options, timeout)</code> 提到循环外创建一次复用，或者干脆用下一节的源码生成 <code>[GeneratedRegex]</code>。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要拿正则去解析嵌套结构（HTML、JSON、XML）。正则只适合<strong>正则语言</strong>（扁平、无嵌套的文本）；
          遇到嵌套标签或转义字符串，请用 <code>AngleSharp</code>、<code>System.Text.Json</code>、<code>XDocument</code> 等真正的解析器。
          另外，JS 那种「字面量 <code>/\\d+/</code>」写法 C# 没有，C# 模式写在普通字符串或逐字字符串（<code>@"..."</code>）里，反斜杠记得用逐字字符串省事。</p>
        </aside>
      </section>

      <!-- 3. 元字符、量词与分组 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          元字符、量词与分组
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          正则的语法可以分成四块：<strong>字符类</strong>（匹配什么字符）、<strong>量词</strong>（匹配几次）、<strong>锚点</strong>（匹配位置）、<strong>分组</strong>（打包 + 捕获）。
          先记住最常用的一张表，剩下的边用边查。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">元字符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">.</code></td><td class="px-4 py-2 border border-slate-200">任意单字符（默认不含换行）</td><td class="px-4 py-2 border border-slate-200"><code>a.c</code> 匹配 abc、a1c</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">^ $</code></td><td class="px-4 py-2 border border-slate-200">行的开头 / 结尾（默认整串首尾）</td><td class="px-4 py-2 border border-slate-200"><code>^ERROR</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">* + ? {n,m}</code></td><td class="px-4 py-2 border border-slate-200">0+ 次 / 1+ 次 / 0 或 1 次 / n~m 次</td><td class="px-4 py-2 border border-slate-200"><code>\d{2,4}</code> 匹配 2~4 位数字</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">[abc] [^abc]</code></td><td class="px-4 py-2 border border-slate-200">字符集合 / 排除集合</td><td class="px-4 py-2 border border-slate-200"><code>[A-Za-z0-9_-]+</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">\d \w \s</code></td><td class="px-4 py-2 border border-slate-200">数字 / 单词字符 / 空白（大写为取反）</td><td class="px-4 py-2 border border-slate-200"><code>\s+</code> 匹配一段空白</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">\b</code></td><td class="px-4 py-2 border border-slate-200">单词边界（位置锚点）</td><td class="px-4 py-2 border border-slate-200"><code>\bcat\b</code> 不匹配 category</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">|</code></td><td class="px-4 py-2 border border-slate-200">或（优先级最低，常配分组）</td><td class="px-4 py-2 border border-slate-200"><code>^(GET|POST)$</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">(...) (?&lt;name&gt;...)</code></td><td class="px-4 py-2 border border-slate-200">捕获分组 / 命名捕获分组</td><td class="px-4 py-2 border border-slate-200"><code>(?&lt;id&gt;\d+)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">(?:...)</code></td><td class="px-4 py-2 border border-slate-200">非捕获分组（只分组不占编号）</td><td class="px-4 py-2 border border-slate-200"><code>(?:https?|ftp)://</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">(?=...) (?!...)</code></td><td class="px-4 py-2 border border-slate-200">正向 / 负向先行断言（环视）</td><td class="px-4 py-2 border border-slate-200"><code>\d+(?=px)</code> 只取 px 前的数字</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">贪婪 vs 懒惰：量词后面的问号</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          量词默认是<strong>贪婪</strong>的：能多吃就多吃。在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"&lt;a&gt;&lt;b&gt;"</code> 上，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;.*&gt;</code> 会一口吞掉整个字符串，匹配到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;a&gt;&lt;b&gt;</code>；
          加上问号变成<strong>懒惰</strong>的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;.*?&gt;</code>，就只匹配 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;a&gt;</code>。
          所有量词都能懒惰化：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">*? +? ?? {n,m}?</code>。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>.NET 的 <code>\d</code> 默认匹配<strong>所有 Unicode 十进制数字</strong>（包括全角数字、阿拉伯文数字），而 JS / Go 的 <code>\d</code> 只匹配 ASCII 0-9。
          如果要严格只认 ASCII 数字，用 <code>[0-9]</code>，或者加 <code>RegexOptions.ECMAScript</code>（会关闭部分 .NET 特性）。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          写完上面的表，你在 Go 里会发现两处写法差异：Go 的 <code>regexp</code> 用 <code>(?P&lt;name&gt;\d+)</code> 表示命名分组（C# 是 <code>(?&lt;name&gt;\d+)</code>），
          而且 Go 的 RE2 引擎<strong>不支持</strong> <code>(?=...)</code>、<code>(?!...)</code>、<code>(?&lt;=...)</code> 和反向引用——不是语法错，是设计上就不提供，以保证线性时间。
          所以从 Go 转 C# 会解锁更多写法，但也意味着要自己承担回溯风险。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          贪婪匹配像自助餐「先装满盘子再放回去」——<code>.*</code> 先把整条街的东西都装走，发现后面要求的 <code>&gt;</code> 对不上，再一个字符一个字符往回放；
          懒惰匹配则像「先拿最小的，不够再加」。回溯的过程就是「放回去重选」，<code>(a+)+</code> 这种嵌套量词会有<strong>指数级</strong>的放回组合。
          </p>
        </aside>
      </section>

      <!-- 4. RegexOptions、超时与源码生成 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          RegexOptions、超时与源码生成
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把正则从「能跑」升级到「生产可用」需要三件事：<strong>选对选项</strong>、<strong>加上超时</strong>、<strong>复用编译结果</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">RegexOptions</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">IgnoreCase</code></td><td class="px-4 py-2 border border-slate-200">忽略大小写</td><td class="px-4 py-2 border border-slate-200">邮箱域名、关键字匹配</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Multiline</code></td><td class="px-4 py-2 border border-slate-200"><code>^ $</code> 改为匹配每一行的首尾</td><td class="px-4 py-2 border border-slate-200">在整段日志里筛行</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Singleline</code></td><td class="px-4 py-2 border border-slate-200"><code>.</code> 也能匹配换行符</td><td class="px-4 py-2 border border-slate-200">跨行提取一个块</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">IgnorePatternWhitespace</code></td><td class="px-4 py-2 border border-slate-200">忽略模式里的空白，可写 <code># 注释</code></td><td class="px-4 py-2 border border-slate-200">复杂长正则排版</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">CultureInvariant</code></td><td class="px-4 py-2 border border-slate-200">不依赖当前区域设置</td><td class="px-4 py-2 border border-slate-200">默认行为，显式写更保险</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">NonBacktracking</code>（.NET 7+）</td><td class="px-4 py-2 border border-slate-200">禁止回溯，保证线性时间</td><td class="px-4 py-2 border border-slate-200">处理不可信输入；不支持环视/反向引用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">Compiled</code></td><td class="px-4 py-2 border border-slate-200">生成 IL 提升匹配速度</td><td class="px-4 py-2 border border-slate-200">高频重复匹配；有 JIT 启动成本</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">回溯是怎么把 CPU 打满的</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>模式 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">^(a+)+$</code> 遇到 30 个 <code>a</code> 后面跟一个 <code>!</code>。</li>
          <li>引擎先尝试把 30 个 <code>a</code> 全交给外层分组，再让内层 <code>a+</code> 回退一个……发现末尾是 <code>!</code> 不是 <code>$</code>。</li>
          <li>于是外层分组把最后一个 <code>a</code> 让给下一次循环，内层再重新分配，产生 2<sup>30</sup> 级别的切分组合。</li>
          <li>没有超时保护时，这一次 <code>IsMatch</code> 就能占满一个 CPU 核心，多个并发请求直接拖垮服务（ReDoS）。</li>
          <li>解决：① 给 <code>Regex</code> 构造函数传 <code>TimeSpan</code> 超时；② 简化模式避免嵌套量词；③ 对不可信输入考虑 <code>RegexOptions.NonBacktracking</code>。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeRegexOptions" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outRegexOptions" title="📟 Terminal" />
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">.NET 7+：源码生成的正则</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[GeneratedRegex]</code> 在<strong>编译期</strong>把正则模式生成成普通的 C# 方法实现：
          运行时零解析开销，对 NativeAOT / 裁剪友好，也能被 IDE 静态检查。写法固定为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial</code> 类里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial</code> 方法。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeGeneratedRegex" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outGeneratedRegex" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>RegexOptions.Compiled</code> 类似于 JS 里 V8 对热点正则的 JIT 优化，但你没法用开关精确控制；
          <code>[GeneratedRegex]</code> 则像 Vite 在构建期把正则/模板编译成静态产物——把运行时成本挪到编译期。
          JS 中没有原生对应物，这也是 .NET / Java 这类 AOT 编译器生态特有的优化思路。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          ① 任何来自用户输入的正则匹配都传超时（如 200ms~1s）；
          ② 模式固定且高频的正则用 <code>[GeneratedRegex]</code>；
          ③ 能不用正则就别用：前缀判断用 <code>StartsWith</code>，简单分隔用 <code>string.Split</code>，域名/IP 校验用 <code>Uri</code> / <code>IPAddress.TryParse</code>；
          ④ 复杂正则加 <code>IgnorePatternWhitespace</code> 分行写注释，方便 review。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code>RegexOptions.Compiled</code> 不是无脑赚——每个模式首次使用要动态生成 IL，有启动开销和内存占用；
          如果模式只用一次反而更慢。配合 <code>[GeneratedRegex]</code> 时不要再加 <code>Compiled</code>（源码生成已经等价且更优）。
          另外 <code>NonBacktracking</code> 虽然安全，但不支持环视、反向引用、原子组，<code>\b</code> 等少数构造行为也有细微差异，迁移前先测。</p>
        </aside>
      </section>

      <!-- 5. 实战：解析日志 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战：用命名分组解析日志行
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          需求：读取一批结构不完全一致的日志行，提取 ISO 8601 时间戳、日志级别、服务名和消息；非法行跳过而不是崩溃；
          同时统计 ERROR 条数。这里把命名分组（可读）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Match.Success</code>（分流）、
          超时保护（安全）和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTimeOffset.TryParse</code>（严格解析）串起来。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeLogParser" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outLogParser" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          几个值得注意的设计点：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Match.Success</code> 而不是异常来跳过非法行——预期内的解析失败不该靠 <code>try/catch</code> 做流程控制。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>时间戳字符串用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTimeOffset.TryParse</code> 再解析，而不是在正则里手算——正则负责「切字段」，类型解析交给类型本身的解析器。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>正则对象在循环外创建一次，循环里只做 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Match</code>，避免每行重复构造/编译。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>输出统一转成 UTC（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ts.UtcDateTime</code>），读日志的人不会被不同服务器的本地时区绕晕。</span>
          </li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果日志量非常大（每秒几十万行），可以再加一层 <code>IndexOf</code> 快速短路：
          先判断行里有没有 <code>[ERROR]</code> 之类关键字，只有命中的行才跑正则。实际项目里更推荐直接使用 <code>System.Diagnostics.Activity</code> 结构化日志 + JSON 序列化，让解析变成反序列化。</p>
        </aside>
      </section>

      <!-- 6. 日期时间家族 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          日期时间家族：一张表搞清五个类型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          学 C# 时间的第一课不是记方法，而是<strong>选对类型</strong>。选错类型是后续所有时区 bug 的根源。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否带时区</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">DateTime</code></td><td class="px-4 py-2 border border-slate-200">墙上时间 + <code>Kind</code>（Utc/Local/Unspecified）</td><td class="px-4 py-2 border border-slate-200">只有标记，不存偏移量</td><td class="px-4 py-2 border border-slate-200">与旧 API/数据库交互；明确为 UTC 的场景</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">DateTimeOffset</code></td><td class="px-4 py-2 border border-slate-200">时间点 + 相对 UTC 的偏移量</td><td class="px-4 py-2 border border-slate-200">带固定偏移（如 +08:00）</td><td class="px-4 py-2 border border-slate-200">存库、API 传输、跨时区系统（<strong>首选</strong>）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">DateOnly</code>（.NET 6+）</td><td class="px-4 py-2 border border-slate-200">只有年月日</td><td class="px-4 py-2 border border-slate-200">无</td><td class="px-4 py-2 border border-slate-200">生日、账单日、签到日、交易日</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">TimeOnly</code>（.NET 6+）</td><td class="px-4 py-2 border border-slate-200">只有时分秒（含小数秒）</td><td class="px-4 py-2 border border-slate-200">无</td><td class="px-4 py-2 border border-slate-200">营业时间、闹钟、课程表</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">TimeSpan</code></td><td class="px-4 py-2 border border-slate-200">一段时长（刻度数）</td><td class="px-4 py-2 border border-slate-200">无</td><td class="px-4 py-2 border border-slate-200">超时、缓存 TTL、两个时刻的差</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeDateTypes" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outDateTypes" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code>DateTimeOffset</code> 像机票上的「起飞时间 09:30（UTC+8）」——既有当地钟面数字，又有相对标准时间的偏移，谁都换算得出来；
          <code>DateTime</code> 像一张没写城市的便签「9 点半开会」——写着 <code>Kind=Unspecified</code> 时你根本不知道是哪个时区的九点半；
          <code>DateOnly</code> 像日历上的「12 月 15 日」，它本来就不该有几点几分；<code>TimeSpan</code> 像沙漏，量的是「过了多久」而不是「几点」。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code>DateTimeOffset</code> 只记录<strong>创建时的偏移量</strong>，不是完整时区规则。
          夏令时切换后，同一个 Offset 不能自动判断该不该调钟；需要按地区做未来时间换算时应存 <code>TimeZoneInfo.Id</code> 或 IANA 时区名（如 <code>Asia/Shanghai</code>）+ UTC 时间点，
          展示时用 <code>TimeZoneInfo.ConvertTime</code> 现算。另外 <code>DateTime.Kind</code> 经过 JSON/数据库往返常会丢失，不要依赖它跨越边界。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code>time.Time</code> 内部同时保存「UTC 纳秒 + Location」，一个类型就近似覆盖了 <code>DateTimeOffset</code> + 时区规则，
          所以 Go 代码里传 <code>time.Time</code> 不太会丢时区；C# 把「偏移量」(<code>DateTimeOffset</code>) 和「时区规则」(<code>TimeZoneInfo</code>) 拆成了两样，
          复杂一点但边界清晰。数据库层面类似：PostgreSQL 的 <code>timestamptz</code> 存的是 UTC 瞬态，而 <code>timestamp without time zone</code> 对应 <code>DateTime</code> 的墙上时间语义。</p>
        </aside>
      </section>

      <!-- 7. TimeSpan 与日期运算 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          TimeSpan 与日期运算
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TimeSpan</code> 表示时间间隔，单位是「刻度（tick，100 纳秒）」。
          两个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTime</code> 相减得到 <code>TimeSpan</code>，<code>DateTime</code> 加 <code>TimeSpan</code> 得到新的 <code>DateTime</code>。
          最容易混淆的是 <code>TotalHours</code>（总小时数，小数）和 <code>Hours</code>（小时分量，0~23）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeTimeSpan" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outTimeSpan" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Days / Hours / Minutes / Seconds</code> 是各分量（可能为负）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TotalDays / TotalHours / TotalMinutes / TotalSeconds</code> 才是总量。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>TimeSpan 也能用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TimeSpan.FromMinutes(30)</code> 这类静态工厂构造，比 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new TimeSpan(0, 30, 0)</code> 可读性好得多。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTimeOffset.UnixEpoch</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToUnixTimeSeconds()</code> 可在 Unix 时间戳与时间点之间互转，接口签名、缓存过期时间、JWT <code>exp</code> 字段都常用它。</span>
          </li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>做「加 1 个月」这类日历运算时用 <code>DateTime.AddMonths(1)</code>，不要 <code>AddDays(30)</code>——各月天数不同。
          注意 <code>DateTime.AddMonths</code> 对月末的规则：<code>2026-01-31</code> 加一个月得到 <code>2026-02-28</code>（自动截断到有效日期）。</p>
        </aside>
      </section>

      <!-- 8. 格式化与解析 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          格式化与解析：把 Culture 钉死
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          日期和字符串互转是时区 bug 之外的第二大坑。核心原则：<strong>凡是跨边界（API、日志、数据库、配置文件）的格式，都必须显式指定格式和 <code>CultureInfo.InvariantCulture</code></strong>，
          绝不依赖 <code>DateTime.ToString()</code> / <code>DateTime.Parse()</code> 的当前区域默认行为。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">格式符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例输出</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">yyyy MM dd</code></td><td class="px-4 py-2 border border-slate-200">年 / 月 / 日（补零）</td><td class="px-4 py-2 border border-slate-200">2026-12-05</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">HH mm ss</code></td><td class="px-4 py-2 border border-slate-200">24 小时制时 / 分 / 秒</td><td class="px-4 py-2 border border-slate-200">09:05:07</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">fff</code></td><td class="px-4 py-2 border border-slate-200">毫秒（3 位）</td><td class="px-4 py-2 border border-slate-200">123</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">zzz</code></td><td class="px-4 py-2 border border-slate-200">偏移量（仅 DateTimeOffset）</td><td class="px-4 py-2 border border-slate-200">+08:00</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">o</code>（标准格式）</td><td class="px-4 py-2 border border-slate-200">ISO 8601 往返格式，保精度</td><td class="px-4 py-2 border border-slate-200">2026-12-15T09:30:12.0000000Z</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">d / D / t / T</code></td><td class="px-4 py-2 border border-slate-200">短日期 / 长日期 / 短时间 / 长时间</td><td class="px-4 py-2 border border-slate-200">随文化变化，禁止跨系统使用</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeParse" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outParse" title="📟 Terminal" />
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">执行流程：一次安全的字符串转时间</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>拿到原始字符串，先确定它的来源格式（ISO 8601？日志格式？用户输入？）。</li>
          <li>能用 <code>TryParseExact</code> 就不用 <code>Parse</code>：显式格式 + <code>CultureInfo.InvariantCulture</code>，不抛异常、不受服务器区域影响。</li>
          <li>根据字符串语义选择 <code>DateTimeStyles</code>：无时区信息且约定为 UTC 时用 <code>AssumeUniversal | AdjustToUniversal</code>；带 <code>+08:00</code> 的用 <code>DateTimeOffset.TryParse</code>。</li>
          <li>检查返回值 <code>bool</code> / <code>Match.Success</code>，失败走业务分支（提示、跳过、记日志），不要用异常控流。</li>
          <li>需要在业务中运算时统一转成 UTC 或保留 <code>DateTimeOffset</code>；只在展示给用户时转本地/目标时区并格式化。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 的 <code>new Date("2026-12-15")</code> 的坑和 C# 的 <code>DateTime.Parse</code> 同源：对无时区字符串的解析规则是<strong>约定</strong>而非无歧义（纯日期字符串在 JS 里按 UTC 解析，带时间的本地格式按本地解析）。
          前端项目用 dayjs 的 <code>dayjs(str, format, true)</code> 严格模式，C# 对应 <code>DateTime.TryParseExact(..., "yyyy-MM-dd", ..., DateTimeStyles.None, out _)</code>；
          JS 的 <code>Intl.DateTimeFormat</code> 类似 C# 的 <code>ToString(format, CultureInfo)</code>，都是展示层本地化、存储层 ISO/UTC。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里写 <code>time.Parse("2006-01-02 15:04:05", s)</code>，C# 里写 <code>DateTime.TryParseExact(s, "yyyy-MM-dd HH:mm:ss", CultureInfo.InvariantCulture, ...)</code>——
          两者思路一致。但 Go 默认 <code>time.Parse</code> 不带区域歧义、输出用 <code>t.Format("2006-01-02")</code> 也是常量参考时间；
          C# 的坑多一层 <code>CultureInfo</code>，从 Go 转过来最容易忘记传 <code>InvariantCulture</code> 就被服务器区域设置坑。
          写 C# 时把 <code>CultureInfo.InvariantCulture</code> 当成习惯，就像 Go 里解析时间时记住 <code>time.UTC</code> 一样。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          ① API/数据库/日志统一使用 ISO 8601（<code>o</code> 格式或 <code>DateTimeOffset</code>）；
          ② 解析用 <code>TryParseExact</code> + <code>InvariantCulture</code>，并且注意 <code>MM</code> 是两位月份、<code>M</code> 是一位月份，<code>yyyy-MM-dd</code> 解析不了 <code>2026-2-5</code>；
          ③ 序列化走 <code>System.Text.Json</code> 默认的 ISO 8601 即可，不要手拼字符串；
          ④ 给用户展示时才按目标时区 + 目标 Culture 格式化。</p>
        </aside>
      </section>

      <!-- 9. 时区 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          时区：UTC、本地时间与转换
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          后端的黄金法则：<strong>内部统一用 UTC 存储和运算，只在最外层输入/输出处做时区转换。</strong>
          服务器可能部署在 UTC 容器里，用户可能在北京、东京、纽约；如果你在业务代码里写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTime.Now</code>，等于把「服务器所在时区」偷偷写进了业务逻辑。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">建议</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">DateTime.Now</code></td><td class="px-4 py-2 border border-slate-200">服务器本地墙上时间，<code>Kind=Local</code></td><td class="px-4 py-2 border border-slate-200">业务代码里尽量不用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">DateTime.UtcNow</code></td><td class="px-4 py-2 border border-slate-200">UTC 时间，<code>Kind=Utc</code></td><td class="px-4 py-2 border border-slate-200">需要 <code>DateTime</code> 时用这个</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">DateTimeOffset.UtcNow</code></td><td class="px-4 py-2 border border-slate-200">UTC 时间点 + 零偏移</td><td class="px-4 py-2 border border-slate-200"><strong>首选</strong>「现在」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">TimeZoneInfo.ConvertTime</code></td><td class="px-4 py-2 border border-slate-200">在时区之间转换（含夏令时规则）</td><td class="px-4 py-2 border border-slate-200">按地区换算用这个</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeTimezone" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outTimezone" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          ① 不要用 <code>DateTime.Now</code> 生成订单时间、日志时间、Token 过期时间——换台服务器/换个容器时区，结果就变了；
          ② 不要把 <code>DateTime</code> 的 Local 值与 Utc 值直接比较或相减，C# <strong>不会</strong>自动换算，会按墙上数字硬算；
          ③ 夏令时会让某些本地时间「不存在」（春季跳表）或「出现两次」（秋季回拨），所以「每天凌晨 2 点执行」这类任务必须用带时区的调度器（如 Quartz.NET / Hangfire 指定时区）而不是简单加 24 小时。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          前端里 <code>new Date()</code> 对应 <code>DateTimeOffset.Now</code>，<code>Date.now()</code> 对应 <code>DateTimeOffset.UtcNow.ToUnixTimeMilliseconds()</code>；
          浏览器里显示时间用 <code>Intl.DateTimeFormat</code> 按用户时区渲染，C# 后端展示时用 <code>TimeZoneInfo.ConvertTime</code> + <code>CultureInfo</code>。
          最佳分工是：后端 API 一律返回 UTC/ISO 8601（带 Z 或偏移），前端用 <code>Intl</code> 转成本地展示——永远不要在中间层丢时区信息。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          在 Go 里你会写 <code>time.Now().UTC()</code>、<code>t.In(loc)</code>、<code>time.LoadLocation("Asia/Shanghai")</code>，对应 C# 的
          <code>DateTimeOffset.UtcNow</code>、<code>TimeZoneInfo.ConvertTime</code>、<code>TimeZoneInfo.FindSystemTimeZoneById("Asia/Shanghai")</code>。
          差别：Go 的 Location 在系统缺 tzdata 时会失败（容器需装 <code>tzdata</code> 或 import <code>time/tzdata</code>），.NET 在 Windows/Linux 上都能识别 IANA ID（依赖系统/ICU），
          但容器镜像仍建议确认时区数据库完整。生产上缓存 <code>TimeZoneInfo</code> 实例，别在请求热路径里反复 <code>FindSystemTimeZoneById</code>。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与最佳实践
        </h2>

        <h3 class="text-base font-semibold text-slate-700 mb-2">错误 1：DateTime 是值类型，运算结果不会自动写回</h3>
        <p class="text-slate-600 mb-2 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTime</code> 是<strong>不可变的 struct</strong>：赋值是拷贝，所有 <code>Add...</code> 方法都返回新实例。
          这与 JS <code>Date</code> 的 <code>setHours</code> 原地修改完全不同。把 DateTime 放进 <code>List</code> 或属性里时，取出来的是副本，忘赋值就丢了修改。
          推而广之，<strong>自己写的可变 struct</strong>（含 setter 的结构体）也有同样的「改副本」陷阱——C# 最佳实践是尽量把 struct 设计成只读（<code>readonly struct</code>），需要修改就返回新值。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeStructTrap" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outStructTrap" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code>dates[0].AddDays(1);</code> 不会报错（编译器可能给提示），但结果直接丢弃；
          <code>list[0] = list[0].AddDays(1);</code> 才会写回。对比 JS：<code>dates[0].setDate(d+1)</code> 是原地修改，两种语义别混。
          同理，<code>DateTime</code> 作为方法参数传入后，在被调方法里 <code>AddDays</code> 也不影响调用方的值——需要返回新值或使用 <code>ref</code>/包装类。</p>
        </aside>

        <h3 class="text-base font-semibold text-slate-700 mb-2">错误 2：依赖当前时区与文化设置</h3>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          ① <code>DateTime.Now</code> / <code>DateTime.Parse("03/04/2026")</code> 的结果取决于运行环境的时区与区域设置，本机测试通过不代表服务器一致；
          ② <code>ToString("d")</code>、<code>DateTime.Parse("2026年12月15日")</code> 等在 <code>InvariantCulture</code> 下会失败；
          ③ <code>DateTime.TryParse("12/13/2026", ...)</code> 在 en-US 下解析成 12 月 13 日，在 zh-CN 等把「月/日」顺序反过来或月份不能大于 12 的文化下直接失败，非常隐蔽。
          统一改用 <code>TryParseExact</code> + <code>InvariantCulture</code>，输出用格式化字符串或 <code>"o"</code>。</p>
        </aside>

        <h3 class="text-base font-semibold text-slate-700 mb-2">错误 3：正则表达式没有超时、乱用回溯</h3>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          ① <code>new Regex(pattern)</code> 默认无限超时，用户可控的输入可能触发 ReDoS；
          ② <code>.*</code> 贪婪容易一次吞掉过多内容，必要时用 <code>.*?</code> 或更具体的 <code>[^"]*</code>；
          ③ 高频匹配别在循环里反复 <code>Regex.IsMatch(s, pattern)</code> 静态调用（虽内部有缓存，仍有查表与锁开销），提到循环外或 <code>[GeneratedRegex]</code>；
          ④ 不要把 <code>RegexOptions.Compiled</code> 用在只执行几次的模式上；
          ⑤ 正则里拼进用户输入时先 <code>Regex.Escape(userInput)</code>，否则用户的 <code>.*</code> 会改变你的匹配语义。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践清单：</strong>
          ① 时间存储统一 UTC / <code>DateTimeOffset</code>，展示层再转时区；
          ② 所有跨边界日期字符串用 ISO 8601，解析用 <code>TryParseExact</code> + <code>InvariantCulture</code>；
          ③ 正则固定模式用 <code>[GeneratedRegex]</code>（.NET 7+），其他情况构造时带 <code>TimeSpan</code> 超时；
          ④ 命名分组提高可读性，可选分组判断用 <code>Group.Success</code>；
          ⑤ 在单元测试里显式设置 <code>CultureInfo.CurrentCulture = CultureInfo.InvariantCulture</code> 或在不同 culture 下跑一遍，防止本机通过服务器翻车。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记忆口诀——「正则要超时，分组要命名；时间存 UTC，解析钉死 Culture；DateTime 是值，用完要赋回」。
          写新代码时先问自己：这个时间是时间点、墙上时间还是时长？这个字符串解析失败时应该抛异常还是返回 false？答案清楚了，代码就不会写歪。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">主题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键 API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">匹配与提取</td><td class="px-4 py-2 border border-slate-200"><code>IsMatch / Match / Matches / Replace / Split</code></td><td class="px-4 py-2 border border-slate-200">先看 <code>Success</code>，命名分组更好读</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">模式语法</td><td class="px-4 py-2 border border-slate-200">字符类、量词、锚点、分组、环视</td><td class="px-4 py-2 border border-slate-200">默认贪婪，<code>*?</code> 懒惰；.NET 支持环视，Go RE2 不支持</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">性能与安全</td><td class="px-4 py-2 border border-slate-200"><code>RegexOptions</code>、超时、<code>[GeneratedRegex]</code></td><td class="px-4 py-2 border border-slate-200">防 ReDoS：超时 + 减少嵌套量词；固定模式编译期生成</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">类型选择</td><td class="px-4 py-2 border border-slate-200"><code>DateTime / DateTimeOffset / DateOnly / TimeOnly / TimeSpan</code></td><td class="px-4 py-2 border border-slate-200">时间点用 <code>DateTimeOffset</code>，纯日期时间用 <code>DateOnly/TimeOnly</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">格式化解析</td><td class="px-4 py-2 border border-slate-200"><code>TryParseExact / ToString(format, culture)</code></td><td class="px-4 py-2 border border-slate-200">显式格式 + <code>InvariantCulture</code>，跨边界用 ISO 8601</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">时区</td><td class="px-4 py-2 border border-slate-200"><code>UtcNow / ConvertTime(FromUtc) / TimeZoneInfo</code></td><td class="px-4 py-2 border border-slate-200">内部 UTC，展示层转换；别在业务里用 <code>DateTime.Now</code></td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>正则是一把精密手术刀：简单校验优先用字符串方法，复杂提取用命名分组，所有不可信输入都要有超时保护。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>时间问题 80% 源于「类型选错」和「隐式依赖环境」；把 <code>DateTimeOffset</code>、ISO 8601、<code>InvariantCulture</code> 作为默认选项，坑会少一大半。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>下一节进入 XML 与配置读取：<code>XDocument</code> 的 LINQ to XML 查询、<code>XmlReader</code> 流式读写、XXE 防护，以及 .NET 的 <code>IConfiguration</code> 配置体系。</span>
          </li>
        </ul>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-5-6-json-system-text'" text="← 上一节：System.Text.Json 序列化" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-5-8-xml-config'" text="下一节：XML 与配置读取 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: 'sec-1', name: '概述：两类难缠的知识' },
  { id: 'sec-2', name: 'Regex 五个核心方法' },
  { id: 'sec-3', name: '元字符、量词与分组' },
  { id: 'sec-4', name: 'RegexOptions 与回溯防护' },
  { id: 'sec-5', name: '实战：解析日志行' },
  { id: 'sec-6', name: '日期时间家族' },
  { id: 'sec-7', name: 'TimeSpan 与日期运算' },
  { id: 'sec-8', name: '格式化与解析' },
  { id: 'sec-9', name: '时区与 UTC' },
  { id: 'sec-10', name: '常见错误与最佳实践' },
  { id: 'sec-11', name: '小结' },
]

const codeRegexBasic = `using System.Text.RegularExpressions;

string text = "user=alice, role=admin, age=28";

// 1) IsMatch：只问"有没有"匹配
Console.WriteLine(Regex.IsMatch(text, @"\\d+"));      // True
Console.WriteLine(Regex.IsMatch(text, @"\\d{4,}"));   // False

// 2) Match：只取第一个匹配
Match first = Regex.Match(text, @"user=(?<name>\\w+)");
Console.WriteLine(first.Success);                    // True
Console.WriteLine(first.Value);                      // user=alice
Console.WriteLine(first.Groups["name"].Value);       // alice

// 3) Matches：取全部匹配
foreach (Match m in Regex.Matches(text, @"(?<key>\\w+)=(?<val>\\w+)"))
{
    Console.WriteLine($"{m.Groups["key"].Value} => {m.Groups["val"].Value}");
}
// user => alice
// role => admin
// age => 28

// 4) Replace：用 $1/$2 引用编号分组（把 key=value 列表改写成类 JSON 片段）
string query = "a=1,b=2,c=3";
string converted = Regex.Replace(query, @"(\\w+)=(\\w+)", "\\"$1\\": $2");
Console.WriteLine(converted);                        // "a": 1,"b": 2,"c": 3

// 5) Split：正则切分
string csv = "apple,,banana,,";
Console.WriteLine(Regex.Split(csv, ",").Length);     // 5（保留空项）
Console.WriteLine(Regex.Split(csv, ",+").Length);    // 3（连续逗号算一个分隔符）`

const outRegexBasic = `$ dotnet run
True
False
True
user=alice
alice
user => alice
role => admin
age => 28
"a": 1,"b": 2,"c": 3
5
3`

const codeRegexOptions = `using System.Text.RegularExpressions;

// 构造函数：一次性创建 + 编译 + 超时保护
var email = new Regex(
    @"^[\\w.%+-]+@[\\w.-]+\\.[A-Za-z]{2,}$",
    RegexOptions.IgnoreCase | RegexOptions.Compiled,
    TimeSpan.FromMilliseconds(200));

string[] inputs = { "Alice@Example.com", "bad@@mail", "ok.user+tag@sub.domain.cn" };
foreach (string candidate in inputs)
{
    Console.WriteLine($"{candidate,-28} => {email.IsMatch(candidate)}");
}
// Alice@Example.com            => True
// bad@@mail                    => False
// ok.user+tag@sub.domain.cn    => True

// 多行模式：^ 和 $ 按行匹配
string log = "INFO start\\nERROR disk full\\nWARN retry";
foreach (Match m in Regex.Matches(log, @"^ERROR.*$", RegexOptions.Multiline))
{
    Console.WriteLine("命中: " + m.Value);            // 命中: ERROR disk full
}

// Singleline：让 . 也能匹配换行
Console.WriteLine(Regex.IsMatch("<a>\\n<b>", "<a>.*<b>", RegexOptions.Singleline)); // True

// 灾难性回溯：嵌套量词 (a+)+ 遇到失败后缀会指数级回溯
var risky = new Regex(@"^(a+)+$", RegexOptions.None, TimeSpan.FromMilliseconds(100));
try
{
    risky.IsMatch(new string('a', 30) + "!");
}
catch (RegexMatchTimeoutException)
{
    Console.WriteLine("匹配超时：模式存在回溯风险"); // 匹配超时：模式存在回溯风险
}`

const outRegexOptions = `$ dotnet run
Alice@Example.com            => True
bad@@mail                    => False
ok.user+tag@sub.domain.cn    => True
命中: ERROR disk full
True
匹配超时：模式存在回溯风险`

const codeGeneratedRegex = `using System.Text.RegularExpressions;

Console.WriteLine(Patterns.Phone().IsMatch("13800138000")); // True
Console.WriteLine(Patterns.Phone().IsMatch("12345"));       // False
// 校验用锚定模式 ^...$，提取用不带锚点的模式
Console.WriteLine(Patterns.PhoneInText().Match("联系我 13912345678 或 13800138000").Value);
// 13912345678

// .NET 7+：编译期生成正则实现，启动快、支持 NativeAOT/裁剪
public static partial class Patterns
{
    [GeneratedRegex(@"^1[3-9]\\d{9}$")]
    public static partial Regex Phone();

    [GeneratedRegex(@"1[3-9]\\d{9}")]
    public static partial Regex PhoneInText();
}`

const outGeneratedRegex = `$ dotnet run
True
False
13912345678`

const codeLogParser = `using System.Globalization;
using System.Text.RegularExpressions;

string[] lines =
{
    "2026-12-15T09:30:12+08:00 [ERROR] order-service: timeout after 3000ms",
    "2026-12-15T09:31:05+08:00 [INFO] order-service: order=1024 created",
    "malformed log line",
};

var logPattern = new Regex(
    @"^(?<ts>\\d{4}-\\d{2}-\\d{2}T\\d{2}:\\d{2}:\\d{2}[+-]\\d{2}:\\d{2})\\s+\\[(?<level>[A-Z]+)\\]\\s+(?<service>[\\w-]+):\\s+(?<msg>.+)$",
    RegexOptions.Compiled,
    TimeSpan.FromMilliseconds(500));

int errors = 0;
foreach (string line in lines)
{
    Match m = logPattern.Match(line);
    if (!m.Success)
    {
        Console.WriteLine("跳过非法行: " + line);
        continue;
    }

    bool parsed = DateTimeOffset.TryParse(
        m.Groups["ts"].Value,
        CultureInfo.InvariantCulture,
        DateTimeStyles.None,
        out DateTimeOffset ts);
    string level = m.Groups["level"].Value;
    string service = m.Groups["service"].Value;
    string msg = m.Groups["msg"].Value;
    if (parsed && level == "ERROR") errors++;

    Console.WriteLine($"{ts.UtcDateTime:HH:mm:ss}Z | {level,-5} | {service} | {msg}");
}
Console.WriteLine($"共 {errors} 条 ERROR");

// 输出:
// 01:30:12Z | ERROR | order-service | timeout after 3000ms
// 01:31:05Z | INFO  | order-service | order=1024 created
// 跳过非法行: malformed log line
// 共 1 条 ERROR`

const outLogParser = `$ dotnet run
01:30:12Z | ERROR | order-service | timeout after 3000ms
01:31:05Z | INFO  | order-service | order=1024 created
跳过非法行: malformed log line
共 1 条 ERROR`

const codeDateTypes = `using System.Globalization;

// DateTime：Kind 标记它是本地 / UTC / 未指定，但本身不存偏移量
DateTime wall = new DateTime(2026, 12, 15, 9, 30, 0, DateTimeKind.Unspecified);
Console.WriteLine(wall.ToString("yyyy-MM-dd HH:mm:ss"));            // 2026-12-15 09:30:00
Console.WriteLine(wall.Kind);                                      // Unspecified

// DateTimeOffset：时间点 + 偏移量，适合存库、跨时区传输
DateTimeOffset dto = new DateTimeOffset(2026, 12, 15, 9, 30, 0, TimeSpan.FromHours(8));
Console.WriteLine(dto.ToString("yyyy-MM-dd HH:mm:ss zzz"));        // 2026-12-15 09:30:00 +08:00
Console.WriteLine(dto.ToUniversalTime().ToString("HH:mm"));        // 01:30
Console.WriteLine(dto == new DateTimeOffset(2026, 12, 15, 1, 30, 0, TimeSpan.Zero)); // True

// DateOnly / TimeOnly（.NET 6+）：没有时区概念的纯日期 / 纯时间
DateOnly birthday = new DateOnly(2000, 1, 1);
TimeOnly alarm = new TimeOnly(7, 30);
Console.WriteLine(birthday.ToString("yyyy-MM-dd"));                // 2000-01-01
Console.WriteLine(alarm.ToString("HH:mm"));                        // 07:30
Console.WriteLine(alarm.Add(TimeSpan.FromMinutes(45)).ToString("HH:mm")); // 08:15

// 不可变的值类型：所有运算都返回新实例
DateTime start = new DateTime(2026, 12, 15, 9, 0, 0);
DateTime later = start.AddHours(2);
Console.WriteLine(start == later);                                 // False
Console.WriteLine(later.ToString("HH:mm"));                        // 11:00`

const outDateTypes = `$ dotnet run
2026-12-15 09:30:00
Unspecified
2026-12-15 09:30:00 +08:00
01:30
True
2000-01-01
07:30
08:15
False
11:00`

const codeTimeSpan = `DateTime deadline = new DateTime(2026, 12, 15, 18, 0, 0);
DateTime now = new DateTime(2026, 12, 15, 15, 45, 0);

TimeSpan remain = deadline - now;
Console.WriteLine(remain);                          // 02:15:00
Console.WriteLine(remain.TotalMinutes);             // 135
Console.WriteLine(remain.Hours);                    // 2
Console.WriteLine(remain > TimeSpan.FromHours(2));  // True

TimeSpan timeout = TimeSpan.FromSeconds(90);
Console.WriteLine(timeout.TotalMinutes);            // 1.5
Console.WriteLine(timeout.TotalSeconds);            // 90

// Unix 时间戳互转
Console.WriteLine(DateTimeOffset.UnixEpoch.AddSeconds(1_800_000_000)
    .UtcDateTime.ToString("yyyy-MM-dd HH:mm"));     // 2027-01-15 08:00
Console.WriteLine(new DateTimeOffset(2026, 12, 15, 9, 30, 0, TimeSpan.FromHours(8))
    .ToUnixTimeSeconds());                          // 1797298200`

const outTimeSpan = `$ dotnet run
02:15:00
135
2
True
1.5
90
2027-01-15 08:00
1797298200`

const codeParse = `using System.Globalization;

// TryParseExact：指定格式 + InvariantCulture，最安全
string raw = "2026-12-15 09:30:12";
bool ok = DateTime.TryParseExact(
    raw,
    "yyyy-MM-dd HH:mm:ss",
    CultureInfo.InvariantCulture,
    DateTimeStyles.AssumeUniversal | DateTimeStyles.AdjustToUniversal,
    out DateTime utc);
Console.WriteLine(ok);                                             // True
Console.WriteLine(utc.Kind);                                       // Utc
Console.WriteLine(utc.ToString("o"));                              // 2026-12-15T09:30:12.0000000Z

// ParseExact 失败会抛 FormatException
try
{
    DateTime.ParseExact("2026/12/15", "yyyy-MM-dd", CultureInfo.InvariantCulture);
}
catch (FormatException)
{
    Console.WriteLine("ParseExact 失败：格式不匹配");                // ParseExact 失败：格式不匹配
}

// 带偏移量的 ISO 8601 字符串
DateTimeOffset.TryParse(
    "2026-12-15T09:30:00+08:00",
    CultureInfo.InvariantCulture,
    DateTimeStyles.None,
    out DateTimeOffset when);
Console.WriteLine(when.UtcDateTime.ToString("HH:mm"));             // 01:30

// 格式化：显式格式，输出与机器区域无关
DateTime sample = new DateTime(2026, 12, 5, 9, 5, 7);
Console.WriteLine(sample.ToString("yyyy-MM-dd HH:mm:ss"));         // 2026-12-05 09:05:07
Console.WriteLine(sample.ToString("o"));                           // 2026-12-05T09:05:07.0000000
Console.WriteLine(sample.ToString("ddd MMM dd", CultureInfo.InvariantCulture)); // Sat Dec 05

// TryParse：宽松但受文化影响，适合用户输入兜底
string[] dates = { "2026-12-15", "not-a-date" };
foreach (string s in dates)
{
    bool parsed = DateTime.TryParse(s, CultureInfo.InvariantCulture, DateTimeStyles.None, out DateTime d);
    Console.WriteLine(parsed ? d.ToString("yyyy-MM-dd") : "解析失败");
}
// 2026-12-15
// 解析失败`

const outParse = `$ dotnet run
True
Utc
2026-12-15T09:30:12.0000000Z
ParseExact 失败：格式不匹配
01:30
2026-12-05 09:05:07
2026-12-05T09:05:07.0000000
Sat Dec 05
2026-12-15
解析失败`

const codeTimezone = `using System.Globalization;

// 存 UTC，展示时再转换
DateTime utcMoment = new DateTime(2026, 12, 15, 1, 30, 0, DateTimeKind.Utc);

TimeZoneInfo shanghai = TimeZoneInfo.FindSystemTimeZoneById("Asia/Shanghai");
TimeZoneInfo newYork = TimeZoneInfo.FindSystemTimeZoneById("America/New_York");

DateTime cn = TimeZoneInfo.ConvertTimeFromUtc(utcMoment, shanghai);
DateTime us = TimeZoneInfo.ConvertTimeFromUtc(utcMoment, newYork);

Console.WriteLine(cn.ToString("yyyy-MM-dd HH:mm")); // 2026-12-15 09:30
Console.WriteLine(us.ToString("yyyy-MM-dd HH:mm")); // 2026-12-14 20:30

// 推荐写法：直接使用 DateTimeOffset 的偏移转换
DateTimeOffset stored = new DateTimeOffset(2026, 12, 15, 9, 30, 0, TimeSpan.FromHours(8));
Console.WriteLine(stored.ToOffset(TimeSpan.FromHours(-5)).ToString("yyyy-MM-dd HH:mm zzz"));
// 2026-12-14 20:30 -05:00

// 从其他时区转 UTC
DateTime beijingWall = new DateTime(2026, 12, 15, 9, 30, 0, DateTimeKind.Unspecified);
DateTime beijingUtc = TimeZoneInfo.ConvertTimeToUtc(beijingWall, shanghai);
Console.WriteLine(beijingUtc.ToString("yyyy-MM-dd HH:mm 'UTC'")); // 2026-12-15 01:30 UTC`

const outTimezone = `$ dotnet run
2026-12-15 09:30
2026-12-14 20:30
2026-12-14 20:30 -05:00
2026-12-15 01:30 UTC`

const codeStructTrap = `// ❌ 错误：忽略了返回值，修改丢失
DateTime[] dates = { new DateTime(2026, 12, 15, 9, 0, 0) };
dates[0].AddDays(1);                 // 能编译，但返回值被丢弃，修改丢失
Console.WriteLine(dates[0].ToString("MM-dd")); // 12-15

// ✅ 正确：把新实例赋回去
dates[0] = dates[0].AddDays(1);
Console.WriteLine(dates[0].ToString("MM-dd")); // 12-16

// 值类型拷贝：方法参数里的修改不影响调用方
static void TryShift(DateTime value)
{
    value = value.AddHours(1);       // 只改了副本
}
DateTime meeting = new DateTime(2026, 12, 15, 9, 0, 0);
TryShift(meeting);
Console.WriteLine(meeting.ToString("HH:mm"));  // 09:00

// DateTime 不可变：AddHours 返回新对象
DateTime original = new DateTime(2026, 12, 15, 9, 0, 0);
DateTime shifted = original.AddHours(1);
Console.WriteLine(original == shifted);        // False
Console.WriteLine(shifted.ToString("HH:mm"));  // 10:00`

const outStructTrap = `$ dotnet run
12-15
12-16
09:00
False
10:00`
</script>

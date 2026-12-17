<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🗂️ XML 与配置读取</h1>
          <p class="text-sm text-slate-500 mt-1">LINQ to XML、XmlReader/XmlWriter 流式读写、XXE 防护、XPath 与 .NET 配置体系</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第8节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概述 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么还要学 XML 与配置读取
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「JSON 时代还要学 XML？」——要。你会在这些地方遇到它：老项目里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">web.config / app.config</code>、
          日志框架（log4net、NLog、Serilog 的 XML 配置）、.NET 项目文件 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.csproj</code>、
          SVG、RSS、Office 文档（docx/xlsx 本质是 zip 里的 XML）、SOAP/第三方接口。
          <strong>配置读取</strong>则是每个后端服务的必需品：数据库连接串、超时时间、第三方密钥、功能开关，都要从代码外注入，而不是写死在源码里。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这一节分两条线：<strong>XML 处理</strong>（DOM 查询、流式读写、安全、XPath）和<strong>.NET 配置体系</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IConfiguration</code> 的分层来源、强类型绑定与 Options 模式）。最后用两个实战把「配置文件 → C# 对象」打通。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">任务</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首选 API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">小/中型 XML 查询、修改、生成</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XDocument / XElement</code>（LINQ to XML）</td><td class="px-4 py-2 border border-slate-200">代码最简洁，和 LINQ 无缝组合</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">大文件（几百 MB+）读写</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XmlReader / XmlWriter</code></td><td class="px-4 py-2 border border-slate-200">流式、低内存，不构建整棵 DOM 树</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">按路径/表达式查节点</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XPathSelectElements / XPathEvaluate</code></td><td class="px-4 py-2 border border-slate-200">适合已有 XPath 知识或复杂条件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">应用配置</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">ConfigurationBuilder + Get&lt;T&gt;()</code></td><td class="px-4 py-2 border border-slate-200">多来源合并、环境变量覆盖、类型绑定</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          浏览器的 <code>DOMParser</code> + <code>querySelector</code> 对应 C# 的 <code>XDocument</code> + LINQ to XML / XPath；
          <code>XMLSerializer</code> 对应 <code>XElement</code> 的构造与 <code>Save</code>。
          配置方面，Node 里你熟悉的是 <code>.env</code> + <code>process.env</code> + 一个 <code>config.ts</code> 导出类型化对象，
          或者 Vite 的 <code>vite.config.ts</code>；.NET 的 <code>IConfiguration</code> 相当于把 <code>dotenv</code> + 多环境文件 + CLI 参数 + 类型校验做成了一套内置的层级配置系统。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 用 <code>encoding/xml</code>，<code>xml.Unmarshal</code> 通过结构体标签（<code>xml:"name,attr"</code>）映射，<code>xml.NewDecoder</code> 做流式解码；
          对应 C# 的 LINQ to XML + <code>XmlReader</code>（C# 也有 <code>XmlSerializer</code> 做对象映射）。
          XPath 在 Go 标准库里没有，要用第三方库；配置方面 Go 也没有官方统一标准，通常用 <code>flag</code> / <code>os.Getenv</code> 或 viper，
          而 .NET 把「appsettings.json → 环境变量 → 命令行」的优先级合并加上强类型绑定做成了标准库级别的 <code>Microsoft.Extensions.Configuration</code>。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          XML 像一张带目录树的表格：每个格子有名字（标签）和批注（属性），可以层层嵌套，还能在开头附一份「外部引用说明」（DTD）——
          而这份说明如果允许被乱填，就可能被人骗着把办公室抽屉里的文件念出来（XXE）。
          配置体系则像连锁餐厅的菜单规则：总部标准菜单（appsettings.json）→ 分店菜单（Development/Production）→ 当天黑板通知（环境变量）→ 顾客点单备注（命令行）——
          <strong>越靠后优先级越高</strong>，最终按顺序覆盖出你要的那一份。
          </p>
        </aside>
      </section>

      <!-- 2. LINQ to XML -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          LINQ to XML：XDocument、XElement、XAttribute
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          LINQ to XML（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Xml.Linq</code>）是 .NET 里最舒服的 XML DOM API，核心只有三个类：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对应 XML</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常用成员</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XDocument</code></td><td class="px-4 py-2 border border-slate-200">整个文档（可选声明 + 根元素）</td><td class="px-4 py-2 border border-slate-200"><code>Parse / Load / Save</code>、<code>Root</code>、<code>Declaration</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XElement</code></td><td class="px-4 py-2 border border-slate-200">一个元素节点 <code>&lt;game&gt;...&lt;/game&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code>Name</code>、<code>Value</code>、<code>Elements()</code>、<code>Element()</code>、<code>Attribute()</code>、<code>SetElementValue()</code>、<code>Add()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XAttribute</code></td><td class="px-4 py-2 border border-slate-200">一个属性 <code>id="1"</code></td><td class="px-4 py-2 border border-slate-200"><code>Name</code>、<code>Value</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XNamespace</code></td><td class="px-4 py-2 border border-slate-200">命名空间 <code>xmlns="..."</code></td><td class="px-4 py-2 border border-slate-200"><code>XNamespace ns = "..."; ns + "tag"</code></td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          几个属性访问的要点：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Element("name")</code> 只找<strong>直接子元素</strong>，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Descendants("name")</code> 找任意深度后代；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(string?)g.Attribute("genre")</code> 是显式转换：属性不存在时返回 <code>null</code> 而不是抛异常，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(int)g.Attribute("id")!</code> 会自动做类型解析（失败抛 <code>FormatException</code>）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeLinqXml" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outLinqXml" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>查询</strong>就是 LINQ：<code>Elements</code> / <code>Descendants</code> / <code>Where</code> / <code>Select</code> / <code>Sum</code> / <code>ToDictionary</code> 都能直接用，返回匿名对象或自定义 record 都行。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>修改</strong>是原地操作（XElement 是可变引用类型，这一点和 <code>DateTime</code> 值类型相反）：<code>SetElementValue</code>、<code>SetAttributeValue</code>、<code>Add</code>、<code>Remove</code> 直接改当前对象。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>构造</strong>用嵌套构造函数或 C# 集合初始化器：<code>new XElement("tags", new XElement("tag", "a"), ...)</code>，自动完成 XML 转义，比字符串拼接安全得多。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>命名空间</strong>：带 <code>xmlns</code> 的文档默认元素都带命名空间，直接用 <code>Elements("item")</code> 会查不到，要写 <code>doc.Root!.Elements(ns + "item")</code>。这是 XML 常见「为什么返回空」的原因。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>处理不可信 XML 不要直接 <code>XDocument.Parse(str)</code> / <code>XDocument.Load(path)</code> 了事。
          更稳妥的方式是先构造带安全选项的 <code>XmlReaderSettings</code>，再 <code>XmlReader.Create(...)</code> 交给 <code>XDocument.Load(reader)</code>——
          这样可以显式禁止 DTD，具体见第 4 节 XXE。</p>
        </aside>
      </section>

      <!-- 3. XmlReader / XmlWriter -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          XmlReader / XmlWriter：流式读写大文件
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">XDocument</code> 会把整份 XML 建成内存里的 DOM 树：
          10MB 的文件可能占上百 MB 内存，100 万条记录直接 OOM。当文件很大或边生成边下载时，应该用基于游标的<strong>流式 API</strong>：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">XDocument（DOM）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">XmlReader / XmlWriter（流式）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">内存占用</td><td class="px-4 py-2 border border-slate-200">整棵树，高</td><td class="px-4 py-2 border border-slate-200">常数级，只保留当前节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">编程难度</td><td class="px-4 py-2 border border-slate-200">低，LINQ 查询</td><td class="px-4 py-2 border border-slate-200">中，手写状态机/循环</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">随机访问/修改</td><td class="px-4 py-2 border border-slate-200">方便</td><td class="px-4 py-2 border border-slate-200">只能顺序前向，不能回头改</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">适用场景</td><td class="px-4 py-2 border border-slate-200">配置文件、小报文、需要修改</td><td class="px-4 py-2 border border-slate-200">日志、导出、ETL、Sitemap、大报文</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">执行流程：XmlReader 是怎么「边读边走」的</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>XmlReader.Create(path, settings)</code> 打开流并创建游标（此时还没解析完）。</li>
          <li><code>reader.Read()</code> 每次推进到下一个节点，节点类型可能是 StartElement、EndElement、Text、Comment、XmlDeclaration……</li>
          <li><code>ReadToFollowing("item")</code> 循环推进，直到找到下一个名为 <code>item</code> 的元素。</li>
          <li>命中的游标停在开始标签上，用 <code>GetAttribute("id")</code> 读属性；再 <code>ReadToFollowing("name")</code> 移进子元素。</li>
          <li><code>ReadElementContentAsString()</code> 一次性读完该元素的文本内容并越过结束标签，随后继续外层循环——内存里始终只有当前节点。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeXmlStream" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outXmlStream" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>XDocument</code> 像浏览器里把整个 XML 解析成 <code>Document</code> 树再用 <code>querySelectorAll</code>；
          <code>XmlReader</code> 像 Node.js 里用 <code>readline</code> 或流式解析器逐行处理大 JSONL——不把整个文件塞进内存。
          区别是 <code>XmlReader</code> 是拉模式（Pull）：由你的代码主动调用 <code>Read()</code> 要下一个节点，而不是注册回调被动等事件。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          ① 大文件一律用 <code>XmlReader</code>/<code>XmlWriter</code>，别先 <code>XDocument.Load</code> 再处理；
          ② <code>XmlWriterSettings</code> 显式设置编码为 <code>new UTF8Encoding(false)</code>（不写 BOM），避免某些下游解析器把 BOM 当字符；
          ③ 读写不可信 XML 时设置 <code>DtdProcessing.Prohibit</code> 与 <code>XmlResolver = null</code>；
          ④ 用 <code>using</code> 包住 <code>XmlReader</code>/<code>XmlWriter</code>，确保关闭文件句柄与释放缓冲。</p>
        </aside>
      </section>

      <!-- 4. XML 安全 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          XML 安全：转义、DTD 与 XXE 防护
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先分清两类问题，再分别防：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>转义 / 注入</strong>：文本里的 <code>&lt;</code>、<code>&amp;</code> 会破坏 XML 结构。正确处理是「用 API 构造，不拼字符串」——
              <code>XElement</code>、<code>XmlWriter.WriteElementString</code> 会自动转义为 <code>&amp;lt;</code>、<code>&amp;amp;</code>、<code>&amp;gt;</code>、<code>&amp;quot;</code>、<code>&amp;apos;</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>XXE（XML External Entity）</strong>：XML 的 DTD 可以声明「外部实体」，引用本地文件或内网 URL；
              解析器若允许 DTD 且启用了 <code>XmlResolver</code>，攻击者就能把你的 <code>/etc/passwd</code>、配置文件、Windows 系统文件内容读出来并回显，甚至发起 SSRF 探测内网。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>实体膨胀炸弹（Billion Laughs）</strong>：用层层嵌套的实体引用把几 KB 的 XML 展开成几 GB，导致内存耗尽；
              即使必须支持 DTD，也要限制 <code>MaxCharactersFromEntities</code>。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">配置项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">危险值</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">安全值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">DtdProcessing</code></td><td class="px-4 py-2 border border-slate-200"><code>Parse</code> / <code>Resolve</code></td><td class="px-4 py-2 border border-slate-200"><code>Prohibit</code>（默认推荐，遇到 DTD 直接抛异常）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">XmlResolver</code></td><td class="px-4 py-2 border border-slate-200"><code>new XmlUrlResolver()</code></td><td class="px-4 py-2 border border-slate-200"><code>null</code>（禁止解析外部资源）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">MaxCharactersFromEntities</code></td><td class="px-4 py-2 border border-slate-200">不限制</td><td class="px-4 py-2 border border-slate-200">如 <code>10_000</code>（确实需要 DTD 时）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">MaxCharactersInDocument</code></td><td class="px-4 py-2 border border-slate-200">不限制</td><td class="px-4 py-2 border border-slate-200">按业务上限设置，防超大 payload</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeXxe" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outXxe" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          接受上传、Webhook、第三方接口返回的 XML 时，<strong>永远假设输入是恶意的</strong>：
          ① 不要用 <code>XmlDocument.LoadXml</code> / <code>XDocument.Parse</code> 裸解析不可信来源，统一封装一个安全的 <code>XmlReaderSettings</code> 工厂方法；
          ② 旧版 .NET Framework 的 <code>XmlDocument</code> 默认 <code>XmlResolver</code> 非空，存在历史 XXE 漏洞，升级/迁移时要显式置 <code>null</code>；
          ③ 只用 <code>safeSettings</code> 还不够——记得同时检查 <code>MaxCharactersInDocument</code>，防止大文件 DoS；
          ④ 如果业务确实要处理 DTD（极少见），才考虑 <code>DtdProcessing.Parse</code> + 自定义白名单 <code>XmlResolver</code> + 实体字符数上限。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code>encoding/xml</code> 默认<strong>不处理</strong> DTD 和外部实体（<code>Decoder.Entity</code> 只支持内置实体和手动映射），
          所以 Go 服务天然不太容易踩 XXE；但它也默认不做实体扩展，行为是「遇到未定义实体报错」。
          C# 的 <code>XmlReader</code> 给了你完整能力与开关，因此安全责任落在开发者身上——
          在 Go 里「默认安全」，在 C# 里要「显式收紧」，这就是从 Go 转 C# 时最容易忽略的差异之一。
          </p>
        </aside>
      </section>

      <!-- 5. XPath -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          XPath 简介：用路径表达式定位节点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          XPath 是 XML 的「选择器语言」，语法和 CSS 选择器、文件路径都有点像，但能力更强：支持属性条件、层级、位置、聚合函数。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Xml.Linq</code> 提供了三个扩展方法（命名空间 <code>System.Xml.XPath</code>）：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">XPathSelectElement</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">XPathSelectElements</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">XPathEvaluate</code>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">XPath 表达式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CSS 选择器类比</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>book</code></td><td class="px-4 py-2 border border-slate-200">当前节点下的直接子元素 <code>book</code></td><td class="px-4 py-2 border border-slate-200">只有子级关系（CSS 没有完全等价）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>//book</code></td><td class="px-4 py-2 border border-slate-200">任意层级的 <code>book</code> 后代</td><td class="px-4 py-2 border border-slate-200"><code>book</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>book/@price</code></td><td class="px-4 py-2 border border-slate-200">取 <code>book</code> 的 <code>price</code> 属性节点</td><td class="px-4 py-2 border border-slate-200">伪元素 / attribute</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>//book[@price &lt; 25]</code></td><td class="px-4 py-2 border border-slate-200">谓词过滤，数值比较</td><td class="px-4 py-2 border border-slate-200"><code>[data-price]</code> 但不支持数值比较</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>//book[1]</code></td><td class="px-4 py-2 border border-slate-200">第一个 <code>book</code>（XPath 下标从 1 开始）</td><td class="px-4 py-2 border border-slate-200"><code>:first-of-type</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>sum(//book/@price)</code></td><td class="px-4 py-2 border border-slate-200">对属性求和（XPathEvaluate）</td><td class="px-4 py-2 border border-slate-200">CSS 做不到，要 JS 计算</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeXPath" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outXPath" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>什么时候用 XPath，什么时候用 LINQ？</strong>如果团队已有 XPath 积累、或者要从配置文件/外部规则动态拼路径，XPath 更直接；
          如果查询条件需要和 C# 对象、类型系统、复用方法结合，LINQ to XML 更自然、编译期可检查。
          两者可以混用：同一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">XDocument</code> 上随时调用 XPath 扩展方法。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>doc.XPathSelectElements("//book[@category='game']")</code> 很像 <code>document.querySelectorAll("book[category='game']")</code>；
          <code>XPathEvaluate("sum(//book/@price)")</code> 在浏览器里得自己 <code>[...document.querySelectorAll('book')].reduce(...)</code>。
          注意 XPath 的 <code>//</code> 相当于 CSS 的后代选择器（不需要写父级），<code>//book[1]</code> 是 1-based，和 JS 数组的 0-based 容易混。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>.NET 内置只支持 <strong>XPath 1.0</strong>（没有 <code>matches()</code> 正则函数、没有 <code>lower-case()</code>）；
          带默认命名空间的 XML 用 XPath 需要在 <code>XmlNamespaceManager</code> 里注册前缀，直接写 <code>//item</code> 会查不到。
          此外，不要把用户输入直接拼进 XPath 表达式（类似 SQL 注入），必须用参数化或白名单校验。</p>
        </aside>
      </section>

      <!-- 6. 配置体系 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          .NET 配置体系：IConfiguration 与多来源覆盖
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.Configuration</code> 的核心思想是：
          <strong>配置不是「一个文件」，而是一组按层级合并的键值对</strong>。每个来源（Provider）提供一个扁平的 <code>key: value</code> 集合，
          后面的来源覆盖前面的同名键；键用冒号 <code>:</code> 表示层级，例如 <code>App:Endpoints:Payment</code>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Provider</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注册方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">JSON 文件</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">AddJsonFile("appsettings.json")</code></td><td class="px-4 py-2 border border-slate-200">默认配置（可加逐环境覆盖文件）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">环境变量</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">AddEnvironmentVariables(prefix: "APP_")</code></td><td class="px-4 py-2 border border-slate-200">容器/CI 注入；<code>__</code> 映射层级冒号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">命令行参数</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">AddCommandLine(args)</code></td><td class="px-4 py-2 border border-slate-200">本地调试临时覆盖 <code>--App:MaxRetries=5</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">User Secrets</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">AddUserSecrets&lt;Program&gt;()</code></td><td class="px-4 py-2 border border-slate-200">开发机保存密钥，不进 git</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">内存集合</td><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">AddInMemoryCollection(...)</code></td><td class="px-4 py-2 border border-slate-200">单元测试替身</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          ASP.NET Core 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WebApplication.CreateBuilder(args)</code> 已经内置了默认加载顺序：
          <code>appsettings.json</code> → <code>appsettings.{Environment}.json</code> → User Secrets（Development）→ 环境变量 → 命令行参数。
          控制台程序没有这一层，需要自己用 <code>ConfigurationBuilder</code> 显式拼装（下一节实战）。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>读取配置的三个常用入口：
          ① <code>config["App:Name"]</code> 直接拿字符串（不存在返回 <code>null</code>）；
          ② <code>config.GetValue&lt;int&gt;("App:MaxRetries")</code> 自动转换类型并支持默认值；
          ③ <code>config.GetSection("App").Get&lt;AppOptions&gt;()</code> 或 <code>Bind(instance)</code> 绑定成强类型对象。
          字符串键是「魔法字符串」，能集中成常量就集中，能绑定强类型就别到处下标取值。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          想象公司规章的生效顺序：总公司通用制度 → 分公司补充规定 → 部门群通知 → 领导口头交代。
          同一件事说法不同时，以最后、最具体的那条为准。配置体系就是这样逐层覆盖：
          代码里写的默认值最低，JSON 文件其次，环境变量用于区分部署环境，命令行参数用于临时救火（优先级最高）。
          所以排查「为什么值不对」时，从最高优先级往下找就对了。
          </p>
        </aside>
      </section>

      <!-- 7. Options 模式 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          配置绑定与 Options 模式（伏笔）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          直接到处用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IConfiguration["..."]</code> 的问题是：键名散落各处、没有类型、拼错要等运行时报错。
          惯用做法是定义一个 <strong>POCO 选项类</strong>，把一段配置绑定成对象，再配合依赖注入（下一阶段会讲）使用 <strong>Options 模式</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生命周期</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">IOptions&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200">单例，启动后不变</td><td class="px-4 py-2 border border-slate-200">普通配置（连接串、限流阈值）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">IOptionsSnapshot&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200">每请求重新计算</td><td class="px-4 py-2 border border-slate-200">按请求读取可热更新配置（不能注入单例）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="text-cyan-700">IOptionsMonitor&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200">单例，监听变更</td><td class="px-4 py-2 border border-slate-200">后台服务、需要订阅 <code>OnChange</code> 的场景</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          绑定规则很直观：<strong>JSON 的属性名 ↔ C# 属性名（不区分大小写）</strong>，<code>Endpoints</code> 对象映射为 <code>Dictionary&lt;string, string&gt;</code> 或嵌套类，
          数字/布尔/枚举会自动转换。Java 风格下我们常写「配置注入」，C# 的 Options 模式本质上是同一件事，并且附带校验（<code>Validate</code>）与热更新通知。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeOptionsPattern" title="ASP.NET Core Program.cs（节选）" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里常见的做法是 <code>viper.Unmarshal(&amp;cfg)</code> 或 <code>envconfig.Process("app", &amp;cfg)</code>，把配置绑到结构体；
          C# 的 <code>config.GetSection("App").Get&lt;AppOptions&gt;()</code> 是同一思路，ASP.NET Core 的 Options 模式则进一步把「绑定 + 校验 + 生命周期 + 注入」标准化了。
          Go 若用 <code>viper.WatchConfig()</code> 实现热更新，对应 C# 的 <code>IOptionsMonitor&lt;T&gt;</code> + <code>reloadOnChange: true</code>。
          记住：Go 的结构体绑定出错常常靠 <code>mapstructure</code> 标签，C# 只要属性名对上即可（大小写不敏感），但拼错名字默认不会报错，只会保持默认值——所以要加校验。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          ① 所有配置项先在选项类里给出<strong>安全默认值</strong>，再用 <code>Validate</code> 校验必填项与取值范围；
          ② 用 <code>ValidateOnStart()</code> 让配置错误在启动时暴露，而不是第一次请求时才炸；
          ③ 密钥不要写进 <code>appsettings.json</code> 提交仓库——开发用 User Secrets，生产用环境变量/密钥管理服务；
          ④ 环境变量统一加前缀（如 <code>APP_</code>），避免把整台机器的 <code>PATH</code> 等无关变量也读进来。</p>
        </aside>
      </section>

      <!-- 8. JSON vs XML -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          JSON 配置 vs XML 配置
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          新项目配置一律优先「JSON（appsettings.json）+ 环境变量」，XML 配置主要出现在老项目与日志框架里。了解各自特点，读老代码才不慌。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">JSON 配置（appsettings.json）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">XML 配置（web.config / log4net 等）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">可读性</td><td class="px-4 py-2 border border-slate-200">简洁，键值 / 嵌套对象</td><td class="px-4 py-2 border border-slate-200">标签多、更啰嗦，但结构一目了然</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">注释</td><td class="px-4 py-2 border border-slate-200">标准 JSON 不支持；.NET 配置解析器放宽了注释与尾逗号，但推荐别依赖</td><td class="px-4 py-2 border border-slate-200">原生支持 <code>&lt;!-- 注释 --&gt;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">数据类型</td><td class="px-4 py-2 border border-slate-200">原生 string / number / bool / null / array</td><td class="px-4 py-2 border border-slate-200">一切都是文本，需要自己解析（或 XSD 约束）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">强类型与校验</td><td class="px-4 py-2 border border-slate-200">绑定到 Options 类 + Validate</td><td class="px-4 py-2 border border-slate-200">XSD / DTD schema，或手工检查</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">多环境覆盖</td><td class="px-4 py-2 border border-slate-200">官方内置多文件 + 环境变量 + 命令行</td><td class="px-4 py-2 border border-slate-200">configSource / transform（发布时替换）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">安全性</td><td class="px-4 py-2 border border-slate-200">无实体/XXE 问题</td><td class="px-4 py-2 border border-slate-200">需防 XXE（禁用 DTD / XmlResolver）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">典型生态</td><td class="px-4 py-2 border border-slate-200">.NET / Node / 现代 Web API</td><td class="px-4 py-2 border border-slate-200">.NET Framework、log4net / NLog、Java Maven、Android</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>appsettings.json</code> + 环境变量 ≈ 前端的 <code>vite.config.ts</code> / <code>config/*.json</code> + <code>import.meta.env.VITE_*</code>；
          <code>appsettings.Development.json</code> ≈ <code>.env.development</code>；<code>IConfiguration</code> 的冒号路径 <code>App:Endpoints:Payment</code>
          ≈ 用 lodash <code>get(config, "App.Endpoints.Payment")</code>，只不过 .NET 把「多文件合并 + 环境覆盖 + 类型转换」都内置了。
          XML 配置则类似老项目里的 <code>config.xml</code> + 自定义 parser，现在新前端项目基本不会这么干了。
          </p>
        </aside>
      </section>

      <!-- 9. 实战 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：读取配置并映射为强类型对象
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          经典老项目实战：从 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">web.config</code> 风格的 XML 里读取
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;appSettings&gt;</code> 与
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;connectionStrings&gt;</code> 并映射成 C# 对象/字典。
          这类文件在 .NET Framework 项目和 log4net / NLog 配置里非常常见。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeXmlConfigLegacy" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outXmlConfigLegacy" title="📟 Terminal" />
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">现代项目实战：appsettings.json → AppOptions</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          新建一个控制台项目，安装配置相关 NuGet 包（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.Configuration.*</code>）。
          注意 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">appsettings.json</code> 需要设置「复制到输出目录」，否则 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SetBasePath(AppContext.BaseDirectory)</code> 找不到文件。
        </p>
        <div class="mb-4">
          <Code language="bash" :code="shellConfigSetup" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="json" :code="jsonAppSettings" title="appsettings.json" />
        </div>
        <div class="mb-4">
          <Code language="json" :code="jsonAppSettingsDev" title="appsettings.Development.json" />
        </div>
        <div class="mb-4">
          <Code language="xml" :code="xmlCsproj" title="ConfigDemo.csproj" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="codeConfigBind" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outConfigBind" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          第二个命令演示了覆盖顺序：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DOTNET_ENVIRONMENT=Development</code> 让
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">appsettings.Development.json</code> 生效（Name 变成 <code>OrderService.Dev</code>），
          环境变量 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">APP_App__MaxRetries=5</code> 把重试次数改成 5，
          命令行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--App:Name=FromCli</code> 把 Name 最终改成 <code>FromCli</code>
          ——<strong>越靠后添加的 Provider 优先级越高</strong>。
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>先用 <code>ConfigurationBuilder</code> 的 fluent API 按「默认 → 环境 → 环境变量 → 命令行」顺序调用 Add 方法。</li>
          <li><code>Build()</code> 返回 <code>IConfigurationRoot</code>，所有来源合并成一个按冒号寻址的层级树。</li>
          <li>用 <code>GetSection("App")</code> 圈定一段配置，<code>.Get&lt;AppOptions&gt;()</code> 通过反射把键值绑定到对象属性（数字自动解析）。</li>
          <li>业务代码只依赖 <code>AppOptions</code>，不关心值来自哪个文件或环境变量——这就是「配置与代码解耦」。</li>
        </ol>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>环境变量名里的双下划线 <code>__</code> 会被映射成层级冒号 <code>:</code>，
          因为多数 shell 不允许变量名带冒号；<code>APP_</code> 前缀会被 <code>AddEnvironmentVariables(prefix: "APP_")</code> 自动剥离。
          所以在 Linux / Docker 里设置 <code>APP_App__Endpoints__Payment=https://...</code> 就能覆盖对应配置项，这是容器部署最常用的注入方式。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>AddJsonFile("appsettings.json")</code> + <code>AddJsonFile($"appsettings.{env}.json")</code>
          很像 Vite 的 <code>.env</code> + <code>.env.production</code> 叠加；<code>AddEnvironmentVariables</code> 像 CI 平台注入的 <code>VITE_API_URL</code>；<code>AddCommandLine(args)</code> 像 <code>npm run dev -- --port 3001</code> 的临时参数。
          而 <code>Get&lt;AppOptions&gt;()</code> 相当于在 <code>config.ts</code> 里导出<strong>带类型接口</strong>的配置对象，IDE 能补全字段，拼错属性名编译期就能发现。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          ① <code>Get&lt;T&gt;()</code> 绑定是「存在才赋值」：JSON 里拼错键名（如 <code>MaxRetry</code> 少了 s）不会报错，属性会悄悄保持默认值——务必配合 <code>Validate</code> 或启动时打印关键配置；
          ② 布尔与数字来自环境变量时是字符串，<code>Get&lt;T&gt;()</code> 能转 <code>"true"</code>/<code>"5"</code>，但格式不对会抛 <code>InvalidOperationException</code>，要在启动阶段捕获并给出清晰报错；
          ③ 控制台项目忘记 <code>CopyToOutputDirectory</code> 时，<code>AddJsonFile(optional: false)</code> 会直接抛 <code>FileNotFoundException</code>；
          ④ 生产环境不要开启 <code>optional: false</code> 去读只有开发机才有的 <code>appsettings.Development.json</code>。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与最佳实践
        </h2>

        <h3 class="text-base font-semibold text-slate-700 mb-2">错误 1：用字符串拼接生成 XML / 用正则解析 XML</h3>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          拼接 <code>"&lt;name&gt;" + userInput + "&lt;/name&gt;"</code> 时，只要用户输入含 <code>&lt;</code> 或 <code>&amp;</code> 就会生成非法 XML（更糟的是被利用做注入）。
          正确做法：<code>new XElement("name", userInput)</code> 或 <code>XmlWriter.WriteElementString</code>，自动转义。
          同理，不要用正则解析 XML/HTML 提取节点——嵌套、属性顺序、CDATA、命名空间都会让你漏判，用 XDocument/XPath 才对。</p>
        </aside>

        <h3 class="text-base font-semibold text-slate-700 mb-2">错误 2：解析不可信 XML 时没关 DTD</h3>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          XXE 不是理论漏洞，是长期排名靠前的 Web 安全风险：
          ① 统一写一个 <code>CreateSafeXmlReaderSettings()</code> 工厂，里面固定 <code>DtdProcessing.Prohibit</code>、<code>XmlResolver = null</code>；
          ② 所有外部入口（上传、Webhook、HTTP 响应、数据库里取出的 XML）都走这个工厂；
          ③ 同时设置 <code>MaxCharactersInDocument</code> 防超大文件；
          ④ 不要在日志里原样打印解析失败的原始外部内容（错误信息可能带文件片段）。</p>
        </aside>

        <h3 class="text-base font-semibold text-slate-700 mb-2">错误 3：XML 命名空间导致查询结果为空</h3>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>很多真实 XML（SVG、RSS、Android 资源、Office 文档）带默认命名空间，
          例如 <code>&lt;feed xmlns="http://www.w3.org/2005/Atom"&gt;</code>。此时 <code>doc.Root!.Elements("entry")</code> 返回空集合，
          必须写 <code>XNamespace ns = "http://www.w3.org/2005/Atom"; doc.Root!.Elements(ns + "entry")</code>。
          排查技巧：先打印 <code>doc.Root!.Name</code>，如果输出 <code>{http://...}feed</code> 就说明带命名空间。</p>
        </aside>

        <h3 class="text-base font-semibold text-slate-700 mb-2">错误 4：配置键名拼错、密钥进仓库</h3>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          ① 绑定时键名拼错不会报错，只会使用属性默认值——用 <code>Validate</code> + <code>ValidateOnStart</code> 兜底；
          ② <code>appsettings.json</code> 里的数据库密码、API Key 一旦提交进 git 就很难彻底清除，应使用 User Secrets（开发）与环境变量/密钥管理（生产）；
          ③ 多环境文件别搞混：<code>DOTNET_ENVIRONMENT</code> 或 <code>ASPNETCORE_ENVIRONMENT</code> 决定加载哪个覆盖文件，本地是 <code>Development</code>，生产常是 <code>Production</code>；
          ④ <code>reloadOnChange: true</code> 只对支持监听的 Provider 生效，而且在控制台程序里你需要 <code>IConfigurationRoot.GetReloadToken()</code> 或依赖注入的 Options 体系才能感知变化，普通局部变量不会自动更新。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践清单：</strong>
          ① 小文档用 LINQ to XML，大文件用 XmlReader/XmlWriter；
          ② XML 一切创建走 <code>XElement</code>/<code>XmlWriter</code>，解析不可信输入走安全 <code>XmlReaderSettings</code>；
          ③ 查询优先 LINQ to XML，有现成 XPath 或动态路径时用 XPath；注意命名空间与 1-based 下标；
          ④ 配置用「appsettings.json + 环境覆盖 + 环境变量 + 命令行」分层，强类型 Options 类 + 默认值 + 校验；
          ⑤ 配置错误在启动时报出来（fail fast），不要带病运行到第一次请求。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查配置问题的小技巧：临时加一行把合并后的所有配置来源打印出来
          （<code>((IConfigurationRoot)config).Providers</code> 可枚举 Provider），或者直接 <code>Console.WriteLine(config.GetDebugView())</code>
          （须引用 <code>Microsoft.Extensions.Configuration</code>，<code>GetDebugView</code> 扩展方法在 .NET 6+ 可用），能一眼看清每个键最终值来自哪一层。</p>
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
              <tr><td class="px-4 py-2 border border-slate-200">LINQ to XML</td><td class="px-4 py-2 border border-slate-200"><code>XDocument / XElement / XAttribute</code></td><td class="px-4 py-2 border border-slate-200">查询用 LINQ，构造自动转义，修改是原地操作</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">流式读写</td><td class="px-4 py-2 border border-slate-200"><code>XmlReader / XmlWriter</code></td><td class="px-4 py-2 border border-slate-200">大文件不建 DOM 树，游标只前进</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">XML 安全</td><td class="px-4 py-2 border border-slate-200"><code>DtdProcessing.Prohibit</code>、<code>XmlResolver = null</code></td><td class="px-4 py-2 border border-slate-200">不可信 XML 一律关 DTD 与外部解析</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">XPath</td><td class="px-4 py-2 border border-slate-200"><code>XPathSelectElements / XPathEvaluate</code></td><td class="px-4 py-2 border border-slate-200">1-based 下标、留意命名空间、仅 XPath 1.0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">配置体系</td><td class="px-4 py-2 border border-slate-200"><code>ConfigurationBuilder / IConfiguration</code></td><td class="px-4 py-2 border border-slate-200">多来源分层合并，冒号表示层级，后者覆盖前者</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">强类型绑定</td><td class="px-4 py-2 border border-slate-200"><code>GetSection().Get&lt;T&gt;()</code>、Options 模式</td><td class="px-4 py-2 border border-slate-200">POCO + 默认值 + 校验，业务只依赖选项对象</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>XML 处理的三板斧：<strong>小文件 XDocument、大文件 XmlReader/XmlWriter、安全靠关 DTD</strong>；生成 XML 永远用 API 不拼字符串。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>配置的核心心智模型是「分层覆盖」：默认值 → JSON → 环境 JSON → 环境变量 → 命令行，越靠后优先级越高；<code>__</code> 映射为冒号。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>下一节进入阶段 6 的异步并发世界：<code>async/await</code> 与 <code>Task</code>——这是 C# 后端最核心的编程模型。</span>
          </li>
        </ul>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-5-7-regex-datetime'" text="← 上一节：正则表达式与日期时间" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-6-1-task-async-await'" text="下一节：async/await 与 Task →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: 'sec-1', name: '概述：XML 与配置' },
  { id: 'sec-2', name: 'LINQ to XML' },
  { id: 'sec-3', name: 'XmlReader / XmlWriter' },
  { id: 'sec-4', name: 'XML 安全与 XXE' },
  { id: 'sec-5', name: 'XPath 简介' },
  { id: 'sec-6', name: '.NET 配置体系' },
  { id: 'sec-7', name: '绑定与 Options 模式' },
  { id: 'sec-8', name: 'JSON vs XML 配置' },
  { id: 'sec-9', name: '实战：配置映射对象' },
  { id: 'sec-10', name: '常见错误与最佳实践' },
  { id: 'sec-11', name: '小结' },
]

const codeLinqXml = `using System.Xml.Linq;

XDocument doc = XDocument.Parse("""
<?xml version="1.0" encoding="utf-8"?>
<games>
  <game id="1" genre="action">
    <name>Blitz</name>
    <price>29.9</price>
    <tags>
      <tag>roguelike</tag>
      <tag>pixel</tag>
    </tags>
  </game>
  <game id="2" genre="puzzle">
    <name>Mind Maze</name>
    <price>9.9</price>
    <tags>
      <tag>2d</tag>
    </tags>
  </game>
</games>
""");

// 查询：Elements / Where / Select，属性用 Attribute，子元素用 Element
var actionGames = doc.Root!
    .Elements("game")
    .Where(g => (string?)g.Attribute("genre") == "action")
    .Select(g => new
    {
        Id = (int)g.Attribute("id")!,
        Name = (string)g.Element("name")!,
        Price = (decimal)g.Element("price")!,
        Tags = g.Element("tags")!.Elements("tag").Select(t => t.Value).ToArray(),
    });

foreach (var g in actionGames)
{
    Console.WriteLine($"#{g.Id} {g.Name} ￥{g.Price:F2} [{string.Join(",", g.Tags)}]");
}
// #1 Blitz ￥29.90 [roguelike,pixel]

// 修改：XElement 是可变引用类型，方法原地生效
XElement puzzle = doc.Root!.Elements("game").First(g => (string?)g.Attribute("genre") == "puzzle");
puzzle.SetElementValue("price", "12.9");
puzzle.Add(new XElement("discount", "20%"));
Console.WriteLine((string?)puzzle.Element("price"));   // 12.9
Console.WriteLine(puzzle.Element("discount")!.Value);  // 20%

// 构造：XElement 自动做 XML 转义
XElement safe = new XElement("msg",
    new XAttribute("from", "system"),
    "a < b & c > d");
Console.WriteLine(safe.ToString(SaveOptions.DisableFormatting));
// <msg from="system">a &lt; b &amp; c &gt; d</msg>

// 声明节点原样保留
Console.WriteLine(doc.Declaration); // <?xml version="1.0" encoding="utf-8"?>`

const outLinqXml = `$ dotnet run
#1 Blitz ￥29.90 [roguelike,pixel]
12.9
20%
<msg from="system">a &lt; b &amp; c &gt; d</msg>
<?xml version="1.0" encoding="utf-8"?>`

const codeXmlStream = `using System.Text;
using System.Xml;

string path = Path.Combine(Path.GetTempPath(), "games-demo.xml");

// 写入：流式写出，适合生成大文件，内存里不建整棵树
using (XmlWriter writer = XmlWriter.Create(path, new XmlWriterSettings
{
    Indent = true,
    Encoding = new UTF8Encoding(encoderShouldEmitUTF8Identifier: false), // 不写 BOM
}))
{
    writer.WriteStartDocument();
    writer.WriteStartElement("items");
    for (int i = 1; i <= 3; i++)
    {
        writer.WriteStartElement("item");
        writer.WriteAttributeString("id", i.ToString());
        writer.WriteElementString("name", $"Item-{i}");
        writer.WriteEndElement();
    }
    writer.WriteEndElement();
    writer.WriteEndDocument();
}

// 读取：XmlReader 边读边处理，同样不把文档载入内存
int count = 0;
var readerSettings = new XmlReaderSettings
{
    IgnoreComments = true,
    IgnoreWhitespace = true,
    DtdProcessing = DtdProcessing.Prohibit,
    XmlResolver = null,
};
using (XmlReader reader = XmlReader.Create(path, readerSettings))
{
    while (reader.ReadToFollowing("item"))
    {
        string id = reader.GetAttribute("id") ?? "?";
        reader.ReadToFollowing("name");
        string name = reader.ReadElementContentAsString();
        count++;
        Console.WriteLine($"id={id} name={name}");
    }
}
Console.WriteLine($"共 {count} 条");
File.Delete(path);`

const outXmlStream = `$ dotnet run
id=1 name=Item-1
id=2 name=Item-2
id=3 name=Item-3
共 3 条`

const codeXxe = `using System.Xml;
using System.Xml.Linq;

// 在临时目录造一个"敏感文件"，模拟服务器本地文件
string secretFile = Path.Combine(Path.GetTempPath(), "secret.txt");
File.WriteAllText(secretFile, "TOP-SECRET-TOKEN");

// 构造恶意 XML：声明外部实体，内容指向本地文件
string malicious =
    "<!DOCTYPE foo [<!ENTITY xxe SYSTEM \\"" + new Uri(secretFile).AbsoluteUri + "\\">]>" +
    "<root>&xxe;</root>";

// 危险：允许 DTD + 启用了能解析 file:// 的 XmlUrlResolver
var unsafeSettings = new XmlReaderSettings
{
    DtdProcessing = DtdProcessing.Parse,
    XmlResolver = new XmlUrlResolver(),
};
using (XmlReader reader = XmlReader.Create(new StringReader(malicious), unsafeSettings))
{
    XDocument doc = XDocument.Load(reader);
    Console.WriteLine("泄露内容: " + doc.Root!.Value);     // 泄露内容: TOP-SECRET-TOKEN
}

// 安全：生产环境禁止 DTD，并显式置空 XmlResolver
var safeSettings = new XmlReaderSettings
{
    DtdProcessing = DtdProcessing.Prohibit,
    XmlResolver = null,
};
try
{
    using XmlReader reader = XmlReader.Create(new StringReader(malicious), safeSettings);
    XDocument.Load(reader);
}
catch (XmlException)
{
    Console.WriteLine("已拦截恶意 XML");                 // 已拦截恶意 XML
}
File.Delete(secretFile);`

const outXxe = `$ dotnet run
泄露内容: TOP-SECRET-TOKEN
已拦截恶意 XML`

const codeXPath = `using System.Xml.Linq;
using System.Xml.XPath;

XDocument doc = XDocument.Parse("""
<catalog>
  <book category="game" price="29.9"><title>Blitz</title></book>
  <book category="game" price="19.9"><title>Pixel Dungeon</title></book>
  <book category="doc" price="0"><title>Manual</title></book>
</catalog>
""");

// XPathSelectElements：// 表示任意层级，@ 取属性，[ ] 是谓词
var cheapGames = doc.XPathSelectElements("//book[@category='game' and @price < 25]");
foreach (XElement book in cheapGames)
{
    Console.WriteLine(book.Element("title")!.Value);      // Pixel Dungeon
}

// XPathEvaluate：调用 XPath 函数取标量
double total = (double)doc.XPathEvaluate("sum(//book/@price)");
Console.WriteLine($"总价: {total:F1}");                   // 总价: 49.8

// 同样的结果用 LINQ to XML 写
double linqTotal = doc.Descendants("book").Sum(b => (double)b.Attribute("price")!);
Console.WriteLine(linqTotal == total);                   // True`

const outXPath = `$ dotnet run
Pixel Dungeon
总价: 49.8
True`

const codeXmlConfigLegacy = `using System.Xml.Linq;

// 经典 .NET Framework 风格配置（web.config / app.config / log4net 配置）
string xml = """
<configuration>
  <appSettings>
    <add key="MaxRetries" value="3" />
    <add key="TimeoutSeconds" value="30" />
  </appSettings>
  <connectionStrings>
    <add name="Main" connectionString="Host=localhost;Database=game" />
  </connectionStrings>
</configuration>
""";

XDocument doc = XDocument.Parse(xml);

// 一次查询把 <appSettings><add .../></appSettings> 变成字典
Dictionary<string, string> appSettings = doc
    .Descendants("appSettings")
    .Elements("add")
    .ToDictionary(
        e => (string)e.Attribute("key")!,
        e => (string)e.Attribute("value")!);

string mainConn = (string?)doc
    .Descendants("connectionStrings")
    .Elements("add")
    .FirstOrDefault(e => (string?)e.Attribute("name") == "Main")
    ?.Attribute("connectionString") ?? "";

int maxRetries = int.Parse(appSettings["MaxRetries"]);
Console.WriteLine(maxRetries);                    // 3
Console.WriteLine(appSettings["TimeoutSeconds"]); // 30
Console.WriteLine(mainConn);                      // Host=localhost;Database=game`

const outXmlConfigLegacy = `$ dotnet run
3
30
Host=localhost;Database=game`

const codeOptionsPattern = `using Microsoft.Extensions.Options;

// 假设 AppOptions 已按上一段定义（Name / MaxRetries / TimeoutSeconds / Endpoints）
var builder = WebApplication.CreateBuilder(args);

// 绑定 App 节 → AppOptions，并在启动时校验
builder.Services.AddOptions<AppOptions>()
    .Bind(builder.Configuration.GetSection("App"))
    .Validate(o => o.MaxRetries > 0, "App:MaxRetries 必须大于 0")
    .ValidateOnStart();

var app = builder.Build();

// 在接口里注入 IOptions<AppOptions>（需要在 Program.cs 顶部 using Microsoft.Extensions.Options;）
app.MapGet("/health", (IOptions<AppOptions> options) => new
{
    options.Value.Name,
    options.Value.MaxRetries,
});

app.Run();

public sealed class AppOptions
{
    public string Name { get; set; } = "";
    public int MaxRetries { get; set; } = 3;
    public int TimeoutSeconds { get; set; } = 30;
    public Dictionary<string, string> Endpoints { get; set; } = new();
}`

const shellConfigSetup = `$ dotnet new console -n ConfigDemo
$ cd ConfigDemo
$ dotnet add package Microsoft.Extensions.Configuration.Json
$ dotnet add package Microsoft.Extensions.Configuration.EnvironmentVariables
$ dotnet add package Microsoft.Extensions.Configuration.CommandLine
$ dotnet add package Microsoft.Extensions.Configuration.Binder`

const jsonAppSettings = `{
  "App": {
    "Name": "OrderService",
    "MaxRetries": 3,
    "TimeoutSeconds": 30,
    "Endpoints": {
      "Payment": "https://pay.example.com",
      "Inventory": "https://inv.example.com"
    }
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}`

const jsonAppSettingsDev = `{
  "App": {
    "Name": "OrderService.Dev"
  }
}`

const xmlCsproj = `<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <None Update="appsettings.json" CopyToOutputDirectory="PreserveNewest" />
    <None Update="appsettings.Development.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
</Project>`

const codeConfigBind = `using Microsoft.Extensions.Configuration;

string environment = Environment.GetEnvironmentVariable("DOTNET_ENVIRONMENT") ?? "Production";

IConfiguration config = new ConfigurationBuilder()
    .SetBasePath(AppContext.BaseDirectory)
    .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
    .AddJsonFile($"appsettings.{environment}.json", optional: true)
    .AddEnvironmentVariables(prefix: "APP_")
    .AddCommandLine(args)
    .Build();

// 1) 直接按键读取（层级用冒号分隔）
Console.WriteLine($"Name={config["App:Name"]}, MaxRetries={config["App:MaxRetries"]}");

// 2) 标量绑定：GetValue<T> 自动做类型转换
int timeout = config.GetValue<int>("App:TimeoutSeconds");
string? missing = config["App:NotExist"];
Console.WriteLine($"TimeoutSeconds={timeout}, missing={missing ?? "(null)"}");

// 3) 整段绑定为强类型对象（Options 模式的最小形态）
AppOptions options = config.GetSection("App").Get<AppOptions>() ?? new AppOptions();
Console.WriteLine($"{options.Name}: retries={options.MaxRetries}, endpoints={options.Endpoints.Count}");
foreach (var (key, value) in options.Endpoints)
{
    Console.WriteLine($"  {key} => {value}");
}

public sealed class AppOptions
{
    public string Name { get; set; } = "unknown";
    public int MaxRetries { get; set; } = 3;
    public int TimeoutSeconds { get; set; } = 30;
    public Dictionary<string, string> Endpoints { get; set; } = new();
}`

const outConfigBind = `# 场景 1：只读 appsettings.json
$ dotnet run
Name=OrderService, MaxRetries=3
TimeoutSeconds=30, missing=(null)
OrderService: retries=3, endpoints=2
  Inventory => https://inv.example.com
  Payment => https://pay.example.com

# 场景 2：启用 Development 环境 + 环境变量 + 命令行覆盖
$ DOTNET_ENVIRONMENT=Development APP_App__MaxRetries=5 dotnet run -- --App:Name=FromCli
Name=FromCli, MaxRetries=5
TimeoutSeconds=30, missing=(null)
FromCli: retries=5, endpoints=2
  Inventory => https://inv.example.com
  Payment => https://pay.example.com`
</script>

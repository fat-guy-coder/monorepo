<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">📋 System.Text.Json 序列化</h1>
          <p class="text-sm text-slate-500 mt-1">JsonSerializer、JsonPropertyName、JsonSerializerOptions、JsonDocument / JsonNode、源生成器与实战</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第6节</span>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么是 System.Text.Json -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么是 System.Text.Json
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          后端服务之间、前后端之间、配置文件和日志里，JSON 几乎是最通用的结构化数据格式。
          <strong>System.Text.Json</strong>（命名空间 <code>System.Text.Json</code>）从 .NET Core 3.0 起内置在运行时里，
          不需要安装任何 NuGet 包，性能比老牌的 Newtonsoft.Json 更好，而且对 Native AOT / 裁剪（trimming）友好。
          新项目默认都应该用它；只有遇到它确实不支持的老特性（比如复杂 <code>$type</code> 多态、JsonPath 查询）再考虑 Newtonsoft.Json。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">System.Text.Json</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Newtonsoft.Json</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">来源</td><td class="px-4 py-2 border border-slate-200">.NET 内置，零依赖</td><td class="px-4 py-2 border border-slate-200">第三方 NuGet 包</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">默认属性命名</td><td class="px-4 py-2 border border-slate-200">原样（PascalCase）</td><td class="px-4 py-2 border border-slate-200">原样（PascalCase）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">非 ASCII 字符（中文）</td><td class="px-4 py-2 border border-slate-200"><strong>默认转义成 \uXXXX</strong></td><td class="px-4 py-2 border border-slate-200">原样输出</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">反序列化大小写</td><td class="px-4 py-2 border border-slate-200"><strong>默认严格区分</strong></td><td class="px-4 py-2 border border-slate-200">默认不区分</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">注释 / 尾逗号</td><td class="px-4 py-2 border border-slate-200">默认不允许，可在 options 中开启</td><td class="px-4 py-2 border border-slate-200">支持</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">可变 DOM</td><td class="px-4 py-2 border border-slate-200"><code>JsonDocument</code>（只读）+ <code>JsonNode</code>（可变，.NET 6+）</td><td class="px-4 py-2 border border-slate-200"><code>JObject</code> / <code>JToken</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">多态</td><td class="px-4 py-2 border border-slate-200"><code>[JsonPolymorphic]</code>（.NET 7+）</td><td class="px-4 py-2 border border-slate-200"><code>TypeNameHandling</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">AOT / 源生成</td><td class="px-4 py-2 border border-slate-200">✅ 原生支持 <code>JsonSerializerContext</code></td><td class="px-4 py-2 border border-slate-200">以反射为主，需额外配置</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            JSON 就像一张<strong>国际通用的快递面单</strong>：不管发件方内部仓库怎么摆（C# 类、Go struct、JS 对象），
            填到面单上的字段名和格式必须是双方约定好的。<br/>
            <strong>序列化</strong> = 把仓库里的货物清单<strong>翻译并填到面单上</strong>；<strong>反序列化</strong> = 收到面单后按上面的栏目<strong>还原成自己仓库的货架</strong>；
            <code>[JsonPropertyName("order_id")]</code> = 给某个字段<strong>贴一张外部通缉名标签</strong>（内部叫 Id，面单上必须写 order_id）；
            <code>JsonSerializerOptions</code> = 填表规范说明书（要不要缩进、中文怎么处理、空栏目写不写、日期用哪种格式）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            你很熟的 <code>JSON.stringify(obj)</code> ≈ <code>JsonSerializer.Serialize(obj)</code>，<code>JSON.parse(text)</code> ≈ <code>JsonSerializer.Deserialize&lt;T&gt;(text)</code>。
            差别有三点：<strong>①</strong> JS 是动态类型，<code>JSON.parse</code> 返回什么结构运行时才知道；C# 必须写 <code>Deserialize&lt;Player&gt;</code> 指定目标类型，字段类型不匹配会在解析时抛异常。
            <strong>②</strong> JS 对象习惯 camelCase，C# 属性习惯 PascalCase，默认不会自动转换（要配 <code>PropertyNamingPolicy</code>）。
            <strong>③</strong> 浏览器的 <code>JSON.stringify</code> 不会转义中文，而 C# 的 <code>System.Text.Json</code> 默认会把中文转成 <code>\uXXXX</code> 转义序列（语义等价，但日志里看着很难受）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这页的知识点在 Go 里几乎一一对应：<code>json.Marshal</code> ≈ <code>JsonSerializer.Serialize</code>，
            <code>json.Unmarshal</code> ≈ <code>JsonSerializer.Deserialize</code>；
            struct tag <code>`json:"order_id"`</code> ≈ <code>[JsonPropertyName("order_id")]</code>；
            <code>`json:"-"`</code> ≈ <code>[JsonIgnore]</code>；Go 只有导出字段（大写开头）会被序列化 ≈ C# 只序列化 <code>public</code> 属性。
            Go 的 <code>json.Unmarshal</code> 默认忽略未知字段、对字段名大小写不敏感（宽松匹配）——而 C# 默认<strong>大小写敏感且静默忽略未知字段</strong>，
            这一点最坑人：字段没对上反序列化不会报错，只是值悄悄变成默认值。<br/>
            另外 Go 默认会转义 <code>&lt; &amp; &gt;</code> 等 HTML 字符（<code>json.Marshal</code>），跟 STJ 默认转义非 ASCII 一样，都属于「安全默认值，可关但要想清楚」。
          </p>
        </aside>
      </section>

      <!-- 2. 序列化与反序列化入门 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          序列化与反序列化入门：Serialize / Deserialize
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          只需两个静态方法：<code>JsonSerializer.Serialize(对象)</code> 把对象变成 JSON 字符串（重载还能直接写进 <code>Stream</code> / <code>Utf8JsonWriter</code>），
          <code>JsonSerializer.Deserialize&lt;T&gt;(json)</code> 把 JSON 字符串还原成对象。
          能被序列化的是 <strong>public 实例属性</strong>（字段默认不包含，除非设置 <code>IncludeFields = true</code>）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeBasic" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBasic" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">序列化一次对象时，运行时大致做了这些事：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>读取目标类型 <code>Player</code> 的元数据（有哪些 public 属性、每个属性的类型、是否有 <code>[JsonPropertyName]</code> 等特性）。反射模式下靠反射，源生成模式下这份元数据在编译期就生成了。</li>
          <li>按属性声明顺序，为每个属性确定「外部名字」（<code>JsonPropertyName</code> &gt; 命名策略 &gt; 属性原名），写出 <code>"Name":值</code>。</li>
          <li>值按类型规则写出：字符串加引号并转义、数字/布尔原样、对象递归、集合写成 <code>[...]</code>、<code>null</code> 按选项决定写不写。</li>
          <li>拼出完整 JSON 文本（或直接写进 UTF-8 字节流）。</li>
          <li>反序列化走反方向：解析 JSON → 按名字匹配成员 → 调用无参构造函数（或标了 <code>[JsonConstructor]</code> 的构造函数）→ 逐个属性赋值；JSON 结构非法或大类型转换失败会抛 <code>JsonException</code>。</li>
        </ol>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>只序列化 public 属性</strong>：字段、私有属性、方法都不会出现在 JSON 里；需要只读输出可写 <code>{ get; init; }</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>反序列化调用的是<strong>无参构造函数</strong>：给类加一个带参构造后，记得保留无参构造，或给某个构造标 <code>[JsonConstructor]</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Deserialize&lt;T&gt;</code> 签名返回 <code>T?</code>（可空）——因为 JSON 内容可能是字面量 <code>null</code>，此时它返回 <code>null</code> 而不是抛异常；用之前要判空或 <code>?? throw</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>字符串默认转义中文：<code>"林克"</code> → <code>"&#92;u6797&#92;u514B"</code>。二者 JSON 语义完全相同，反序列化回来仍是「林克」；只是可读性差，需要可读输出时配 <code>Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping</code>（见第 4 节）。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>JsonSerializer.Serialize(value)</code> 返回 <code>string</code>，内部要先把 UTF-8 结果解码成 UTF-16 字符串；
            如果最终目的是写文件或发 HTTP，直接用 <code>JsonSerializer.SerializeToUtf8Bytes(value)</code> 拿到 <code>byte[]</code> 再交给 <code>Stream</code> / <code>HttpContent</code>，
            少一次分配和转码。反过来读 HTTP 响应体时用 <code>JsonSerializer.DeserializeAsync&lt;T&gt;(responseStream)</code> 可以流式解析。
          </p>
        </aside>
      </section>

      <!-- 3. 属性映射与命名策略 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          属性映射与命名策略：JsonPropertyName / CamelCase / 大小写
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实接口的 JSON 字段名往往和你 C# 属性名对不上：前端/Go 后端习惯 camelCase（<code>userId</code>），
          Python / 一些开放平台习惯 snake_case（<code>user_id</code>），而 C# 习惯 PascalCase（<code>UserId</code>）。
          STJ 提供三种手段：<code>[JsonPropertyName]</code> 逐个显式指定、<code>PropertyNamingPolicy</code> 全局转换、<code>PropertyNameCaseInsensitive</code> 放宽匹配。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>[JsonPropertyName("x")]</code></td><td class="px-4 py-2 border border-slate-200">单个属性，优先级最高</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">[JsonPropertyName("email_address")]</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>PropertyNamingPolicy = JsonNamingPolicy.CamelCase</code></td><td class="px-4 py-2 border border-slate-200">全局（序列化 + 反序列化）</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">UserId → userId</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>PropertyNameCaseInsensitive = true</code></td><td class="px-4 py-2 border border-slate-200">全局，仅影响反序列化匹配</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">"userId" 能匹配 UserId</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>[JsonIgnore]</code></td><td class="px-4 py-2 border border-slate-200">单个属性，双向忽略</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">密码/内部字段不输出</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeNaming" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputNaming" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>JsonPropertyName</code> 显式指定的名字<strong>不受</strong> <code>PropertyNamingPolicy</code> 影响——特性优先。这正是「和外部接口约定字段名」时最稳的做法：接口协议写死在特性上，不随全局配置变化。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>PropertyNamingPolicy</code> 同时作用于序列化和反序列化：配了 CamelCase 后，反序列化也期望输入是 camelCase。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>默认大小写敏感 + 未知字段静默跳过 = 「名字没对上不报错，只是值变成默认值」。看上面的终端输出：第一次反序列化 <code>UserId</code> 是 0、<code>DisplayName</code> 是空串，只有显式写了 <code>email_address</code> 的 <code>Email</code> 赋值成功。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>[JsonIgnore]</code> 同时阻止序列化和反序列化；只想忽略「写」或只忽略「读」，用 <code>[JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]</code> 之类的条件，或放在选项上的 <code>DefaultIgnoreCondition</code>。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            默认情况下，JSON 里多出来的字段（类里没有对应属性）会被<strong>静默忽略</strong>，不会报错。
            所以「反序列化成功」≠「所有字段都读到了」。如果你希望严格校验（比如配置文件写错字段名要立刻发现），
            加 <code>options.UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow</code>（.NET 8+），
            或者在单元测试里断言关键字段不为默认值。同理，字段名大小写不匹配也是静默失败的典型来源。
          </p>
        </aside>
      </section>

      <!-- 4. JsonSerializerOptions 详解 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          JsonSerializerOptions：缩进、中文、枚举、null
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>JsonSerializerOptions</code> 是所有序列化行为的开关集合。新建一个对象后，常用的也就那么几个属性：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">默认值</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>WriteIndented</code></td><td class="px-4 py-2 border border-slate-200">false</td><td class="px-4 py-2 border border-slate-200">输出带缩进和换行的可读 JSON（仅用于调试/日志/给人看的配置文件）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>PropertyNamingPolicy</code></td><td class="px-4 py-2 border border-slate-200">null（不改名）</td><td class="px-4 py-2 border border-slate-200">全局命名转换，如 <code>JsonNamingPolicy.CamelCase</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>PropertyNameCaseInsensitive</code></td><td class="px-4 py-2 border border-slate-200">false</td><td class="px-4 py-2 border border-slate-200">反序列化时忽略字段名大小写</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>Encoder</code></td><td class="px-4 py-2 border border-slate-200">JavaScriptEncoder.Default</td><td class="px-4 py-2 border border-slate-200">控制字符转义；<code>UnsafeRelaxedJsonEscaping</code> 让中文、<code>+</code>、<code>&amp;</code> 等原样输出</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>DefaultIgnoreCondition</code></td><td class="px-4 py-2 border border-slate-200">Never</td><td class="px-4 py-2 border border-slate-200"><code>WhenWritingNull</code> 不输出 null 属性；<code>WhenWritingDefault</code> 不输出值类型默认值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>Converters</code></td><td class="px-4 py-2 border border-slate-200">空</td><td class="px-4 py-2 border border-slate-200">全局转换器，如 <code>JsonStringEnumConverter</code>（枚举写成字符串）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>NumberHandling</code></td><td class="px-4 py-2 border border-slate-200">Strict</td><td class="px-4 py-2 border border-slate-200"><code>AllowReadingFromString</code> 容忍 "123" 这种字符串数字</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>ReadCommentHandling</code> / <code>AllowTrailingCommas</code></td><td class="px-4 py-2 border border-slate-200">不允许</td><td class="px-4 py-2 border border-slate-200">读配置时常用：<code>Skip</code> 跳过 <code>//</code> 注释，允许末尾多余逗号</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeOptions" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputOptions" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>枚举默认序列化成<strong>数字</strong>（<code>Role.Admin</code> 若不配转换器会输出 <code>1</code>）；加了 <code>JsonStringEnumConverter()</code> 后输出 <code>"Admin"</code>。想让输出 camelCase，传 <code>new JsonStringEnumConverter(JsonNamingPolicy.CamelCase)</code>；只想对单个属性生效，用 <code>[JsonConverter(typeof(JsonStringEnumConverter))]</code> 标在属性上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>UnsafeRelaxedJsonEscaping</code> 的名字里带 Unsafe 是有原因的：它不转义 <code>&lt;</code>、<code>&gt;</code>、<code>&amp;</code> 等字符。如果序列化结果要直接嵌进 HTML/JS 字符串，仍应使用默认编码器以防 XSS；作为 HTTP JSON 响应体或日志输出则通常安全。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>DefaultIgnoreCondition = WhenWritingNull</code> 只影响<strong>写出</strong>，不影响读取：JSON 里没有 <code>nickname</code> 字段时，反序列化后属性保持默认值 <code>null</code>，完全正常。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>JsonSerializerOptions</code> 不要每次调用都 <code>new</code>！第一次用它序列化时，STJ 要生成并缓存大量反射元数据，开销很大；
            STJ 内部按 options <strong>实例</strong>缓存元数据，每次新建就无法复用缓存，高并发下会拖慢性能甚至占用大量内存。
            正确做法：定义为 <code>static readonly JsonSerializerOptions</code> 字段（或用源生成器提供的 <code>Context.Default.Type</code>），全项目复用。
            注意：options 首次被使用后会被「冻结」（冻结后修改属性会抛 <code>InvalidOperationException</code>），所以要在使用前一次性配好。
          </p>
        </aside>
      </section>

      <!-- 5. 嵌套对象、集合与字典 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          嵌套对象、集合、字典与枚举
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实业务对象几乎都是嵌套的：订单包含商品列表、附加标签是字典、状态是枚举、优惠券可能为空。
          好消息是 STJ 会自动递归处理这些结构，不需要你写任何额外代码——只要搞清楚映射规则：
          <code>List&lt;T&gt;</code> / 数组 / <code>IEnumerable&lt;T&gt;</code> ↔ JSON 数组，<code>Dictionary&lt;string, T&gt;</code> ↔ JSON 对象，
          嵌套类 ↔ 嵌套对象。下面是一个完整的订单示例。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeOrder" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputOrder" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>List&lt;OrderItem&gt;</code> 序列化成 <code>[{...}, {...}]</code>；反序列化时 STJ 会自动创建 <code>List</code> 并逐个还原元素，类里用 <code>{ get; set; } = new();</code> 初始化可以避免空引用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Dictionary&lt;string, string&gt;</code> 序列化成 JSON 对象；键类型不是 <code>string</code>（如 <code>Dictionary&lt;int, string&gt;</code>）时，数字键会被写成字符串 <code>"1"</code>，反序列化时再转回。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>decimal</code> 适合金额：STJ 保留小数位（<code>199.00m</code> → <code>199.00</code>），反序列化用 <code>decimal</code> 避免 <code>double</code> 的精度误差（<code>0.1 + 0.2 != 0.3</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>枚举在属性上标 <code>[JsonConverter(typeof(JsonStringEnumConverter))]</code> 后写成字符串 <code>"Paid"</code>，可读性远好于数字 <code>1</code>，也不怕以后枚举插入新值导致数字错位。反序列化如果遇到不认识的枚举字符串，会抛 <code>JsonException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>接口返回的数字偶尔是字符串（例如 Java 后端把 <code>long</code> 的 ID 写成 <code>"10086"</code>）：给属性或 options 配 <code>[JsonNumberHandling(JsonNumberHandling.AllowReadingFromString)]</code> 就能兼容读取。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这段订单 JSON 放到前端就是 <code>JSON.parse(json).items.map(i =&gt; i.qty * i.price)</code>；在 C# 里变成了强类型的 <code>order.Items.Sum(i =&gt; i.Quantity * i.UnitPrice)</code>——
            少了运行时猜字段类型的心智负担，代价是 C# 类必须提前声明所有字段。
            前端常见「API 返回字段和 TS interface 对不上，页面全是 undefined」，在 C# 里对应的就是「<code>[JsonPropertyName]</code> 写错/漏写，反序列化后属性是默认值 0 或空串」，
            而且同样不会报错，所以写完模型最好用真实报文跑一次断言。
          </p>
        </aside>
      </section>

      <!-- 6. 只读解析：JsonDocument / JsonElement / JsonNode -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          只读解析：JsonDocument / JsonElement / JsonNode
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不是所有 JSON 都有对应的 C# 类：第三方回调报文结构不固定、只关心其中两三个字段、或者字段名是用户自定义的。
          这时可以用「DOM 式解析」：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code>JsonDocument</code></strong>：<strong>只读</strong>、高性能的文档模型，内部使用内存池，所以<strong>必须 Dispose</strong>（用 <code>using</code>）。<code>doc.RootElement</code> 拿到根 <code>JsonElement</code>，再 <code>GetProperty</code> / <code>EnumerateArray</code> 逐层取值。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code>JsonElement</code></strong>：文档里的一个节点视图，<strong>生命周期不能超过所属的 <code>JsonDocument</code></strong>——文档 Dispose 后再访问会抛 <code>ObjectDisposedException</code>。要长期保存某节点，调 <code>element.Clone()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code>JsonNode</code></strong>（.NET 6+，命名空间 <code>System.Text.Json.Nodes</code>）：<strong>可变</strong> DOM，像 JS 对象一样 <code>node["data"]["users"][0]["name"]</code> 访问和赋值，写起来舒服但分配更多、性能不如 <code>JsonDocument</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>JsonElement.GetString()</code> / <code>GetInt32()</code> / <code>GetBoolean()</code> 等方法在类型不匹配时抛 <code>InvalidOperationException</code>；<code>GetProperty(name)</code> 在属性不存在时抛 <code>KeyNotFoundException</code>。要宽容取值，用 <code>TryGetProperty(name, out var el)</code> 并先看 <code>el.ValueKind</code>（<code>String</code> / <code>Number</code> / <code>Null</code> / <code>Object</code> / <code>Array</code>…）。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeDoc" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputDoc" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">如果需要修改解析出来的结构，换成 <code>JsonNode</code> 更方便（继续使用上面的 <code>apiJson</code>）：</p>

        <div class="mb-4">
          <Code language="csharp" :code="codeNode" title="Program.cs（续）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputNode" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>JsonDocument.Parse</code> 默认会接受一个 JSON 字面量 <code>null</code>（<code>RootElement</code> 的 <code>ValueKind</code> 是 <code>Null</code>），但空字符串、空白、尾随逗号、注释都会抛 <code>JsonException</code>。
            还有一个容易忽略的点：<code>JsonElement</code> 只是指向 <code>JsonDocument</code> 内部缓冲区的<strong>视图</strong>，把 <code>element</code> 存进列表跨方法返回、而 <code>doc</code> 已经 <code>using</code> 结束后再访问，就会炸；要么同步用完，要么先 <code>Clone()</code>。
          </p>
        </aside>
      </section>

      <!-- 7. 源生成器与 Native AOT -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          源生成器 JsonSerializerContext 与 AOT 简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          默认的 <code>JsonSerializer.Serialize</code> 走<strong>反射</strong>：运行时扫描属性、调用 getter/setter。
          这在大多数场景没问题，但有两个短板：<strong>启动时首次序列化要动态生成元数据</strong>（冷启动变慢），
          以及<strong>反射依赖的成员在 Native AOT / 裁剪（trimming）发布后可能被编译器裁掉</strong>，导致运行时抛异常。
          .NET 6+ 提供了<strong>源生成器（source generator）</strong>：编译期就为指定类型生成序列化代码，运行时零反射。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSourceGen" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="codeCsproj" title="App.csproj（AOT 片段）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>三步用法：<strong>①</strong> 写一个 <code>partial class</code> 继承 <code>JsonSerializerContext</code>（通常标 <code>internal</code>），<strong>②</strong> 每要多序列化一种类型就加一个 <code>[JsonSerializable(typeof(Xxx))]</code>，<strong>③</strong> 调用时把 <code>AppJsonContext.Default.Xxx</code> 作为 <code>JsonTypeInfo&lt;T&gt;</code> 传进去，而不是只传对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>上下文类也可以带自定义选项：在类上加 <code>[JsonSourceGenerationOptions(WriteIndented = true, PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]</code>，生成的 <code>Default</code> 就会按这些规则来。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>发布 Native AOT（<code>dotnet publish -r win-x64 -c Release</code> 配合 <code>PublishAot</code>）后，反射序列化会被禁用；此时若还有类型没在上下文里登记，运行时会抛 <code>NotSupportedException</code>——所以要把所有「顶层」类型都注册进去（嵌套类型和集合元素会自动包含）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>即使不发布 AOT，源生成器也能带来更快的启动和更低的常驻内存，ASP.NET Core 的 <code>System.Text.Json</code> 源生成也正是基于这个机制。官方文档里把它称为「STJ 的推荐生产模式」。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>encoding/json</code> 通过结构体标签在编译期就能确定字段映射，本身就是「<strong>无反射元数据缓存压力、无动态生成</strong>」的方案，所以 Go 编译出来的二进制天然适合静态部署；
            C# 默认走反射，需要源生成器来追平这种「编译期确定、零运行时反射」的体验。
            如果你用过 <code>easyjson</code> / <code>json-iterator</code> 这类 Go 的代码生成/加速库，<code>JsonSerializerContext</code> 的概念和它们如出一辙——都是把序列化代码提前生成出来。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            源生成器不是「加上就万事大吉」：它在编译期运行，报错会直接变成<code>编译器错误/警告</code>（常见是：类型没有无参构造、属性没有 setter、<code>JsonSerializerContext</code> 忘了加 <code>partial</code>、类型定义在不可访问的区域）。
            另外不要在源生成模式下混用反射重载（<code>JsonSerializer.Serialize(obj)</code> 不带 typeInfo）——那仍然会走反射，AOT 下直接失败。
          </p>
        </aside>
      </section>

      <!-- 8. 实战：配置读取与 API 请求体 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实战：读取配置文件 + 构造 API 请求体
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的知识串起来：读一个带注释的 <code>appsettings.json</code>（宽容模式解析 + 大小写不敏感），
          构造一个发给后端的 snake_case 请求体，并演示字段类型错误时 <code>JsonException</code> 怎么被捕获和包装。
          <code>JsonException</code> 的 <code>Path</code>、<code>LineNumber</code>、<code>BytePositionInLine</code> 能直接定位到出错字段，排错时非常有用。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codePractical" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPractical" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>读配置用宽松选项：<code>PropertyNameCaseInsensitive = true</code> 让 <code>server</code> 能赋给 <code>Server</code>；<code>ReadCommentHandling = JsonCommentHandling.Skip</code> 跳过 JSON 里的 <code>//</code> 注释；<code>AllowTrailingCommas = true</code> 允许最后一个字段后的逗号。很多项目的配置文件都靠这三项才「写起来顺」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>写请求体用 <code>record</code> + <code>init</code>：记录类天然适合做 DTO（数据传输对象），<code>[JsonPropertyName]</code> 显式锁定接口字段名（<code>user_id</code> / <code>sku</code> / <code>qty</code>），改内部属性名也不会破坏协议。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>发 HTTP 时把序列化结果交给 <code>StringContent</code>（或 <code>JsonContent.Create(request)</code>，.NET 6+ 的内置辅助类），媒体类型写 <code>application/json</code>：<code>new StringContent(body, Encoding.UTF8, "application/json")</code>，再 <code>await httpClient.PostAsync(url, content)</code>（HttpClient 的用法在阶段 6 异步编程里展开）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>JsonSerializer.Deserialize</code> 遇到类型不匹配（上面把 <code>maxRetries</code> 写成字符串 <code>"abc"</code>）会抛 <code>JsonException</code>，消息里包含 <code>Path: $.MaxRetries</code> 等定位信息；对配置读取场景，应该捕获 <code>JsonException</code> 后包装成带文件路径的业务异常，或者记录日志后回退默认配置。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Deserialize</code> 返回 <code>T?</code>：配置文件内容恰好是 <code>null</code> 字面量时返回 <code>null</code>，所以 <code>?? throw new InvalidOperationException(...)</code> 是配置加载里非常标准的防御写法。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            这节实战用 <code>File.ReadAllText</code> 读配置是为了示例直观。真实项目里还可以把整条流式链路打通：
            读取用 <code>JsonSerializer.DeserializeAsync&lt;AppConfig&gt;(stream, options)</code>，写出用 <code>JsonSerializer.SerializeAsync(stream, config, options)</code> 或 <code>SerializeToUtf8Bytes</code>——
            这样配置/请求体直接走上一节的 <code>Stream</code>，不经过多余的字符串中转。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>

        <div class="mb-4">
          <Code language="csharp" :code="codeBadJson" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBadJson" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>Deserialize&lt;T&gt;</code> 的三种典型「坑」：<code>T</code> 是引用类型且 JSON 为 <code>"null"</code> 时<strong>返回 null</strong>（不抛异常）；
            因为默认大小写敏感 + 未知字段静默跳过，字段名对不上会<strong>静默得到默认值</strong>；而类型不匹配（<code>"abc"</code> 给 <code>int</code>）或语法错误才抛 <code>JsonException</code>。
            所以「没抛异常」不代表数据正确，关键业务字段该断言就断言。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            安全提醒：不要对不可信的外部输入使用 <code>TypeNameHandling</code> 式的「按 JSON 里的类型名创建任意类型」反序列化（Newtonsoft 的老坑）；
            STJ 的多态反序列化（<code>[JsonPolymorphic]</code>）只允许明确登记的派生类型，相对安全，但同样不要在未登记的情况下臆想它能还原任意子类。
            另外反序列化超大 JSON 前要评估体积，避免被恶意大报文打爆内存。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            循环引用会抛 <code>JsonException</code>（例如订单 → 用户 → 订单）：STJ 默认检测到环就报错，不会无限递归。
            需要处理循环引用/多引用同一对象时配 <code>ReferenceHandler = ReferenceHandler.IgnoreCycles</code>（断开环）或 <code>ReferenceHandler.Preserve</code>（加 <code>$id</code>/<code>$ref</code> 元数据，但输出就不再是干净的通用 JSON，前端消费方要能理解）。
            更推荐从模型设计上避免双向导航属性同时被序列化。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong><br/>
            · 项目里为「内部通用」和「对外接口」各维护一个 <code>static readonly JsonSerializerOptions</code>（或直接用源生成的 <code>Context.Default</code>），全项目复用；<br/>
            · 对外协议的字段名一律用 <code>[JsonPropertyName]</code> 显式标注，不依赖全局命名策略；<br/>
            · 往文件/HTTP 写时用 <code>SerializeToUtf8Bytes</code> 或 <code>SerializeAsync</code>，从网络读时用 <code>DeserializeAsync&lt;T&gt;(stream)</code>，尽量走 UTF-8 字节；<br/>
            · 金额用 <code>decimal</code>、时间用明确的 ISO-8601 字符串或统一约定格式、枚举用 <code>JsonStringEnumConverter</code>；<br/>
            · 配置读取捕获 <code>JsonException</code> 并附上文件路径；生产环境/客户端项目启用源生成器（并考虑 <code>PublishAot</code>）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            调试时把序列化结果打印成 <code>WriteIndented = true</code> 的格式能一眼看出层级问题；
            但生产日志如果量大，缩进会显著增加日志体积，用紧凑格式即可。
            另外 <code>JsonSerializerOptions.WriteIndented = true</code> 输出的换行符在不同平台表现一致（固定 <code>\n</code>），不用担心 Windows/Linux 混用。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">任务</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API / 配置</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">对象 → JSON 字符串</td><td class="px-4 py-2 border border-slate-200"><code>JsonSerializer.Serialize(obj, options)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">对象 → UTF-8 字节（发给网络/文件）</td><td class="px-4 py-2 border border-slate-200"><code>JsonSerializer.SerializeToUtf8Bytes(obj, options)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">JSON → 对象</td><td class="px-4 py-2 border border-slate-200"><code>JsonSerializer.Deserialize&lt;T&gt;(json, options)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">字段名映射到外部协议</td><td class="px-4 py-2 border border-slate-200"><code>[JsonPropertyName("...")]</code> / <code>PropertyNamingPolicy</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">中文不转义 / 格式化输出</td><td class="px-4 py-2 border border-slate-200"><code>Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping</code> / <code>WriteIndented</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">枚举写字符串 / 忽略 null</td><td class="px-4 py-2 border border-slate-200"><code>JsonStringEnumConverter</code> / <code>DefaultIgnoreCondition</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">结构未知的 JSON 只读解析</td><td class="px-4 py-2 border border-slate-200"><code>JsonDocument</code> + <code>JsonElement</code>（<code>using</code>！）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">需要修改的 JSON DOM</td><td class="px-4 py-2 border border-slate-200"><code>JsonNode.Parse(...)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">AOT / 高性能、零反射</td><td class="px-4 py-2 border border-slate-200"><code>JsonSerializerContext</code> + <code>[JsonSerializable]</code></td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>STJ = 内置、高性能、默认严格：非 ASCII 会转义、字段名大小写敏感、未知字段静默忽略——三条「默认行为」是踩坑高发区。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>属性用 <code>[JsonPropertyName]</code> 显式绑定外部协议，<code>[JsonIgnore]</code> 排除敏感字段；选项对象要静态复用，不要每次 new。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>嵌套对象 / 集合 / 字典 / 枚举自动支持；金额用 <code>decimal</code>；枚举用 <code>JsonStringEnumConverter</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>结构不固定用 <code>JsonDocument</code>（只读、要 Dispose、节点不能活过文档）或 <code>JsonNode</code>（可改）；AOT 场景用源生成器 <code>JsonSerializerContext</code>。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-2">
          <p class="text-sm text-blue-800"><strong>💡 下一节预告：</strong>
            下一节进入「正则表达式与日期时间」：用正则校验/解析文本（如日志里的时间戳、邮箱、URL），
            用 <code>DateTime</code> / <code>DateTimeOffset</code> / <code>TimeSpan</code> 处理时区与格式化——JSON 里序列化出来的时间字符串如何正确读写，也会在那里闭环。
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-5-5-streams'" text="← 上一节：Stream 与内存流" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-5-7-regex-datetime'" text="下一节：正则表达式与日期时间 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么是 System.Text.Json" },
  { id: "sec-2", name: "Serialize / Deserialize 入门" },
  { id: "sec-3", name: "属性映射与命名策略" },
  { id: "sec-4", name: "JsonSerializerOptions 详解" },
  { id: "sec-5", name: "嵌套对象、集合与字典" },
  { id: "sec-6", name: "JsonDocument 与 JsonNode" },
  { id: "sec-7", name: "源生成器与 AOT" },
  { id: "sec-8", name: "实战：配置与 API 请求体" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const codeBasic = `using System;
using System.Text.Json;

var player = new Player { Name = "林克", Level = 12, Hp = 87.5, Online = true };

// 序列化：对象 -> JSON 字符串（默认会转义中文）
string json = JsonSerializer.Serialize(player);
Console.WriteLine(json);

// 反序列化：JSON 字符串 -> 对象
Player? back = JsonSerializer.Deserialize<Player>(json);
Console.WriteLine($"{back?.Name} Lv.{back?.Level} HP {back?.Hp}");

// 带缩进 + 保留中文原样输出
var pretty = new JsonSerializerOptions
{
    WriteIndented = true,
    Encoder = System.Text.Encodings.Web.JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
};
Console.WriteLine(JsonSerializer.Serialize(player, pretty));

public class Player
{
    public string Name { get; set; } = "";
    public int Level { get; set; }
    public double Hp { get; set; }
    public bool Online { get; set; }
}`

const outputBasic = `$ dotnet run
{"Name":"\\u6797\\u514B","Level":12,"Hp":87.5,"Online":true}
林克 Lv.12 HP 87.5
{
  "Name": "林克",
  "Level": 12,
  "Hp": 87.5,
  "Online": true
}`

const codeNaming = `using System;
using System.Text.Json;
using System.Text.Json.Serialization;

var options = new JsonSerializerOptions
{
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
};

var dto = new UserDto
{
    UserId = 7,
    DisplayName = "Neo",
    Email = "neo@example.com",
    PasswordHash = "secret",
};

string json = JsonSerializer.Serialize(dto, options);
Console.WriteLine(json);
// 特性 email_address 优先于 CamelCase；PasswordHash 被 JsonIgnore 排除

// 模拟外部接口发来的 camelCase + 显式字段名
string incoming = """{"userId":8,"displayName":"Trinity","email_address":"trinity@example.com"}""";

// 默认大小写敏感：userId / displayName 认不出来，被静默跳过
UserDto? strict = JsonSerializer.Deserialize<UserDto>(incoming);
Console.WriteLine($"大小写敏感: {strict?.UserId} / '{strict?.DisplayName}' / {strict?.Email}");

// 开启忽略大小写后全部匹配
var lenient = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };
UserDto? user = JsonSerializer.Deserialize<UserDto>(incoming, lenient);
Console.WriteLine($"忽略大小写: {user?.UserId} / {user?.DisplayName} / {user?.Email}");

// 类型声明必须放在顶级语句之后
public class UserDto
{
    public long UserId { get; set; }
    public string DisplayName { get; set; } = "";

    [JsonIgnore]
    public string PasswordHash { get; set; } = "";

    [JsonPropertyName("email_address")]
    public string Email { get; set; } = "";
}`

const outputNaming = `$ dotnet run
{"userId":7,"displayName":"Neo","email_address":"neo@example.com"}
大小写敏感: 0 / '' / trinity@example.com
忽略大小写: 8 / Trinity / trinity@example.com`

const codeOptions = `using System;
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Json.Serialization;

var options = new JsonSerializerOptions
{
    WriteIndented = true,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull,
    Converters = { new JsonStringEnumConverter() },
};

var account = new Account { Name = "王小明", Role = Role.Admin, Nickname = null };
string json = JsonSerializer.Serialize(account, options);
Console.WriteLine(json);

// 不配 JsonStringEnumConverter 时，枚举会写成数字
var noConverter = new JsonSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase };
Console.WriteLine(JsonSerializer.Serialize(account, noConverter));
// {"name":"\\u738B\\u5C0F\\u660E","role":1,"nickname":null}

public enum Role { Guest, Admin, SuperAdmin }

public class Account
{
    public string Name { get; set; } = "";
    public Role Role { get; set; }
    public string? Nickname { get; set; }
}`

const outputOptions = `$ dotnet run
{
  "name": "王小明",
  "role": "Admin"
}
{"name":"\\u738B\\u5C0F\\u660E","role":1,"nickname":null}`

const codeOrder = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Json.Serialization;

var options = new JsonSerializerOptions
{
    WriteIndented = true,
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull,
};

var order = new Order
{
    Id = 10086,
    Customer = "张三",
    Status = OrderStatus.Paid,
    Items = new List<OrderItem>
    {
        new() { Sku = "SWORD-01", Quantity = 1, UnitPrice = 199.00m },
        new() { Sku = "POTION-HP", Quantity = 3, UnitPrice = 15.50m },
    },
    Tags = new Dictionary<string, string> { ["region"] = "cn-east", ["channel"] = "web" },
};

string json = JsonSerializer.Serialize(order, options);
Console.WriteLine(json);

// 反序列化回来并做计算
var parsed = JsonSerializer.Deserialize<Order>(json, options)!;
decimal total = parsed.Items.Sum(i => i.Quantity * i.UnitPrice);
Console.WriteLine($"{parsed.Id} / {parsed.Status} / {parsed.Items.Count} 件商品 / 合计 {total}");

// 数据类型声明放在顶级语句之后
public enum OrderStatus { Pending, Paid, Shipped, Cancelled }

public class OrderItem
{
    [JsonPropertyName("sku")]
    public string Sku { get; set; } = "";

    [JsonPropertyName("qty")]
    public int Quantity { get; set; }

    [JsonPropertyName("price")]
    public decimal UnitPrice { get; set; }
}

public class Order
{
    [JsonPropertyName("order_id")]
    public long Id { get; set; }

    [JsonPropertyName("customer")]
    public string Customer { get; set; } = "";

    [JsonPropertyName("items")]
    public List<OrderItem> Items { get; set; } = new();

    [JsonPropertyName("coupon")]
    public string? Coupon { get; set; }   // 可为 null

    [JsonPropertyName("status")]
    [JsonConverter(typeof(JsonStringEnumConverter))]
    public OrderStatus Status { get; set; }

    [JsonPropertyName("tags")]
    public Dictionary<string, string> Tags { get; set; } = new();
}`

const outputOrder = `$ dotnet run
{
  "order_id": 10086,
  "customer": "张三",
  "items": [
    {
      "sku": "SWORD-01",
      "qty": 1,
      "price": 199.00
    },
    {
      "sku": "POTION-HP",
      "qty": 3,
      "price": 15.50
    }
  ],
  "status": "Paid",
  "tags": {
    "region": "cn-east",
    "channel": "web"
  }
}
10086 / Paid / 2 件商品 / 合计 245.50`

const codeDoc = `using System;
using System.Text.Json;

// 模拟一段结构不固定的第三方 API 响应
string apiJson = """
{
  "code": 0,
  "message": "ok",
  "data": {
    "total": 2,
    "users": [
      { "id": 1, "name": "Alice", "roles": ["admin", "ops"] },
      { "id": 2, "name": "Bob", "roles": [] }
    ]
  }
}
""";

using JsonDocument doc = JsonDocument.Parse(apiJson);
JsonElement root = doc.RootElement;

// 1. 已知字段直接取
int code = root.GetProperty("code").GetInt32();
string message = root.GetProperty("message").GetString()!;
Console.WriteLine($"code={code}, message={message}");

// 2. 可能不存在的字段用 TryGetProperty，避免 KeyNotFoundException
if (root.TryGetProperty("trace_id", out JsonElement traceId))
    Console.WriteLine($"trace_id={traceId.GetString()}");
else
    Console.WriteLine("没有 trace_id 字段");

// 3. 遍历数组与嵌套对象
JsonElement users = root.GetProperty("data").GetProperty("users");
Console.WriteLine($"用户数: {users.GetArrayLength()}");
foreach (JsonElement user in users.EnumerateArray())
{
    string name = user.GetProperty("name").GetString()!;
    int roleCount = user.GetProperty("roles").GetArrayLength();
    Console.WriteLine($"{name} 角色数={roleCount}");
}`

const outputDoc = `$ dotnet run
code=0, message=ok
没有 trace_id 字段
用户数: 2
Alice 角色数=2
Bob 角色数=0`

const codeNode = `using System;
using System.Text.Json.Nodes;

// 用可变 DOM 解析同一个 apiJson，并顺手改掉 data.total
JsonNode? node = JsonNode.Parse(apiJson);
string? firstName = node?["data"]?["users"]?[0]?["name"]?.GetValue<string>();

node!["data"]!["total"] = 3;   // 直接赋值修改节点

Console.WriteLine(firstName);                    // Alice
Console.WriteLine(node!["data"]!["total"]);      // 3`

const outputNode = `$ dotnet run
Alice
3`

const codeSourceGen = `using System;
using System.Text.Json;
using System.Text.Json.Serialization;

Player player = new() { Name = "林克", Level = 12, Hp = 87.5 };

// 把编译期生成的 JsonTypeInfo<T> 传给 Serializer（零反射）
string json = JsonSerializer.Serialize(player, AppJsonContext.Default.Player);

// 反序列化同理
Player? back = JsonSerializer.Deserialize(json, AppJsonContext.Default.Player);
Console.WriteLine($"{back?.Name} Lv.{back?.Level}");   // 林克 Lv.12

// 1. 声明 partial 上下文类，登记需要序列化的顶层类型
// （想全局配置可在类上加 [JsonSourceGenerationOptions(WriteIndented = true)]）
[JsonSerializable(typeof(Player))]
[JsonSerializable(typeof(Order))]
internal partial class AppJsonContext : JsonSerializerContext
{
}

public class Player
{
    public string Name { get; set; } = "";
    public int Level { get; set; }
    public double Hp { get; set; }
}

public class Order
{
    public long Id { get; set; }
}`

const codeCsproj = `<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <PublishAot>true</PublishAot>
    <JsonSerializerIsReflectionEnabledByDefault>false</JsonSerializerIsReflectionEnabledByDefault>
  </PropertyGroup>
</Project>`

const codePractical = `using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Json.Serialization;

const string configPath = "appsettings.json";

string configJson = """
{
  // 服务监听配置（团队约定配置里写 camelCase）
  "server": { "host": "0.0.0.0", "port": 8080 },
  "maxRetries": 5,
  "timeoutMs": 3000,
}
""";
File.WriteAllText(configPath, configJson, Encoding.UTF8);

var readOptions = new JsonSerializerOptions
{
    PropertyNameCaseInsensitive = true,        // server -> Server
    ReadCommentHandling = JsonCommentHandling.Skip,
    AllowTrailingCommas = true,
};

AppConfig config = LoadConfig(configPath, readOptions);
Console.WriteLine($"{config.Server.Host}:{config.Server.Port}, retries={config.MaxRetries}");

// 构造要发给后端的 JSON 请求体（接口规范要求 snake_case）
var request = new CreateOrderRequest
{
    UserId = 42,
    Items = new List<OrderItemDto>
    {
        new() { Sku = "SWORD-01", Qty = 1 },
        new() { Sku = "POTION-HP", Qty = 3 },
    },
};

var writeOptions = new JsonSerializerOptions
{
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
};
string body = JsonSerializer.Serialize(request, writeOptions);
Console.WriteLine(body);
// 实际发请求时：
// using var content = new StringContent(body, Encoding.UTF8, "application/json");

// 故意给一段类型不匹配的 JSON：int 字段收到 "abc" 会抛 JsonException
try
{
    JsonSerializer.Deserialize<AppConfig>("""{"MaxRetries": "abc"}""", readOptions);
}
catch (JsonException ex)
{
    Console.WriteLine($"解析失败字段: {ex.Path}");
}

File.Delete(configPath);

static AppConfig LoadConfig(string path, JsonSerializerOptions options)
{
    try
    {
        string json = File.ReadAllText(path, Encoding.UTF8);
        return JsonSerializer.Deserialize<AppConfig>(json, options)
               ?? throw new InvalidOperationException("配置内容为 null");
    }
    catch (JsonException ex)
    {
        throw new InvalidOperationException($"配置文件格式错误: {ex.Message}", ex);
    }
}

public record ServerConfig
{
    public string Host { get; init; } = "127.0.0.1";
    public int Port { get; init; } = 3000;
}

public record AppConfig
{
    public ServerConfig Server { get; init; } = new();
    public int MaxRetries { get; init; } = 3;
    public int TimeoutMs { get; init; } = 2000;
}

public record OrderItemDto
{
    [JsonPropertyName("sku")]
    public string Sku { get; init; } = "";

    [JsonPropertyName("qty")]
    public int Qty { get; init; }
}

public record CreateOrderRequest
{
    [JsonPropertyName("user_id")]
    public long UserId { get; init; }

    [JsonPropertyName("items")]
    public List<OrderItemDto> Items { get; init; } = new();
}`

const outputPractical = `$ dotnet run
0.0.0.0:8080, retries=5
{"user_id":42,"items":[{"sku":"SWORD-01","qty":1},{"sku":"POTION-HP","qty":3}]}
解析失败字段: $.MaxRetries`

const codeBadJson = `using System;
using System.Collections.Generic;
using System.Text.Json;

// 1. 字面量 null -> 返回 null，不抛异常
var maybeNull = JsonSerializer.Deserialize<Dictionary<string, int>>("null");
Console.WriteLine(maybeNull is null);

// 2. 空白 / 空字符串不是合法 JSON -> JsonException
try
{
    JsonSerializer.Deserialize<Dictionary<string, int>>("   ");
}
catch (JsonException)
{
    Console.WriteLine("空白不是合法 JSON");
}

// 3. 值类型不匹配 -> JsonException，Path 指出出错字段
try
{
    JsonSerializer.Deserialize<Dictionary<string, int>>("""{"a": 1, "b": "x"}""");
}
catch (JsonException ex)
{
    Console.WriteLine($"路径: {ex.Path}");
}`

const outputBadJson = `$ dotnet run
True
空白不是合法 JSON
路径: $.b`
</script>

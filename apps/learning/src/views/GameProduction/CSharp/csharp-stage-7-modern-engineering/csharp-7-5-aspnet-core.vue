<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🌐 ASP.NET Core Web API 入门</h1>
          <p class="text-sm text-slate-500 mt-1">Minimal API · Controller 风格 · 路由与模型绑定 · 中间件管线 · 依赖注入 · Swagger · 统一响应与 ProblemDetails</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第5节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么是 ASP.NET Core -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么是 ASP.NET Core
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面六阶段我们已经把 C# 的语言特性、集合、LINQ、异步、依赖注入全部学会了。现在是「把语言变成服务」的时刻：
          <strong>ASP.NET Core</strong> 是微软官方、跨平台、高性能的 Web 框架，一个进程里同时提供
          HTTP 服务、路由、模型绑定、参数校验、依赖注入、配置系统、日志、中间件管线。
          和 Go 里「<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">net/http</code> 标准库 + 自己拼装」不同，ASP.NET Core 开箱就是一套完整的应用骨架，但又把每一层都做成了可替换的接口。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ASP.NET Core</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go net/http</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go Gin</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">注册路由</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">app.MapGet / [HttpGet]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">http.HandleFunc</code>（1.22 支持方法+路径）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">r.GET("/x", h)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">中间件</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">app.Use(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">函数包 <code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Handler</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">r.Use(...)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">参数绑定</td>
                <td class="px-4 py-2 border border-slate-200">方法参数自动绑定 + <code class="bg-slate-100 px-1 rounded text-xs font-mono">[FromBody]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">json.NewDecoder(r.Body).Decode</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">c.ShouldBindJSON</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">参数校验</td>
                <td class="px-4 py-2 border border-slate-200">DataAnnotations / FluentValidation（自动 400）</td>
                <td class="px-4 py-2 border border-slate-200">手写 if</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">binding:"required"</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">依赖注入</td>
                <td class="px-4 py-2 border border-slate-200">内置容器：<code class="bg-slate-100 px-1 rounded text-xs font-mono">builder.Services.Add*</code></td>
                <td class="px-4 py-2 border border-slate-200">构造函数手动传入</td>
                <td class="px-4 py-2 border border-slate-200">构造函数手动传入 / wire</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">OpenAPI</td>
                <td class="px-4 py-2 border border-slate-200">Swashbuckle / 内置 OpenAPI</td>
                <td class="px-4 py-2 border border-slate-200">手写</td>
                <td class="px-4 py-2 border border-slate-200">swaggo/swag</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">统一错误</td>
                <td class="px-4 py-2 border border-slate-200">ProblemDetails（RFC 7807）</td>
                <td class="px-4 py-2 border border-slate-200">自己写 JSON</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">c.Error / 自定义</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">并发模型</td>
                <td class="px-4 py-2 border border-slate-200">async/await + 线程池</td>
                <td class="px-4 py-2 border border-slate-200">goroutine per 连接</td>
                <td class="px-4 py-2 border border-slate-200">goroutine per 连接</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          ASP.NET Core 像一个精装写字楼：大堂（中间件管线）、前台（路由）、工位（Controller/Endpoint）、物业系统（依赖注入）、监控（日志）、消防通道（异常处理）全部预装好，你只需要往里搬业务。Go 的 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">net/http</code> 更像一块毛坯地，水管电线都要自己接——灵活、可控，但每个项目都得重复搭骨架。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          如果你写过 <strong>Express / Koa / Fastify / NestJS</strong>，会发现几乎一一对应：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">app.MapGet("/todos", handler)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">app.get('/todos', handler)</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">app.Use(...)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">app.use((req, res, next) =&gt; ...)</code>；Controller 类 ≈ NestJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Controller()</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Get()</code>，只不过 C# 用特性（Attribute）标注方法，靠反射发现路由。连 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">next()</code> 的「交给下一个中间件」语义都完全一致。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Program.cs</code> 之于 ASP.NET Core，相当于 Go 里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">main.go</code>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">builder.Services.AddXxx()</code> ≈ Go 里在起 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">http.Server</code> 前组装依赖；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">app.UseXxx()</code> ≈ 用一个接 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">http.HandlerFunc</code> 的高阶函数套娃（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">loggingMiddleware(next http.Handler)</code>）。最大区别是 ASP.NET Core 的 DI 容器是框架自带的，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Controller</code> 构造函数参数由框架自动注入；Go 社区通常直接 new 出依赖再传进去，或者用 wire/fx 这类代码生成方案。
          </p>
        </aside>
      </section>

      <!-- 2. Minimal API -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          创建项目与 Minimal API 初体验
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用 .NET CLI 创建项目。模板 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">webapi</code> 默认是 <strong>Minimal API</strong> 风格（.NET 6+）：没有 Controller 类，直接把路由和业务函数写在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code> 里，适合小服务、微服务、BFF。先把默认生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code> 内容替换成下面这份最简示例（.NET 8+）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="minimalCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="minimalOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">Minimal API 的核心就是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Map{Verb}(路由, 处理函数)</code>，处理函数的参数由框架自动完成「模型绑定」：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>路由模板里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{name}</code> → 绑定到同名普通参数（路径参数）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>不在路由里出现的简单类型参数（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int a, int b</code>）→ 从查询字符串 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?a=3&amp;b=4</code> 绑定。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>复杂类型参数（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EchoRequest req</code>）→ 默认从 JSON 请求体反序列化（POST/PUT）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>返回值：string / 对象 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Results.*</code>，自动序列化为 JSON（string 默认是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">text/plain</code>）。</span></li>
        </ul>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WebApplication.CreateBuilder(args)</code>：创建应用构建器，加载 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">appsettings.json</code>、环境变量、日志、DI 容器，得到一个内置 Kestrel 服务器的应用。</li>
          <li>往 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">builder.Services</code> 注册服务（本示例没有需要注册的）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">builder.Build()</code>：冻结容器，构造 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WebApplication</code>，此时中间件管线是空的。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">app.MapGet / MapPost</code>：向路由表注册「方法 + 路径 → 处理函数」映射，同时把委托包装成一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RequestDelegate</code>（自动做参数绑定、调用、把返回值写回响应）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">app.Run()</code>：启动 Kestrel 监听端口，阻塞等待请求；每个请求按 <strong>中间件 → 路由匹配 → 处理函数 → 写响应</strong> 走一遍。</li>
        </ol>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>开发时用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet watch run</code> 启动，改完代码保存自动热重启；加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">--urls http://localhost:5000</code> 可固定端口（默认模板会同时监听随机 HTTPS 端口）。如果本机没配开发证书，创建项目时加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">--no-https</code> 省去证书警告。也可以用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet run --launch-profile http</code> 指定启动配置。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>参数绑定一旦失败（例如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">/add?a=abc&amp;b=4</code> 中 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">a</code> 转不成 int），Minimal API 会返回 <strong>400 Bad Request</strong>，响应体是空的——不会抛出异常，也不会进你的处理函数。排查这类「明明写了日志却没进方法」的问题，先看状态码。缺少非可空参数（如不传 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">a</code>）同样是 400；需要可选参数就写可空类型或给默认值，例如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">int page = 1</code>。</p>
        </aside>
      </section>

      <!-- 3. Controller 风格 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Controller 风格：路由与特性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          项目变大后，把每个资源的路由放进单独类更清晰，这就是 <strong>Controller 风格</strong>（也是经典 MVC 风格）。核心是三个特性：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[ApiController]</code>（开启 API 行为：自动模型校验、自动推断绑定来源、400 自动返回 ProblemDetails）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Route("api/[controller]")]</code>（类级路由前缀，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[controller]</code> 会去掉类名的 Controller 后缀并转小写）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[HttpGet] / [HttpPost] / [HttpPut] / [HttpDelete]</code>（方法级动词与子路径）。创建带控制器的模板：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet new webapi -n TodoApi --use-controllers</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="controllerProgram" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="controllerCode" title="Controllers/TodosController.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="controllerOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">模型绑定：数据从哪来</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">来源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">未标注时的推断</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">路由</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[FromRoute]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">/api/todos/1</code></td>
                <td class="px-4 py-2 border border-slate-200">参数名与路由模板同名</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">查询字符串</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[FromQuery]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">?completed=false</code></td>
                <td class="px-4 py-2 border border-slate-200">简单类型（int/string/bool...）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">请求体</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[FromBody]</code></td>
                <td class="px-4 py-2 border border-slate-200">JSON body</td>
                <td class="px-4 py-2 border border-slate-200">复杂类型（class/record）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">表单</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[FromForm]</code></td>
                <td class="px-4 py-2 border border-slate-200">multipart/form-data 上传</td>
                <td class="px-4 py-2 border border-slate-200">需显式标注</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">请求头</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[FromHeader]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">X-Api-Key</code></td>
                <td class="px-4 py-2 border border-slate-200">需显式标注</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          返回类型同理：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IActionResult</code> 只能返回响应对象（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Ok()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NotFound()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreatedAtAction()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BadRequest()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NoContent()</code>）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ActionResult&lt;TodoItem&gt;</code> 既能直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">return todo</code>（自动 200 + JSON），也能返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NotFound()</code>，还能给 Swagger 提供准确的返回类型。异步 action 统一写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;ActionResult&lt;T&gt;&gt;</code>。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Controller 类 ≈ <strong>NestJS Controller</strong>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Controller('todos')</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[Route("api/[controller]")]</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Get(':id')</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[HttpGet("{id:int}")]</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Body() dto</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[FromBody]</code>。C# 的 route constraint <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">{id:int}</code> 类似 Express 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">/todos/:id(\d+)</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          一个 Controller 大致等于 Go Gin 里的一组路由 handler 挂在同一个 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">RouterGroup</code> 下：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">group := r.Group("/api/todos")</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">group.GET("/:id", getTodo)</code>。区别是 Go 需要手动 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">c.Param("id")</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">c.ShouldBindJSON(&amp;req)</code>，C# 由特性声明、框架替你做；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CreatedAtAction</code> 是 Go 里常手写的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">c.Header("Location", ...)</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">c.JSON(201, ...)</code> 的封装版。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Controller 里 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">private static List&lt;TodoItem&gt; Todos</code> 只是演示用的进程内存储——重启清零、多实例不共享、并发写入无锁会丢数据。真实项目请注入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">DbContext</code> 或仓储服务（下一节 EF Core 就会接上），并且 <strong>Controller / Endpoint 里不要写业务逻辑</strong>，只做「收参数 → 调服务 → 转响应」。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[ApiController]</code> 会让无效模型直接返回 400 ProblemDetails，你的 action 根本不会被调用——想自定义校验文案，要么在 action 里手写校验，要么用 FluentValidation。</p>
        </aside>
      </section>

      <!-- 4. 中间件与 DI -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          中间件管线与依赖注入
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>中间件（Middleware）</strong>是包在请求外面的一层层「洋葱」：请求从最外层进、逐层穿过，到达处理函数后，响应再逐层原路返回。每个中间件拿到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpContext</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">next</code>，可以在调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">next</code> 前后做事情（记日志、加响应头、计时、鉴权、异常兜底）。而 <strong>依赖注入</strong>负责把配置、数据库上下文、Service 按需塞进构造函数或端点参数里。
        </p>

        <div class="mb-4">
          <Code language="json" :code="appsettingsJson" title="appsettings.json" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="middlewareCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="middlewareOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">常用内置中间件（顺序非常关键）</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">中间件</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">建议位置</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UseExceptionHandler</code></td>
                <td class="px-4 py-2 border border-slate-200">捕获下游所有异常，输出 ProblemDetails</td>
                <td class="px-4 py-2 border border-slate-200">最外层（第一个）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UseHttpsRedirection</code></td>
                <td class="px-4 py-2 border border-slate-200">HTTP 跳 HTTPS</td>
                <td class="px-4 py-2 border border-slate-200">靠前</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UseStaticFiles</code></td>
                <td class="px-4 py-2 border border-slate-200">提供 wwwroot 静态文件，命中即短路</td>
                <td class="px-4 py-2 border border-slate-200">路由之前</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UseCors</code></td>
                <td class="px-4 py-2 border border-slate-200">跨域响应头 + 预检请求</td>
                <td class="px-4 py-2 border border-slate-200">认证之前、路由之前</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UseAuthentication</code></td>
                <td class="px-4 py-2 border border-slate-200">解析身份（Cookie/JWT）</td>
                <td class="px-4 py-2 border border-slate-200">UseAuthorization 之前</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UseAuthorization</code></td>
                <td class="px-4 py-2 border border-slate-200">检查权限策略</td>
                <td class="px-4 py-2 border border-slate-200">认证之后、端点之前</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MapControllers / MapGet</code></td>
                <td class="px-4 py-2 border border-slate-200">终端端点：匹配到就执行，不再往下走</td>
                <td class="px-4 py-2 border border-slate-200">最后</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">请求穿过管线的流程</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>请求到达 Kestrel，进入第一个中间件；示例里最外层打印 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--&gt; GET /ping</code>，并从 DI 容器解析 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IRequestIdGenerator</code>（单例）生成请求 ID，写入响应头。</li>
          <li>调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await next(ctx)</code>，控制权交给下一层；下一层如果短路（比如静态文件直接写响应、鉴权返回 401），就不会回到更后面的中间件。</li>
          <li>到达终端端点 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/ping</code>：框架自动把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IConfiguration</code> 注入进来（从 DI 容器取），读取 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">App:Name</code>，序列化 JSON 写出响应。</li>
          <li>终端执行完，调用栈回到第一层中间件，此时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await next(ctx)</code> 之后的代码执行：打印 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;-- 200</code>。</li>
          <li>Kestrel 把响应发回客户端。<strong>日志一定是「先 --&gt; 后 &lt;--」成对出现</strong>，中间的耗时就是处理时间——这就是最原始的请求计时器中间件。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>中间件<strong>注册顺序就是执行顺序</strong>，写反了很容易出诡异 bug：把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">UseCors</code> 写在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">UseAuthorization</code> 后面，浏览器预检 OPTIONS 会被 401 拦掉；把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">UseExceptionHandler</code> 写在自定义日志中间件后面，异常就捕获不到外层异常；把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">UseStaticFiles</code> 写在认证后面，静态资源会白白走一遍鉴权。另外 <strong>不要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">app.Run()</code> 之外的方式「忘记 await next」</strong>——那会让请求永远挂起，客户端只能等到超时。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          中间件管线就是 <strong>Koa 的洋葱模型</strong>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">async (ctx, next) =&gt; { /* 前置 */ await next(); /* 后置 */ }</code>，和这里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">app.Use(async (ctx, next) =&gt; ...)</code> 完全同构；Express 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">app.use</code> 则是回调式 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">next()</code>。DI 容器 ≈ Angular 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Injectable()</code> provider 树 / NestJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">providers</code>：构造函数声明需要什么，框架按生命周期（Singleton/Scoped/Transient）给你实例。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里中间件写法是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func logging(next http.Handler) http.Handler { return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { log(r); next.ServeHTTP(w, r) }) }</code>，ASP.NET Core 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">await next(ctx)</code> 就是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">next.ServeHTTP(w, r)</code> 的异步版；Gin 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">r.Use(...)</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">c.Next()</code> 同理。DI 对应 Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">main.go</code> 手工组装 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">repo := NewRepo(db); svc := NewService(repo); h := NewHandler(svc)</code>——ASP.NET Core 把这段组装搬进了容器，还多了 Scoped（一次请求一个实例，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">DbContext</code> 就靠它）。
          </p>
        </aside>
      </section>

      <!-- 5. 统一响应、错误处理与 Swagger -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          统一响应、错误处理与 Swagger
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个合格的 API 要回答两个问题：<strong>成功时长什么样？失败时长什么样？</strong> 常见两种流派：① 业务信封 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ code, message, data }</code>（本项目后端就是这种，前端好判断 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">code === 0</code>）；② 纯 REST：HTTP 状态码 + <strong>ProblemDetails（RFC 7807）</strong>。实际项目常常混用：<strong>成功/业务错误走信封，参数校验与未处理异常走 ProblemDetails</strong>，并保证任何异常都不会把堆栈泄漏给客户端。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          ProblemDetails 是标准 JSON 结构：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">type</code>（问题文档 URL）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">title</code>（简短标题）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">status</code>（HTTP 状态码）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">detail</code>（详细说明，可选）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errors</code>（校验错误字典，可选）。注册 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddProblemDetails()</code> 后，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UseExceptionHandler()</code> 和模型校验失败都会自动输出它。下面的示例展示「业务异常 + 全局异常中间件」：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="errorOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">Swagger / OpenAPI 简介</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>OpenAPI</strong> 是描述 HTTP API 的标准 JSON/YAML 文档（路径、参数、请求体 schema、响应码）；<strong>Swagger UI</strong> 是读取它并渲染出可交互文档页的界面。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>ASP.NET Core 里最常用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Swashbuckle.AspNetCore</code>：注册 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddEndpointsApiExplorer()</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddSwaggerGen()</code>，管线里加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UseSwagger()</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UseSwaggerUI()</code>，然后访问 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/swagger</code> 即可在线「Try it out」发请求，前端也能直接拿 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/swagger/v1/swagger.json</code> 生成 TS 客户端。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>.NET 9+ 新模板改用内置的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.AspNetCore.OpenApi</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddOpenApi()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MapOpenApi()</code>，文档 JSON 在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/openapi/v1.json</code>），UI 常用 Scalar 或 Swashbuckle 接管。两者二选一即可，不要重复注册。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>错误响应做到「三层收敛」——① 参数校验失败由框架统一返回 400 ProblemDetails（带字段级 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">errors</code>）；② 可预期的业务错误（不存在、无权限、库存不足）抛自定义 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ApiException</code>，由全局中间件映射到对应状态码和业务 code；③ 未知异常一律 500 + 通用文案，<strong>详细堆栈只写日志</strong>。生产环境不要开启 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">UseDeveloperExceptionPage()</code>（或只在 Development 环境用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">app.Environment.IsDevelopment()</code> 判断）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要在每个 action 里写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">try { ... } catch { return StatusCode(500, ex.ToString()); }</code>——既重复又泄漏堆栈，还会吞掉 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>（客户端主动断开连接时的正常取消）。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">UseSwagger()</code> 不要无条件暴露到生产环境，至少用环境判断包起来，避免把内部接口和字段暴露给外部。</p>
        </aside>
      </section>

      <!-- 6. 实战：任务清单 CRUD API -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战：任务清单 CRUD API
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面所有知识点串起来：<strong>DI 注册存储服务、全局异常处理、Swagger、路由分组、分页查询、创建/查询/完成/删除、统一响应信封 + 校验 ProblemDetails</strong>。数据先用内存实现（下一节换成 EF Core 落库），整个项目只需要一个文件就能跑：
        </p>

        <div class="mb-4">
          <Code language="bash" :code="crudSetup" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="crudCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="crudOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          对照 Go 的写法：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ITodoStore</code> 对应 Go 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">type TodoStore interface</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">builder.Services.AddSingleton&lt;ITodoStore, InMemoryTodoStore&gt;()</code> 对应 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var store TodoStore = &amp;InMemoryTodoStore{}</code>；区别在于 Go 的 handler 得闭包捕获 store（或挂在 struct 上），C# 直接把接口写进处理函数参数，框架自动从容器解析。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MapGroup("/api/todos")</code> 对应 Gin 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">r.Group("/api/todos")</code>。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          Minimal API 像便利店的开放式柜台——想卖什么直接把货摆上台（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">app.MapGet</code>），开业快、动线短；Controller 像正式餐厅——前厅（Controller）只负责迎客点单，后厨（Service）做菜，菜单（特性和路由）标准化。小工具、20 个以内端点选 Minimal API；多人协作、复杂鉴权/过滤器、上百端点选 Controller，两者还能在同一个项目里混用。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这份 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Program.cs</code> 与 Go 项目里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">main.go + router.go + store.go + dto.go</code> 一一对应，只是 C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">record</code> 一次声明 DTO（≈ Go struct + json tag），用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Results.Ok / Results.Json</code> 替代 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">c.JSON(200, gin.H{...})</code>。性能上 Go 的 Gin 路由和更低的内存占用通常占优，但 ASP.NET Core 的吞吐也属于第一梯队，开发期省下的胶水代码是实打实的。
          </p>
        </aside>
      </section>

      <!-- 7. 常见错误与最佳实践 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些是第一次写 ASP.NET Core 最常踩的坑，以及对应的推荐写法：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="mistakesCode" title="常见错误 / 推荐写法" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Wait()</code> 同步等待异步方法</strong>：在高并发下会阻塞线程池线程，严重时线程饥饿导致整个服务卡死（类似 Go 里在 handler 里同步阻塞却不设超时）。原则是 <strong>async 一路到底</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 到最外层端点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>校验失败不会进 action</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[ApiController]</code> + DataAnnotations 的模型校验在校验阶段就短路返回 400 了。别在 action 里写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if (!ModelState.IsValid)</code> 再期待它执行（除非你关了自动校验）；Minimal API 默认不自动跑 DataAnnotations，需要手写校验或接 FluentValidation。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code> 里把服务声明成 Singleton 却依赖 Scoped 服务</strong>：启动或首次解析时会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Cannot consume scoped service from singleton</code>。生命周期规则：Singleton（全局一个，配置/缓存）、Scoped（每请求一个，DbContext/仓储）、Transient（每次解析一个新实例，轻量无状态工具）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Swagger 里看不到新端点</strong>：检查是否注册了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddEndpointsApiExplorer()</code>（Minimal API 必需）以及是否在 Development 环境下调用了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UseSwaggerUI()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Minimal API 的复杂参数默认只从 Body 绑定，简单类型默认只从 Query/Route 绑定</strong>：如果想把整个查询参数绑定成一个 DTO，加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[AsParameters]</code>；想要 body 则显式 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[FromBody]</code>，避免出现「传了 JSON 却一直 400」。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Results.ValidationProblem</code> 返回的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">{ errors: { title: ["..."] } }</code> 就像 Zod / React Hook Form 的字段级错误结构，前端可以直接把 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">errors.title[0]</code> 显示在输入框下方；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">CreatedAtAction</code> 写入的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Location</code> 响应头，前端可以拿它立刻请求刚创建的资源。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查请求问题三板斧：① <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet run</code> 终端默认会打印请求日志（<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Microsoft.AspNetCore</code> 分类下的 Information 级别），能看到路由匹配和状态码；② 用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">/swagger</code> 的 Try it out 看实际发出的请求体；③ 把 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.Development.json</code> 里 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Logging:LogLevel:Default</code> 调成 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Debug</code> 看模型绑定细节。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>落一份项目骨架约定：① 目录按 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Endpoints/Controllers → Services → Repositories(DbContext)</code> 分层，端点只做参数校验与映射；② 请求/响应全部用独立的 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">record</code> DTO，不要直接把数据库实体暴露给外部；③ 所有配置走 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.json</code> + 环境变量覆盖（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ConnectionStrings__Default</code>），密钥不进仓库；④ 端点一律 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">async</code> 且接受 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>；⑤ 异常处理、日志、Swagger 在 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Program.cs</code> 里统一配好，业务代码不写 try/catch 兜底。
          </p>
        </aside>
      </section>

      <!-- 8. 小结 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两种风格</strong>：Minimal API 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">app.MapGet/MapPost</code> 直接挂处理函数；Controller 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[ApiController] + [Route] + [HttpGet]</code> 按类组织，返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IActionResult</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ActionResult&lt;T&gt;</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模型绑定</strong>：路由参数、查询字符串、JSON Body 自动绑定，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[FromRoute]/[FromQuery]/[FromBody]</code> 显式指定来源；绑定失败自动 400。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>中间件</strong>：洋葱模型，注册顺序 = 执行顺序，请求「从上往下进、从下往算出」；异常处理放最外层，CORS 在认证之前，鉴权在端点之前。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>依赖注入</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">builder.Services.AddSingleton/AddScoped/AddTransient</code> 注册，构造函数或端点参数自动注入；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IConfiguration</code> 读取 appsettings 与环境变量。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>错误与文档</strong>：ProblemDetails 统一错误格式，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UseExceptionHandler</code> 兜底未知异常；Swagger/OpenAPI 自动生成可交互接口文档。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对照 Go</strong>：路由 ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http.ServeMux</code>/Gin；中间件 ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http.Handler</code> 包装；DI ≈ main.go 手动组装容器化。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节我们给这个任务清单 API 接上真正的数据库：用 <strong>Entity Framework Core</strong> 把内存 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InMemoryTodoStore</code> 换成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbContext</code>，让数据能持久化、能迁移、能写复杂查询。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-7-4-di-ioc'" text="← 上一节：依赖注入与 IoC 容器" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-7-6-ef-core'" text="下一节：Entity Framework Core 与数据库 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么是 ASP.NET Core" },
  { id: "sec-2", name: "创建项目与 Minimal API" },
  { id: "sec-3", name: "Controller 风格：路由与特性" },
  { id: "sec-4", name: "中间件管线与依赖注入" },
  { id: "sec-5", name: "统一响应与错误处理" },
  { id: "sec-6", name: "实战：任务清单 CRUD API" },
  { id: "sec-7", name: "常见错误与最佳实践" },
  { id: "sec-8", name: "小结" },
]

const minimalCode = `var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello, ASP.NET Core!");

// 路由参数：{name} 自动绑定到同名参数
app.MapGet("/hello/{name}", (string name) => $"你好，{name}！");

// 查询参数：int a / int b 自动从 ?a=1&b=2 绑定
app.MapGet("/add", (int a, int b) => new { a, b, sum = a + b });

// POST + JSON 请求体：复杂类型默认从 Body 反序列化
app.MapPost("/echo", (EchoRequest req) => Results.Ok(new { received = req.Message }));

app.Run();

record EchoRequest(string Message);`

const minimalOutput = `$ dotnet new webapi -n HelloApi --no-https -o HelloApi
$ cd HelloApi
$ dotnet run --urls http://localhost:5000
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5000
# 先把 Program.cs 替换为左侧代码

$ curl http://localhost:5000/hello/CSharp
你好，CSharp！

$ curl "http://localhost:5000/add?a=3&b=4"
{"a":3,"b":4,"sum":7}

$ curl -X POST http://localhost:5000/echo -H "Content-Type: application/json" -d '{"message":"ping"}'
{"received":"ping"}

# 参数绑定失败：自动 400，处理函数不会执行
$ curl -i "http://localhost:5000/add?a=abc&b=4"
HTTP/1.1 400 Bad Request`

const controllerProgram = `var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();            // 扫描并注册所有 Controller
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.MapControllers();                         // 把 Controller 里的特性路由挂到管线

app.Run();`

const controllerCode = `using Microsoft.AspNetCore.Mvc;

namespace TodoApi.Controllers;

public record CreateTodoRequest(string Title);
public record UpdateTodoRequest(string? Title, bool? Completed);
public record TodoItem(int Id, string Title, bool Completed);

[ApiController]                          // 自动模型校验 + 自动推断绑定来源
[Route("api/[controller]")]              // → /api/todos
public class TodosController : ControllerBase
{
    private static readonly List<TodoItem> Todos = new();
    private static int _nextId = 1;

    [HttpGet]
    public ActionResult<IEnumerable<TodoItem>> GetAll([FromQuery] bool? completed = null)
    {
        IEnumerable<TodoItem> result = Todos;
        if (completed is not null)
            result = result.Where(t => t.Completed == completed.Value);
        return Ok(result.ToList());
    }

    [HttpGet("{id:int}")]                // 路由约束：id 必须是整数
    public ActionResult<TodoItem> GetById(int id)
    {
        var todo = Todos.FirstOrDefault(t => t.Id == id);
        if (todo is null) return NotFound(new { message = $"任务 {id} 不存在" });
        return Ok(todo);
    }

    [HttpPost]
    public ActionResult<TodoItem> Create([FromBody] CreateTodoRequest request)
    {
        if (string.IsNullOrWhiteSpace(request.Title))
            return BadRequest(new { message = "标题不能为空" });

        var todo = new TodoItem(_nextId++, request.Title.Trim(), false);
        Todos.Add(todo);
        return CreatedAtAction(nameof(GetById), new { id = todo.Id }, todo);
    }

    [HttpPut("{id:int}")]
    public ActionResult<TodoItem> Update(int id, [FromBody] UpdateTodoRequest request)
    {
        var index = Todos.FindIndex(t => t.Id == id);
        if (index < 0) return NotFound(new { message = $"任务 {id} 不存在" });

        var old = Todos[index];
        var updated = old with
        {
            Title = request.Title ?? old.Title,
            Completed = request.Completed ?? old.Completed
        };
        Todos[index] = updated;
        return Ok(updated);
    }

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id)
    {
        var removed = Todos.RemoveAll(t => t.Id == id);
        if (removed == 0) return NotFound(new { message = $"任务 {id} 不存在" });
        return NoContent();
    }
}`

const controllerOutput = `$ dotnet new webapi -n TodoApi --use-controllers -o TodoApi
$ cd TodoApi
$ dotnet run --urls http://localhost:5000

$ curl http://localhost:5000/api/todos
[]

$ curl -X POST http://localhost:5000/api/todos -H "Content-Type: application/json" -d '{"title":"学习 Controller"}'
{"id":1,"title":"学习 Controller","completed":false}

$ curl "http://localhost:5000/api/todos?completed=false"
[{"id":1,"title":"学习 Controller","completed":false}]

$ curl -X PUT http://localhost:5000/api/todos/1 -H "Content-Type: application/json" -d '{"completed":true}'
{"id":1,"title":"学习 Controller","completed":true}

$ curl -X DELETE -i http://localhost:5000/api/todos/1
HTTP/1.1 204 No Content`

const appsettingsJson = `{
  "Logging": {
    "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" }
  },
  "AllowedHosts": "*",
  "App": {
    "Name": "StudyApi",
    "MaxPageSize": 50
  }
}`

const middlewareCode = `var builder = WebApplication.CreateBuilder(args);

// 依赖注入：接口 → 实现，默认 Singleton（整个进程一个实例）
builder.Services.AddSingleton<IRequestIdGenerator, GuidRequestIdGenerator>();

var app = builder.Build();

// 自定义中间件：请求进来记 -->，响应回去记 <--
app.Use(async (ctx, next) =>
{
    var id = ctx.RequestServices.GetRequiredService<IRequestIdGenerator>().NewId();
    ctx.Response.Headers["X-Request-Id"] = id;
    Console.WriteLine($"[{id}] --> {ctx.Request.Method} {ctx.Request.Path}");

    await next(ctx);   // 交给下一个中间件 / 终端端点

    Console.WriteLine($"[{id}] <-- {ctx.Response.StatusCode}");
});

app.MapGet("/ping", (IConfiguration config) => new
{
    app = config["App:Name"],          // 读取 appsettings.json 的 App:Name
    pong = true,
    time = DateTimeOffset.UtcNow
});

app.Run();

interface IRequestIdGenerator
{
    string NewId();
}

class GuidRequestIdGenerator : IRequestIdGenerator
{
    public string NewId() => Guid.NewGuid().ToString("N")[..8];
}`

const middlewareOutput = `$ dotnet run --urls http://localhost:5000

# 终端日志（请求进入时打印 -->，结束时打印 <--）
[7f3a9c21] --> GET /ping
[7f3a9c21] <-- 200

$ curl -i http://localhost:5000/ping
HTTP/1.1 200 OK
X-Request-Id: 7f3a9c21
Content-Type: application/json; charset=utf-8

{"app":"StudyApi","pong":true,"time":"2026-12-15T08:00:00+00:00"}`

const errorCode = `using Microsoft.AspNetCore.Diagnostics;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();          // 启用 RFC 7807 标准错误体

var app = builder.Build();

// 全局异常中间件：业务代码只管 throw，统一在这里转成 ProblemDetails
app.UseExceptionHandler(errApp =>
{
    errApp.Run(async ctx =>
    {
        var feature = ctx.Features.Get<IExceptionHandlerFeature>();
        var (status, title) = feature?.Error switch
        {
            ApiException ex => (ex.StatusCode, ex.Message),
            _ => (StatusCodes.Status500InternalServerError, "服务器内部错误")
        };
        await Results.Problem(title: title, statusCode: status).ExecuteAsync(ctx);
    });
});

app.MapGet("/orders/{id:int}", (int id) =>
{
    if (id <= 0) throw new ApiException(400, "订单号必须大于 0");
    if (id == 999) throw new ApiException(404, $"订单 {id} 不存在");
    return Results.Ok(new { code = 0, message = "ok", data = new { id, amount = 99.5m } });
});

app.Run();

public class ApiException : Exception
{
    public int StatusCode { get; }
    public ApiException(int statusCode, string message) : base(message) => StatusCode = statusCode;
}`

const errorOutput = `$ dotnet run --urls http://localhost:5000

$ curl -i http://localhost:5000/orders/999
HTTP/1.1 404 Not Found
Content-Type: application/problem+json; charset=utf-8
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.1","title":"订单 999 不存在","status":404}

$ curl -i http://localhost:5000/orders/0
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json; charset=utf-8
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.1","title":"订单号必须大于 0","status":400}

# 未预期异常（如 NullReferenceException）→ 500 + 通用标题，堆栈只进日志
{"type":"https://tools.ietf.org/html/rfc9110#section-15.6.1","title":"服务器内部错误","status":500}`

const crudSetup = `$ dotnet new webapi -n TodoApi --no-https -o TodoApi
$ cd TodoApi
$ dotnet add package Swashbuckle.AspNetCore   # .NET 8 模板已自带，可跳过
$ dotnet run --urls http://localhost:5000
# 浏览器打开 http://localhost:5000/swagger 在线调试`

const crudCode = `using Microsoft.AspNetCore.Diagnostics;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton<ITodoStore, InMemoryTodoStore>();
builder.Services.AddProblemDetails();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// 1. 全局异常兜底（最外层）
app.UseExceptionHandler(errApp =>
{
    errApp.Run(async ctx =>
    {
        var feature = ctx.Features.Get<IExceptionHandlerFeature>();
        var (status, title) = feature?.Error switch
        {
            TodoException ex => (ex.StatusCode, ex.Message),
            _ => (500, "服务器内部错误")
        };
        await Results.Problem(title: title, statusCode: status).ExecuteAsync(ctx);
    });
});

// 2. Swagger（生产环境应按环境变量判断是否开启）
app.UseSwagger();
app.UseSwaggerUI();

// 3. 路由分组：/api/todos
var group = app.MapGroup("/api/todos");

group.MapGet("/", (ITodoStore store, int page = 1, int size = 10) =>
{
    page = Math.Max(1, page);
    size = Math.Clamp(size, 1, 50);
    var items = store.GetAll().Skip((page - 1) * size).Take(size).ToList();
    return Results.Ok(ApiResponse<List<TodoItem>>.Ok(items));
});

group.MapGet("/{id:int}", (int id, ITodoStore store) =>
{
    var todo = store.Get(id);
    if (todo is null)
        return Results.Json(ApiResponse<TodoItem>.Fail(404, $"任务 {id} 不存在"), statusCode: 404);
    return Results.Ok(ApiResponse<TodoItem>.Ok(todo));
});

group.MapPost("/", (CreateTodoRequest req, ITodoStore store) =>
{
    if (string.IsNullOrWhiteSpace(req.Title))
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["title"] = new[] { "标题不能为空" }
        });
    }
    var created = store.Add(req.Title.Trim());
    return Results.Created($"/api/todos/{created.Id}", ApiResponse<TodoItem>.Ok(created));
});

group.MapPost("/{id:int}/complete", (int id, ITodoStore store) =>
{
    var todo = store.Complete(id);
    if (todo is null)
        return Results.Json(ApiResponse<TodoItem>.Fail(404, $"任务 {id} 不存在"), statusCode: 404);
    return Results.Ok(ApiResponse<TodoItem>.Ok(todo));
});

group.MapDelete("/{id:int}", (int id, ITodoStore store) =>
{
    if (!store.Remove(id))
        return Results.Json(ApiResponse<object?>.Fail(404, $"任务 {id} 不存在"), statusCode: 404);
    return Results.NoContent();
});

app.Run();

// ---------- 模型 / DTO ----------

record TodoItem(int Id, string Title, bool Completed);
record CreateTodoRequest(string Title);

record ApiResponse<T>(int Code, string Message, T? Data)
{
    public static ApiResponse<T> Ok(T data) => new(0, "ok", data);
    public static ApiResponse<T> Fail(int code, string message) => new(code, message, default);
}

class TodoException : Exception
{
    public int StatusCode { get; }
    public TodoException(int statusCode, string message) : base(message) => StatusCode = statusCode;
}

// ---------- 服务接口与内存实现（下一节换成 EF Core） ----------

interface ITodoStore
{
    IEnumerable<TodoItem> GetAll();
    TodoItem? Get(int id);
    TodoItem Add(string title);
    TodoItem? Complete(int id);
    bool Remove(int id);
}

class InMemoryTodoStore : ITodoStore
{
    private readonly List<TodoItem> _items = new();
    private int _nextId = 1;

    public IEnumerable<TodoItem> GetAll() => _items.OrderBy(t => t.Id);
    public TodoItem? Get(int id) => _items.FirstOrDefault(t => t.Id == id);

    public TodoItem Add(string title)
    {
        var todo = new TodoItem(_nextId++, title, false);
        _items.Add(todo);
        return todo;
    }

    public TodoItem? Complete(int id)
    {
        var index = _items.FindIndex(t => t.Id == id);
        if (index < 0) return null;
        _items[index] = _items[index] with { Completed = true };
        return _items[index];
    }

    public bool Remove(int id) => _items.RemoveAll(t => t.Id == id) > 0;
}`

const crudOutput = `$ dotnet run --urls http://localhost:5000

# 创建任务
$ curl -s -X POST http://localhost:5000/api/todos -H "Content-Type: application/json" -d '{"title":"写完 ASP.NET Core 文档"}'
{"code":0,"message":"ok","data":{"id":1,"title":"写完 ASP.NET Core 文档","completed":false}}

# 标记完成
$ curl -s -X POST http://localhost:5000/api/todos/1/complete
{"code":0,"message":"ok","data":{"id":1,"title":"写完 ASP.NET Core 文档","completed":true}}

# 分页查询
$ curl -s "http://localhost:5000/api/todos?page=1&size=10"
{"code":0,"message":"ok","data":[{"id":1,"title":"写完 ASP.NET Core 文档","completed":true}]}

# 业务错误：统一信封 + 404 状态码
$ curl -s -i http://localhost:5000/api/todos/99
HTTP/1.1 404 Not Found
{"code":404,"message":"任务 99 不存在","data":null}

# 参数校验错误：ProblemDetails + 400 状态码
$ curl -s -X POST http://localhost:5000/api/todos -H "Content-Type: application/json" -d '{"title":"   "}'
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.1","title":"One or more validation errors occurred.","status":400,"errors":{"title":["标题不能为空"]}}`

const mistakesCode = `// ❌ 错误 1：在异步端点里用 .Result 同步阻塞（线程池线程被占住，高并发会线程饥饿）
[HttpGet]
public TodoItem Get() => _repo.GetAllAsync().Result;

// ✅ 正确：async 一路到底，返回 Task<ActionResult<T>>
[HttpGet("{id:int}")]
public async Task<ActionResult<TodoItem>> GetByIdAsync(int id, CancellationToken ct)
{
    var todo = await _repo.FindAsync(id, ct);
    if (todo is null) return NotFound();
    return Ok(todo);
}

// ❌ 错误 2：内存存储无并发保护 + 全局 static 状态
// private static readonly List<TodoItem> Todos = new();

// ✅ 正确：通过构造函数注入 Scoped 的 DbContext / 仓储
// public class TodosController : ControllerBase
// {
//     private readonly AppDbContext _db;
//     public TodosController(AppDbContext db) => _db = db;
// }

// ❌ 错误 3：管线顺序反了——异常处理器放在日志中间件后面，外层异常抓不到
// app.Use(async (ctx, next) => { try { await next(ctx); } finally { Log(ctx); } });
// app.UseExceptionHandler();

// ✅ 正确：异常处理器放最外层，日志/CORS 等在内层，端点最后
// app.UseExceptionHandler();
// app.Use(async (ctx, next) => { Log(ctx); await next(ctx); });
// app.MapControllers();

// ❌ 错误 4：把实体直接返回给前端，泄露内部字段
// return Ok(userEntity);

// ✅ 正确：返回 DTO（放在 Controller action 里）
// return Ok(new UserDto(user.Id, user.Name));`

// 说明：mistakesCode 中的 ❌ 片段仅用于对比展示，实际项目请采用 ✅ 写法
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🗄️ Entity Framework Core 与数据库</h1>
          <p class="text-sm text-slate-500 mt-1">DbContext · DbSet · Code First · 迁移 Migrations · LINQ 翻译 · Include 关系 · 事务 · AsNoTracking · 性能调优</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第6节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么用 EF Core -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么用 EF Core
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们写的任务清单 API 数据存在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;TodoItem&gt;</code> 里，进程一退出就没了；而且多实例部署时每台机器各存各的。真实后端必须把数据落到数据库。
          <strong>Entity Framework Core（EF Core）</strong> 是 .NET 官方的 ORM（对象关系映射）：你用 C# 类描述表结构、用 LINQ 描述查询、用普通对象属性赋值描述更新，EF Core 负责生成 SQL、执行、把结果集映射回对象、跟踪变化并批量提交。
          它支持 SQL Server、PostgreSQL、SQLite、MySQL、Oracle 等，通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.EntityFrameworkCore.Sqlite</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Npgsql</code> 这类不同 Provider 包接入。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="installCmds" title="📟 Terminal：安装 EF Core 与 CLI 工具" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">EF Core</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go GORM</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 原生 database/sql</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">模型映射</td>
                <td class="px-4 py-2 border border-slate-200">C# 实体类（属性或 Fluent API 配置）</td>
                <td class="px-4 py-2 border border-slate-200">struct + gorm tag</td>
                <td class="px-4 py-2 border border-slate-200">手写 Scan 到 struct</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">会话 / 连接</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DbContext</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">DbSet&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">*gorm.DB</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">*sql.DB</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">*sql.Tx</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">查询</td>
                <td class="px-4 py-2 border border-slate-200">LINQ（<code class="bg-slate-100 px-1 rounded text-xs font-mono">Where/OrderBy/Select</code>）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">db.Where(...).Find(...)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Query</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">Scan</code> 手写 SQL</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">写入</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Add / SaveChangesAsync</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Create / Save / Updates</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Exec</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">表结构演进</td>
                <td class="px-4 py-2 border border-slate-200">Migrations（版本化代码 + 历史表）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AutoMigrate</code></td>
                <td class="px-4 py-2 border border-slate-200">手写 SQL + migrate 工具</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">关联加载</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Include / ThenInclude</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Preload / Joins</code></td>
                <td class="px-4 py-2 border border-slate-200">手写 JOIN 或 N+1 查询</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">变更跟踪</td>
                <td class="px-4 py-2 border border-slate-200">默认跟踪实体，<code class="bg-slate-100 px-1 rounded text-xs font-mono">AsNoTracking</code> 关闭</td>
                <td class="px-4 py-2 border border-slate-200">无（直接改 struct 再 Save）</td>
                <td class="px-4 py-2 border border-slate-200">无</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">事务</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">BeginTransactionAsync</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">db.Transaction(func)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">db.Begin()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">SQL 日志</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">LogTo(...)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">db.Debug()</code> / Logger</td>
                <td class="px-4 py-2 border border-slate-200">自己包一层 driver</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          原生 SQL 像自己买菜下厨——火候、刀工、摆盘全由你掌控，但每道菜都要从头写步骤；EF Core 像请了个懂你口味的私厨：你只说「来一份不辣的、加了香菜的文章列表」（LINQ），私厨自动列采购清单、做菜（生成并执行 SQL）、端上桌（映射对象）。<strong>Change Tracker</strong> 就像记账本：你只负责在草稿上改字（改对象属性），最后说一声「保存」（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">SaveChanges</code>），它对比原稿和现稿，只把你改过的菜重新做（只 UPDATE 变动的列）。<strong>迁移</strong>则是厨房改造图纸的版本记录，每次改结构都留一份档案，随时能回放或在新厨房复刻。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          如果你用过 <strong>Prisma / TypeORM / Drizzle</strong>，概念几乎一一对应：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">DbContext</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">PrismaClient</code> 实例；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">db.Users</code>（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">DbSet&lt;User&gt;</code>）≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">prisma.user</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">.Where(u =&gt; ...).Include(u =&gt; u.Posts)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">where: { ... }, include: { posts: true }</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">dotnet ef migrations add</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">prisma migrate dev</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">SaveChangesAsync</code> ≈ 把一批操作合并进一个事务提交。区别是 C# 的 LINQ 是<strong>编译期类型安全</strong>的表达式树，写错字段名直接编译报错。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          EF Core 最常见的对照是 <strong>GORM</strong>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">DbContext</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">*gorm.DB</code>，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">DbSet&lt;User&gt;</code> ≈ 表级查询游标（GORM 里是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db.Model(&amp;User{})</code>），<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Include</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Preload</code>，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">AsNoTracking</code> 对应 GORM 没有「跟踪」概念（它查完就不管了，改完要显式 Save）。最大的差别是<strong>迁移策略</strong>：GORM 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">AutoMigrate</code> 适合开发期自动补列，而 EF Core 的迁移是<strong>代码文件 + 快照 + 版本历史表</strong>，能审阅每一版 DDL、能生成 SQL 脚本交给 DBA，生产变更更可控。如果你偏爱手写 SQL，.NET 里也有 Dapper（≈ Go 的 sqlx / 原生 database/sql + Scan），EF Core 和 Dapper 可共存。
          </p>
        </aside>
      </section>

      <!-- 2. DbContext 与 DbSet -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          DbContext 与 DbSet：第一个可运行示例
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          EF Core 只有两个核心概念：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbContext</code></strong>：一次数据库会话。它持有连接配置、<strong>变更跟踪器（Change Tracker）</strong>、模型元数据，负责 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SaveChangesAsync()</code> 和事务。继承它并暴露 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbSet&lt;T&gt;</code> 属性就是你的数据库上下文。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbSet&lt;T&gt;</code></strong>：一张表的可查询集合。它实现了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IQueryable&lt;T&gt;</code>，既能链式写 LINQ，也有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add / Remove / FindAsync</code> 等写入和查找方法。属性名就是表名（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Users</code> → 表 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Users</code>），但真正的表结构由 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OnModelCreating</code> / 约定共同决定。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>没有显式配置时，EF Core 按<strong>约定</strong>推断：名为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Id</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{类名}Id</code> 的属性 → 自增主键；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code> → nvarchar/text；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;Post&gt;</code> 导航属性 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Post.UserId</code> → 一对多外键。先用约定跑通，再按需覆盖。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="helloCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="helloOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">首次运行执行流程</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbContextOptionsBuilder</code> 指定 Provider（SQLite）和连接字符串，产出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbContextOptions</code>。</li>
          <li>new 出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AppDbContext</code> 时，EF 构建模型（实体 → 表、属性 → 列、关系 → 外键）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EnsureCreatedAsync()</code>：第一次运行时数据库文件不存在，EF 按模型直接建表（<strong>只适合教学/测试，生产用迁移</strong>，后面会讲原因）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">db.Users.AnyAsync()</code>：生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SELECT EXISTS(...)</code> 查询是否已有数据。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddRange</code> 把对象挂到 Change Tracker（状态 Added）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SaveChangesAsync()</code> 生成 INSERT，执行后把数据库生成的自增 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Id</code> 回填到对象上。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">db.Users.OrderBy(...).ToListAsync()</code>：拼 SQL → 执行 → 实体化对象 → 返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;User&gt;</code>。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">EnsureCreatedAsync()</code> 和迁移（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">MigrateAsync()</code>）<strong>不能混用</strong>：先 EnsureCreated 建了库、再 add migration 会让迁移历史表 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">__EFMigrationsHistory</code> 缺失，后续 update 直接报「表已存在」。二选一：教学 Demo 用 EnsureCreated，正式项目从一开始就用 Migrations。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">DbContext</code> <strong>不是线程安全的</strong>，不要在多个并行 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task</code> 里共用同一个实例；在 ASP.NET Core 里它是 Scoped（每请求一个），正好安全。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Provider 换了只改一行：SQLite 用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">UseSqlite("Data Source=app.db")</code>，PostgreSQL 装 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Npgsql.EntityFrameworkCore.PostgreSQL</code> 后写 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">UseNpgsql(...)</code>，SQL Server 用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">UseSqlServer(...)</code>。学习阶段用 SQLite 最省事——零安装、单文件、可直接删除重来；注意不同 Provider 的 SQL 方言、大小写敏感和并发模型有差异（SQLite 写是库级锁），上线前换目标库做一次真实测试。</p>
        </aside>
      </section>

      <!-- 3. Code First 模型 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Code First：数据注解、Fluent API 与关系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          EF Core 的主流写法是 <strong>Code First</strong>：先把 C# 模型写出来，再由它生成/迁移数据库结构（反向的 Database First 是从已有库生成类，较少用）。配置模型有两种方式：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">配置方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">约定</td>
                <td class="px-4 py-2 border border-slate-200">不写任何配置，按命名规则推断</td>
                <td class="px-4 py-2 border border-slate-200">简单字段（Id、string、外键）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">数据注解</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Key] [Required] [MaxLength] [Column] [Table] [NotMapped] [Index]</code></td>
                <td class="px-4 py-2 border border-slate-200">属性级、简单的校验与列长度</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Fluent API</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">OnModelCreating</code> 里的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">modelBuilder.Entity&lt;T&gt;()</code></td>
                <td class="px-4 py-2 border border-slate-200">关系、唯一索引、级联删除、复合键、中间表；<strong>优先级更高</strong>，且不污染实体类</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="modelCode" title="Models.cs（实体 + BlogDbContext）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这份模型描述了三张业务表 + 一张自动生成的中间表：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一对多（User → Posts）</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">User.Posts</code>（集合导航）+ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Post.UserId</code>（外键）+ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Post.User</code>（引用导航）。Fluent API 里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HasOne(...).WithMany(...).HasForeignKey(...)</code> 明确指定外键和级联删除。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多对多（Post ↔ Tags）</strong>：两边都放 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 导航属性，EF Core 自动创建中间表（默认名 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PostTag</code>，这里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UsingEntity</code> 改成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PostTags</code>）。需要携带额外字段（如创建时间）时，再显式建一个中间实体。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可空引用类型</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public User User { get; set; } = null!;</code> 告诉编译器「外键一定存在，别报 CS8618」。注意这与「数据库列可空」是两回事；想表达数据库可空就用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int?</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string?</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>表名默认 = <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbSet</code> 属性名（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Users / Posts / Tags</code>）；改表名用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Table("t_user")]</code> 或 Fluent API 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToTable(...)</code>。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          数据注解 ≈ TypeORM 实体上的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Column({ length: 100, unique: true })</code>，Fluent API ≈ Prisma schema 或 Knex/Drizzle 里集中写的关系定义；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[Required]</code> 与前端表单校验规则（zod 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">z.string().min(1).max(50)</code>）思路一致，不过 EF 的注解主要管数据库结构与模型校验，API 请求校验还要配合上一节的模型绑定/ProblemDetails。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          GORM 里对应写法是 struct 标签：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">gorm:"primaryKey;size:100;uniqueIndex"</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Posts []Post</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">UserID uint</code>，以及 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db.SetupJoinTable(...)</code> 配多对多。区别是 Go 没有「方法配置 + 声明式配置并存」的双轨，GORM 主要靠 tag + 钩子；EF Core 的 Fluent API 可以集中管理全部约束（尤其关系、索引、级联删除），在大型项目里更容易保持实体类干净。
          </p>
        </aside>
      </section>

      <!-- 4. 迁移 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          迁移 Migrations 与 ASP.NET Core 集成
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>迁移（Migration）</strong>是 EF Core 对「数据库结构变更」的版本管理：每次你改了实体模型，就生成一个迁移文件（包含升级 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Up</code> 和回滚 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Down</code> 的 C# 代码），提交到 Git；部署时执行迁移，EF 会对照数据库里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">__EFMigrationsHistory</code> 表只执行没跑过的那些。它本质上就是「数据库的 Git」。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="migrationCmds" title="📟 Terminal：迁移常用命令" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在 ASP.NET Core 里接入数据库：连接字符串放在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">appsettings.json</code>，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddDbContext</code> 注册 <strong>Scoped</strong> 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbContext</code>（每个 HTTP 请求一个实例，请求结束自动释放），然后在 Controller/Endpoint 参数里直接注入：
        </p>

        <div class="mb-4">
          <Code language="json" :code="connectionJson" title="appsettings.json" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="diProgram" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="diController" title="Controllers/TodosController.cs（注入 DbContext 的写法）" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">迁移工作流程</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>改实体类 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OnModelCreating</code>（例如给 Post 加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ViewCount</code> 属性）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet ef migrations add AddPostViewCount</code>：EF 对比「当前模型」与「上次迁移的快照」，在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Migrations/</code> 下生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">时间戳_AddPostViewCount.cs</code> 和更新后的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BlogDbContextModelSnapshot.cs</code>。</li>
          <li><strong>打开迁移文件审阅</strong>：确认生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">migrationBuilder.AddColumn&lt;int&gt;(...)</code> 符合预期（尤其是改类型、删列、改可空性，SQLite 会重建表，要小心数据）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet ef database update</code>：对开发库执行迁移；或用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet ef migrations script</code> 导出 SQL 脚本交给发布流程。</li>
          <li>连同模型、迁移文件、快照一起提交代码；队友 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">git pull</code> 后跑一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet ef database update</code>，库结构就同步了。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>生产环境<strong>不要</strong>在应用启动时无脑调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">db.Database.MigrateAsync()</code>：多副本同时启动会并发抢迁移（可能出现锁冲突/重复执行），且删列、改类型这种破坏性操作需要人工确认和备份。推荐流程：CI 里用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">dotnet ef migrations script --idempotent -o migrate.sql</code> 生成幂等脚本，由发布步骤单独执行；破坏性变更先备份、再分开「加新列 → 双写 → 迁移数据 → 删旧列」多步上线。还有：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">dotnet ef</code> 只设计时工具，运行应用的机器不需要装它。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet ef</code> 需要项目里引用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Microsoft.EntityFrameworkCore.Design</code>；如果命令报「Unable to create a DbContext」或找不到连接字符串，常见原因是它默认从 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Program.cs</code> 的 host 里找 DbContext，而 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.json</code> 在启动目录外，可加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">--startup-project</code> / <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">--project</code>，或者写一个 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IDesignTimeDbContextFactory&lt;T&gt;</code> 明确告诉工具怎么建上下文。改错迁移时，如果还没 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">database update</code>，用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet ef migrations remove</code> 撤掉最后一个；已经应用到库上的迁移不要直接改历史，改模型重新 add 一个修正迁移。</p>
        </aside>
      </section>

      <!-- 5. CRUD 与 LINQ 翻译 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          CRUD 与 LINQ 查询翻译
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          EF Core 的关键心智模型是：<strong>LINQ 查询是延迟执行的</strong>。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">db.Users.Where(...)</code> 返回的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IQueryable&lt;User&gt;</code>，它在构建一棵<strong>表达式树</strong>，此时一条 SQL 都没发；直到你调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToListAsync / FirstOrDefaultAsync / CountAsync / AnyAsync / FindAsync</code> 才翻译成 SQL 发往数据库。这也意味着：<strong>要过滤就在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToListAsync</code> 之前写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where</code></strong>，否则全表拉进内存再筛，既慢又费内存。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="crudCode" title="Program.cs（CRUD + SQL 日志）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="crudOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">常用方法速查</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">操作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">新增</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">db.Users.Add(u) / AddRange(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">标记为 Added，<code class="bg-slate-100 px-1 rounded text-xs font-mono">SaveChangesAsync</code> 时才 INSERT</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">主键查询</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">await db.Users.FindAsync(id)</code></td>
                <td class="px-4 py-2 border border-slate-200">先看本地跟踪缓存，未命中再 SELECT；返回 <code class="bg-slate-100 px-1 rounded text-xs font-mono">T?</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">条件查单条</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FirstOrDefaultAsync / SingleOrDefaultAsync</code></td>
                <td class="px-4 py-2 border border-slate-200">前者取第一条，后者超过一条会抛异常（适合唯一键）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">列表</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Where(...).OrderBy(...).ToListAsync()</code></td>
                <td class="px-4 py-2 border border-slate-200">别忘了分页 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Skip/Take</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">更新</td>
                <td class="px-4 py-2 border border-slate-200">查出实体 → 改属性 → <code class="bg-slate-100 px-1 rounded text-xs font-mono">SaveChangesAsync()</code></td>
                <td class="px-4 py-2 border border-slate-200">Change Tracker 对比原值，只 UPDATE 改过的列；断开实体用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">db.Update(entity)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">删除</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">db.Users.Remove(u)</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ExecuteDeleteAsync()</code></td>
                <td class="px-4 py-2 border border-slate-200">Remove 需要先有实体；<code class="bg-slate-100 px-1 rounded text-xs font-mono">ExecuteDeleteAsync</code> 直接发一条 DELETE，不加载实体</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">只读查询</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">.AsNoTracking()</code></td>
                <td class="px-4 py-2 border border-slate-200">不建跟踪快照，省内存、更快；结果不能直接改后 Save</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IQueryable</code> 的延迟执行就像 JS 里的<strong>数组链式方法 + 惰性迭代器</strong>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[1,2,3].filter(...).map(...)</code> 会立刻算出新数组，而 EF 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">db.Users.Where(...)</code> 只是拼 SQL 蓝图，等 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await ...ToListAsync()</code> 才执行。变更跟踪则像 Vue 的响应式系统：改了追踪对象，框架能知道「哪些字段 dirty」，提交时只把差异写回去。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db.Users.Where(u =&gt; u.Email.EndsWith("@example.com")).OrderBy(u =&gt; u.Name).ToListAsync()</code> ≈ GORM 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db.Where("email LIKE ?", "%@example.com").Order("name").Find(&amp;users)</code>；差异在于 C# 用强类型表达式，字段名写错时编译不过，GORM 的字符串条件写错只有运行期才知道。<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">SaveChangesAsync()</code> ≈ GORM 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Create / Save / Updates</code>，但 EF 是「攒一批变更一次提交」，GORM 通常每条操作即刻发 SQL（除非包进 Transaction）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 只读列表查询一律 <code class="bg-slate-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">AsNoTracking()</code>，需要更新才让实体被跟踪；② 列表接口用 <code class="bg-slate-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Select</code> 投影成 DTO，不 <code class="bg-slate-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Select</code> 整表所有列（尤其大文本字段）；③ 所有数据库 IO 用异步方法（<code class="bg-slate-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ToListAsync / FirstOrDefaultAsync / SaveChangesAsync</code>），并一路把 <code class="bg-slate-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 传下去；④ 分页必加 <code class="bg-slate-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">OrderBy</code>（否则分页顺序不稳定）并限制最大 <code class="bg-slate-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Take</code>。
          </p>
        </aside>
      </section>

      <!-- 6. 关系加载与事务 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          关系加载 Include、N+1 与事务
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          默认情况下 EF Core <strong>不会自动加载导航属性</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">book.Author</code> 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">book.Tags</code> 是空集合），这叫「显式加载」哲学——避免不经意间把整张关联图拉出来。加载方式有三种：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>预先加载 Eager Loading（最常用）</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Include(b =&gt; b.Author)</code> 一次带出；多层用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThenInclude</code>；同一层多个关系链式调用多次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Include</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>投影（推荐给只读接口）</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Select(b =&gt; new { b.Title, b.Author.Name })</code> 只生成需要的 JOIN 和列，不加载实体、不跟踪，性能最好。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>显式加载 Explicit Loading</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await db.Entry(book).Reference(b =&gt; b.Author).LoadAsync()</code>，按需再查，一般用在改单条记录的细节场景。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="relationCode" title="Program.cs（多对多 + Include + 事务）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="relationOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>事务</strong>：单次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SaveChangesAsync()</code> 内部本来就是一个事务——里面所有 INSERT/UPDATE/DELETE 要么全成功要么全回滚。当一次业务需要<strong>多次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SaveChangesAsync()</code></strong>（例如先存作者拿到主键、再存博客并写审计日志，任何一步失败都要撤销），就要手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BeginTransactionAsync()</code>。事务务必<strong>短平快</strong>：里面不要做 HTTP 调用、不要等用户输入、不要跑慢查询，否则长时间持锁会拖垮并发。
        </p>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解（示例 3）</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EnsureDeletedAsync + EnsureCreatedAsync</code>：每次运行重建干净的 SQLite 库（演示用）。</li>
          <li>开启事务；先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddRange</code> 两位作者并保存，拿到自增 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Id</code>。</li>
          <li>创建 Book 对象时把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Author</code> 导航属性指向已有作者、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Tags</code> 集合塞入标签对象，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddRange</code> 后第二次保存——EF 自动插入 Books、Tags 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BookTag</code> 中间表，并补全外键。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CommitAsync()</code> 提交；后面的查询是在事务提交之后，能看到全部数据。</li>
          <li>查询阶段：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Include(b =&gt; b.Author).Include(b =&gt; b.Tags)</code> 生成带 JOIN 的 SQL，一次取回所有书 + 作者 + 标签（EF 做结果去重合并）。</li>
          <li>投影阶段：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Select(b =&gt; new { b.Title, AuthorName = b.Author.Name, TagCount = b.Tags.Count })</code> 翻译成 SQL 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">COUNT</code> 子查询，只返回三列轻量数据。</li>
        </ol>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>N+1 查询</strong>就像团建点餐：你先问服务员「今天来了哪些人」（1 次查询），然后挨个问每个人「你想吃什么」（N 次查询）——人越多跑腿次数越多。<strong>Include</strong> 是把菜单一次性收集齐交上去；<strong>投影 Select</strong> 是只要「每人名字 + 人数统计」，不把每个人家底全搬出来。事务则像打包发货：先把所有包裹都检好放上托盘（多次操作），最后统一封箱（Commit）；中途发现少件就整托盘退回（Rollback）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>N+1 是 EF Core 最常见、也最隐蔽的性能杀手：在循环里访问未加载的导航属性（如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach (var b in books) { var name = db.Users.Find(b.AuthorId)?.Name; }</code>）或者对每个父项单独查询子项，都会在日志里看到成百上千条重复 SQL。<strong>开启 EF 的 SQL 日志观察请求期间实际发了几条 SQL</strong> 是最简单的排查手段。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Include</code> 不是越多越好——同时 Include 多个<strong>集合</strong>导航（一对多 × 一对多）会导致结果集笛卡尔积膨胀，这时改用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AsSplitQuery()</code> 拆成多条查询，或干脆用投影。</p>
        </aside>
      </section>

      <!-- 7. 性能注意与常见错误 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          性能注意与常见错误
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些都是真实项目里高频踩到的坑，代码里直接列出 ❌ / ✅ 对照：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="perfMistakes" title="性能陷阱与推荐写法" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">N+1 查询</td>
                <td class="px-4 py-2 border border-slate-200">循环里访问导航属性或循环内查询，SQL 条数 = 1 + N</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Include</code> / 投影 / 批量 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Where(x =&gt; ids.Contains(x.Id))</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">客户端求值</td>
                <td class="px-4 py-2 border border-slate-200">先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ToList()</code> 再 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Where</code>，全表拉内存</td>
                <td class="px-4 py-2 border border-slate-200">保持 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IQueryable</code>，把过滤/排序/分页写在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ToListAsync</code> 之前</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">过度取列 / 跟踪</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SELECT *</code> + 大字段 + 变更跟踪快照</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Select</code> 投影 + <code class="bg-slate-100 px-1 rounded text-xs font-mono">AsNoTracking()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">循环 SaveChanges</td>
                <td class="px-4 py-2 border border-slate-200">N 次事务/网络往返，慢且容易部分成功</td>
                <td class="px-4 py-2 border border-slate-200">批量修改后一次 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SaveChangesAsync</code>，或用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ExecuteUpdateAsync</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">并行共用 DbContext</td>
                <td class="px-4 py-2 border border-slate-200">抛 <code class="bg-slate-100 px-1 rounded text-xs font-mono">A second operation was started on this context</code></td>
                <td class="px-4 py-2 border border-slate-200">同一上下文串行 await；并行任务各自建上下文</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">缺索引 / 深分页</td>
                <td class="px-4 py-2 border border-slate-200">大表 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Where(Email == ...)</code> 全表扫；<code class="bg-slate-100 px-1 rounded text-xs font-mono">Skip(100000)</code> 越翻越慢</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">HasIndex(...).IsUnique()</code>；游标分页（<code class="bg-slate-100 px-1 rounded text-xs font-mono">Where(Id &gt; lastId)</code>）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">生产环境无迁移</td>
                <td class="px-4 py-2 border border-slate-200">线上缺列报错 / 用 EnsureCreated 导致无法升级</td>
                <td class="px-4 py-2 border border-slate-200">从第一天起用 Migrations，CI 生成幂等脚本</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调 EF 性能先「看见 SQL」：① 开发时加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">.LogTo(Console.WriteLine, LogLevel.Information)</code>，或 ASP.NET Core 里把 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.Development.json</code> 的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Microsoft.EntityFrameworkCore.Database.Command</code> 设成 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Information</code>；② 参数值默认显示为 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">@p0</code>，仅开发环境可用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">EnableSensitiveDataLogging()</code> 打印实际值（日志可能含隐私数据，别在生产开）；③ 结合数据库的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">EXPLAIN</code>/执行计划看是否走了索引。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          如果你在 Go 里用 GORM 踩过「<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Preload</code> 忘写导致 N+1」「循环里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db.Save</code> 慢」「AutoMigrate 改了类型线上炸」这些坑，在 EF Core 里全都有镜像。反过来，EF Core 多出来的是<strong>变更跟踪</strong>和<strong>表达式树翻译</strong>：删除/更新未跟踪实体时要 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Attach/Update</code>；复杂 LINQ 写得太花哨可能「无法翻译成 SQL」而是在运行时抛 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">InvalidOperationException</code>——把能翻译的部分留在 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IQueryable</code>，客户端逻辑放到 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ToListAsync()</code> 之后。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>落地一份 EF Core 团队约定：① 每个请求一个 Scoped <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">DbContext</code>，通过构造函数注入，不在 Service 里 new、不存成 static；② 读接口一律 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">AsNoTracking()</code> + 投影 DTO + 分页；③ 写接口先查出实体再修改，不要盲目 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Update(整个对象)</code>（会把所有列都 UPDATE，丢失并发修改）；④ 高频查询列建索引，唯一约束用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">HasIndex(...).IsUnique()</code> 兜底；⑤ 迁移脚本进 Git，生产用幂等 SQL 脚本发布；⑥ 代码审查时看一眼 SQL 日志，确认没有 N+1。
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
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>核心对象</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbContext</code> 是一次数据库会话（含变更跟踪），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbSet&lt;T&gt;</code> 是一张表；ASP.NET Core 里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddDbContext</code> 注册为 Scoped。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模型配置</strong>：约定 → 数据注解（列长度/必填）→ Fluent API（关系、唯一索引、级联删除、多对多中间表），Fluent API 优先级最高。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>迁移</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet ef migrations add &lt;名称&gt;</code> 生成版本化 DDL → 审阅 → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">database update</code>；生产用幂等 SQL 脚本，别和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EnsureCreated</code> 混用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CRUD</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add/Remove/改属性 + SaveChangesAsync</code>；查询用 LINQ，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IQueryable</code> 延迟执行直到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToListAsync</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FindAsync</code> 先查缓存。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>关系与事务</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Include/ThenInclude</code> 显式加载或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Select</code> 投影；多次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SaveChanges</code> 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BeginTransactionAsync</code> 包起来。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>性能</strong>：警惕 N+1，只读加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsNoTracking</code>，过滤下推到 SQL，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbContext</code> 不跨线程共用，用日志看真实 SQL。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          到这里，你已经能把上一节的任务清单 API 从内存存储换成真正的数据库了：注册 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddDbContext</code>、定义 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TodoItem</code> 实体、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">migrations add</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">database update</code>，再把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InMemoryTodoStore</code> 里的 List 换成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbSet&lt;TodoItem&gt;</code> 即可。下一节我们给这些代码补上自动化测试：<strong>xUnit + Moq</strong>。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-7-5-aspnet-core'" text="← 上一节：ASP.NET Core Web API 入门" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-7-7-unit-testing'" text="下一节：单元测试 (xUnit / Moq) →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么用 EF Core" },
  { id: "sec-2", name: "DbContext 与 DbSet" },
  { id: "sec-3", name: "Code First 模型与关系" },
  { id: "sec-4", name: "迁移与 ASP.NET Core 集成" },
  { id: "sec-5", name: "CRUD 与 LINQ 查询翻译" },
  { id: "sec-6", name: "Include、N+1 与事务" },
  { id: "sec-7", name: "性能注意与常见错误" },
  { id: "sec-8", name: "小结" },
]

const installCmds = `# 在项目目录中添加 SQLite Provider（PostgreSQL 用 Npgsql.EntityFrameworkCore.PostgreSQL）
$ dotnet add package Microsoft.EntityFrameworkCore.Sqlite

# 使用迁移 / dotnet ef 命令需要 Design 包
$ dotnet add package Microsoft.EntityFrameworkCore.Design

# 全局安装 EF Core 命令行工具（只需装一次）
$ dotnet tool install --global dotnet-ef

# 验证
$ dotnet ef --version
Entity Framework Core (dotnet-ef) 8.0.x`

const helloCode = `using Microsoft.EntityFrameworkCore;

// 1. 配置选项：Provider + 连接字符串
var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseSqlite("Data Source=hello-ef.db")
    .Options;

// 2. 创建上下文（演示用 EnsureCreated 直接建表）
await using var db = new AppDbContext(options);
await db.Database.EnsureCreatedAsync();

// 3. 没有数据就插入两条
if (!await db.Users.AnyAsync())
{
    db.Users.AddRange(
        new User { Name = "Alice", Email = "alice@example.com" },
        new User { Name = "Bob", Email = "bob@example.com" });
    await db.SaveChangesAsync();     // INSERT，自增 Id 自动回填到对象
}

// 4. 查询并输出
var users = await db.Users.OrderBy(u => u.Id).ToListAsync();
foreach (var u in users)
    Console.WriteLine($"{u.Id}: {u.Name} <{u.Email}>");

// ---------- 实体 ----------
public class User
{
    public int Id { get; set; }                      // 约定：Id → 自增主键
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

// ---------- 上下文 ----------
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<User> Users => Set<User>();         // 表名：Users
}`

const helloOutput = `$ dotnet new console -n EfHello -o EfHello
$ cd EfHello
$ dotnet add package Microsoft.EntityFrameworkCore.Sqlite
$ dotnet run
1: Alice <alice@example.com>
2: Bob <bob@example.com>

# 第二次运行：文件 hello-ef.db 已存在，AnyAsync() 为 true，不会重复插入
$ dotnet run
1: Alice <alice@example.com>
2: Bob <bob@example.com>`

const modelCode = `using System.ComponentModel.DataAnnotations;
using Microsoft.EntityFrameworkCore;

// ========== 实体 ==========

public class User
{
    public int Id { get; set; }

    [Required, MaxLength(50)]                        // 数据注解：非空 + 最大长度
    public string Name { get; set; } = string.Empty;

    [Required, MaxLength(100)]
    public string Email { get; set; } = string.Empty;

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    // 一对多：一个用户有多篇文章（集合导航）
    public List<Post> Posts { get; set; } = new();
}

public class Post
{
    public int Id { get; set; }

    [Required, MaxLength(200)]
    public string Title { get; set; } = string.Empty;

    [MaxLength(5000)]
    public string Content { get; set; } = string.Empty;

    public int UserId { get; set; }                  // 外键
    public User User { get; set; } = null!;          // 引用导航（null! 告诉编译器必填）

    public List<Tag> Tags { get; set; } = new();     // 多对多
}

public class Tag
{
    public int Id { get; set; }

    [Required, MaxLength(30)]
    public string Name { get; set; } = string.Empty;

    public List<Post> Posts { get; set; } = new();
}

// ========== 上下文 + Fluent API ==========

public class BlogDbContext : DbContext
{
    public BlogDbContext(DbContextOptions<BlogDbContext> options) : base(options) { }

    public DbSet<User> Users => Set<User>();
    public DbSet<Post> Posts => Set<Post>();
    public DbSet<Tag> Tags => Set<Tag>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // 用户：邮箱唯一索引 + 显式约束（会覆盖上面的数据注解）
        modelBuilder.Entity<User>(entity =>
        {
            entity.HasIndex(u => u.Email).IsUnique();
            entity.Property(u => u.Email).IsRequired().HasMaxLength(100);
        });

        // 一对多：Post.UserId → User.Id，删用户时级联删文章
        modelBuilder.Entity<Post>()
            .HasOne(p => p.User)
            .WithMany(u => u.Posts)
            .HasForeignKey(p => p.UserId)
            .OnDelete(DeleteBehavior.Cascade);

        // 多对多：EF 自动建中间表 PostTag，这里指定表名 PostTags
        modelBuilder.Entity<Post>()
            .HasMany(p => p.Tags)
            .WithMany(t => t.Posts)
            .UsingEntity(j => j.ToTable("PostTags"));
    }
}`

const migrationCmds = `# 1. 生成迁移文件（Migrations/时间戳_InitialCreate.cs + 快照文件）
$ dotnet ef migrations add InitialCreate
Build succeeded.
Build started...
Build succeeded.
Done. To undo this action, use 'ef migrations remove'

# 2. 把迁移应用到数据库（会创建库、表、唯一索引、外键、中间表）
$ dotnet ef database update
Applying migration '20261215080000_InitialCreate'.
Done.

# 3. 查看已有迁移及是否已应用
$ dotnet ef migrations list
20261215080000_InitialCreate (Pending)
# 应用后会变成：(Applied)

# 4. 导出 SQL 脚本（生产发布常用，--idempotent 可重复执行）
$ dotnet ef migrations script --idempotent -o migrate.sql

# 5. 改坏了还没应用？撤掉最后一个迁移
$ dotnet ef migrations remove

# 6. 回滚到指定迁移（会执行对应 Down）
$ dotnet ef database update 20261215080000_InitialCreate`

const connectionJson = `{
  "ConnectionStrings": {
    "Default": "Data Source=blog.db"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  }
}`

const diProgram = `// BlogDbContext 需额外暴露 public DbSet<TodoEntity> Todos => Set<TodoEntity>(); 并配置好 TodoEntity 模型
var builder = WebApplication.CreateBuilder(args);

// Scoped：每个 HTTP 请求创建一个 DbContext，请求结束自动 Dispose
builder.Services.AddDbContext<BlogDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();`

const diController = `using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace TodoApi.Controllers;

public record TodoItem(int Id, string Title, bool Completed);
public record CreateTodoRequest(string Title);

[ApiController]
[Route("api/[controller]")]
public class TodosController : ControllerBase
{
    private readonly BlogDbContext _db;

    public TodosController(BlogDbContext db) => _db = db;   // 构造函数注入

    [HttpGet]
    public async Task<ActionResult<IEnumerable<TodoItem>>> GetAll(CancellationToken ct)
    {
        var items = await _db.Todos
            .AsNoTracking()                                 // 只读列表，不做跟踪
            .OrderBy(t => t.Id)                             // 分页排序必须确定
            .Select(t => new TodoItem(t.Id, t.Title, t.Completed))
            .ToListAsync(ct);
        return Ok(items);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<TodoItem>> GetById(int id)
    {
        var todo = await _db.Todos.FindAsync(id);
        if (todo is null) return NotFound();
        return Ok(new TodoItem(todo.Id, todo.Title, todo.Completed));
    }

    [HttpPost]
    public async Task<ActionResult<TodoItem>> Create(CreateTodoRequest req, CancellationToken ct)
    {
        var todo = new TodoEntity { Title = req.Title.Trim(), Completed = false };
        _db.Todos.Add(todo);
        await _db.SaveChangesAsync(ct);                     // INSERT，回填 Id
        var dto = new TodoItem(todo.Id, todo.Title, todo.Completed);
        return CreatedAtAction(nameof(GetById), new { id = todo.Id }, dto);
    }
}

// 实体（放到独立文件 Models/TodoEntity.cs）
public class TodoEntity
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public bool Completed { get; set; }
}`

const crudCode = `using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging;

var dbPath = Path.Combine(Path.GetTempPath(), $"ef-crud-{Guid.NewGuid():N}.db");
var options = new DbContextOptionsBuilder<CrudDbContext>()
    .UseSqlite($"Data Source={dbPath}")
    .LogTo(Console.WriteLine, LogLevel.Information)     // 打印 EF 生成的 SQL
    .Options;

await using var db = new CrudDbContext(options);
await db.Database.EnsureCreatedAsync();

// ===== CREATE：Add + SaveChangesAsync =====
var alice = new User { Name = "Alice", Email = "alice@example.com" };
db.Users.Add(alice);
await db.SaveChangesAsync();
Console.WriteLine($"插入后自增 Id = {alice.Id}");        // INSERT ... RETURNING "Id"

// ===== READ：FindAsync 先查跟踪缓存，再查库 =====
var found = await db.Users.FindAsync(alice.Id);
Console.WriteLine($"Find 结果：{found?.Name}");

// ===== READ：LINQ → SQL，延迟执行直到 ToListAsync =====
var query = db.Users
    .Where(u => u.Email.EndsWith("@example.com"))       // 翻译为 WHERE ... LIKE '%@example.com'
    .OrderBy(u => u.Name)                               // ORDER BY "Name"
    .Select(u => new { u.Id, u.Name })                  // 只查两列
    .AsNoTracking();                                    // 不建跟踪快照

Console.WriteLine($"还没执行 SQL，query 类型 = {query.GetType().Name}");
var rows = await query.ToListAsync();                   // 到这里才真正发 SQL
Console.WriteLine($"查到 {rows.Count} 条：{string.Join("；", rows)}");

// ===== UPDATE：改属性 + SaveChangesAsync =====
found!.Name = "Alice Chen";
await db.SaveChangesAsync();                            // 只 UPDATE 变了的 "Name" 列
Console.WriteLine("更新完成");

// ===== DELETE：Remove + SaveChangesAsync =====
db.Users.Remove(found);
await db.SaveChangesAsync();
Console.WriteLine($"删除后剩余 {await db.Users.CountAsync()} 个用户");

// ---------- 实体与上下文 ----------
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

public class CrudDbContext : DbContext
{
    public CrudDbContext(DbContextOptions<CrudDbContext> options) : base(options) { }
    public DbSet<User> Users => Set<User>();
}`

const crudOutput = `$ dotnet run
info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (2ms) [Parameters=[@p0='Alice', @p1='alice@example.com'], ...]
      INSERT INTO "Users" ("Name", "Email")
      VALUES (@p0, @p1)
      RETURNING "Id";
插入后自增 Id = 1

# FindAsync：命中刚才的跟踪缓存，不再发 SQL
Find 结果：Alice

# 注意：ToListAsync 之前没有任何 SELECT 被打印（query 只是 IQueryable 表达式树）
还没执行 SQL，query 类型 = IQueryable
info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (1ms)
      SELECT "u"."Id", "u"."Name"
      FROM "Users" AS "u"
      WHERE "u"."Email" LIKE '%@example.com'
      ORDER BY "u"."Name";
查到 1 条：{ Id = 1, Name = Alice }

info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (1ms)
      UPDATE "Users" SET "Name" = @p0
      WHERE "Id" = @p1;
更新完成

info: Microsoft.EntityFrameworkCore.Database.Command[20101]
      Executed DbCommand (1ms)
      DELETE FROM "Users" WHERE "Id" = @p0;
删除后剩余 0 个用户`

const relationCode = `using Microsoft.EntityFrameworkCore;

var options = new DbContextOptionsBuilder<ShopDb>()
    .UseSqlite("Data Source=shop.db")
    .Options;

await using var db = new ShopDb(options);
await db.Database.EnsureDeletedAsync();
await db.Database.EnsureCreatedAsync();

// ===== 事务：多个 SaveChanges 要么全成功，要么全回滚 =====
await using (var tx = await db.Database.BeginTransactionAsync())
{
    try
    {
        var alice = new Author { Name = "Alice" };
        var bob = new Author { Name = "Bob" };
        db.Authors.AddRange(alice, bob);
        await db.SaveChangesAsync();                 // 第一次保存：拿到自增 Id

        var csharp = new Tag { Name = "C#" };
        var backend = new Tag { Name = "后端" };
        db.Books.AddRange(
            new Book { Title = "ASP.NET Core 入门", Author = alice, Tags = { csharp, backend } },
            new Book { Title = "EF Core 实战", Author = alice, Tags = { csharp } },
            new Book { Title = "Go 并发模式", Author = bob, Tags = { backend } });
        await db.SaveChangesAsync();                 // 第二次保存：Books + Tags + 中间表

        await tx.CommitAsync();
        Console.WriteLine("事务提交成功");
    }
    catch (Exception ex)
    {
        await tx.RollbackAsync();                    // 任何一步失败，整批撤销
        Console.WriteLine($"事务回滚：{ex.Message}");
        throw;
    }
}

// ===== Include：一次 JOIN 带出作者 + 标签，避免 N+1 =====
var books = await db.Books
    .Include(b => b.Author)
    .Include(b => b.Tags)
    .AsNoTracking()
    .OrderBy(b => b.Id)
    .ToListAsync();

foreach (var b in books)
    Console.WriteLine($"{b.Title} - {b.Author.Name} [{string.Join(", ", b.Tags.Select(t => t.Name))}]");

// ===== 投影：只查需要的列 + 聚合，不加载实体 =====
var summary = await db.Books
    .OrderBy(b => b.Id)
    .Select(b => new { b.Title, AuthorName = b.Author.Name, TagCount = b.Tags.Count })
    .ToListAsync();

foreach (var s in summary)
    Console.WriteLine($"{s.Title} / {s.AuthorName} / {s.TagCount} 个标签");

// ---------- 实体与上下文 ----------
public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Book> Books { get; set; } = new();
}

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int AuthorId { get; set; }
    public Author Author { get; set; } = null!;
    public List<Tag> Tags { get; set; } = new();
}

public class Tag
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Book> Books { get; set; } = new();
}

public class ShopDb : DbContext
{
    public ShopDb(DbContextOptions<ShopDb> options) : base(options) { }
    public DbSet<Author> Authors => Set<Author>();
    public DbSet<Book> Books => Set<Book>();
    public DbSet<Tag> Tags => Set<Tag>();
}`

const relationOutput = `$ dotnet run
事务提交成功
ASP.NET Core 入门 - Alice [C#, 后端]
EF Core 实战 - Alice [C#]
Go 并发模式 - Bob [后端]
ASP.NET Core 入门 / Alice / 2 个标签
EF Core 实战 / Alice / 1 个标签
Go 并发模式 / Bob / 1 个标签`

const perfMistakes = `// ❌ N+1：1 次查作者 + 每个作者再查 1 次书
var authors = await db.Authors.ToListAsync();
foreach (var a in authors)
{
    var books = await db.Books.Where(b => b.AuthorId == a.Id).ToListAsync(); // 重复往返！
    Console.WriteLine($"{a.Name}: {books.Count} 本");
}

// ✅ Include：一次查询带出关联数据（EF 会自动合并结果）
var authorsWithBooks = await db.Authors
    .Include(a => a.Books)
    .AsNoTracking()
    .ToListAsync();

// ❌ 先 ToList 再 Where：全表拉进内存，在客户端过滤
var bad = (await db.Books.ToListAsync())
    .Where(b => b.Title.Contains("Core"))
    .ToList();

// ✅ 保持 IQueryable：Where / Select / OrderBy 全部翻译成 SQL
var good = await db.Books
    .Where(b => b.Title.Contains("Core"))
    .OrderBy(b => b.Id)
    .Select(b => new { b.Id, b.Title })     // 只查需要的列
    .AsNoTracking()
    .ToListAsync();

// ❌ 循环里逐条 SaveChanges：N 次数据库往返
foreach (var book in newBooks)
{
    book.AuthorId = 1;
    await db.SaveChangesAsync();
}

// ✅ 批量改完一次提交（EF 自动包在一个事务里）
foreach (var book in newBooks) book.AuthorId = 1;
await db.SaveChangesAsync();

// ❌ DbContext 不是线程安全的，不能并行操作同一个实例
// await Task.WhenAll(db.Users.ToListAsync(), db.Posts.ToListAsync());

// ✅ 同一上下文串行 await；真要并行就为每个任务创建独立 DbContext
var users = await db.Users.AsNoTracking().ToListAsync();
var posts = await db.Posts.AsNoTracking().ToListAsync();

// ❌ 返回整张实体（含大字段 Content）且跟踪
var allBad = await db.Books.ToListAsync();

// ✅ 列表接口：投影 DTO + 分页 + AsNoTracking
var page = await db.Books
    .AsNoTracking()
    .OrderBy(b => b.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .Select(b => new BookListItem(b.Id, b.Title, b.AuthorId))
    .ToListAsync();

// ✅ 高频查询列建唯一索引（写在 OnModelCreating 里）
// modelBuilder.Entity<User>().HasIndex(u => u.Email).IsUnique();`

// 说明：perfMistakes 中的 ❌ 片段仅用于对比展示，实际项目请采用 ✅ 写法
</script>

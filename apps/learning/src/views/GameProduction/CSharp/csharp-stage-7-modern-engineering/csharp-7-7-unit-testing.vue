<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧪 单元测试 (xUnit / Moq)</h1>
          <p class="text-sm text-slate-500 mt-1">dotnet new xunit · [Fact]/[Theory] · Assert 断言 · AAA · Moq · 接口与依赖注入 · 测试隔离 · 覆盖率</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第7节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么写单元测试 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么写单元测试
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>单元测试（Unit Test）</strong>是对代码里最小的可测试单元（通常是一个类或一个方法）做<strong>自动化</strong>验证：给定输入，断言输出或副作用符合预期。它<strong>不碰</strong>数据库、网络、文件系统、真实时间，所以跑起来毫秒级、结果稳定、可以每次提交都跑。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          写测试不是为了「证明代码没 bug」，而是为了三件事：<strong>改代码时敢下手</strong>（回归防护）、<strong>把需求写成可执行规格</strong>（测试即文档）、<strong>倒逼代码低耦合</strong>（难测的代码通常设计也有问题——比如在方法里直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new SqlConnection()</code>）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">FIRST 原则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Fast 快</td>
                <td class="px-4 py-2 border border-slate-200">单个测试毫秒级，整个测试套件秒级</td>
                <td class="px-4 py-2 border border-slate-200">每个测试都连一次真实数据库</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Isolated 隔离</td>
                <td class="px-4 py-2 border border-slate-200">测试之间不共享状态，可单独运行、顺序任意</td>
                <td class="px-4 py-2 border border-slate-200">静态变量 / 单例里攒数据</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Repeatable 可重复</td>
                <td class="px-4 py-2 border border-slate-200">任何机器、任何时间跑，结果都一样</td>
                <td class="px-4 py-2 border border-slate-200">依赖 <code class="bg-slate-100 px-1 rounded text-xs font-mono">DateTime.Now</code>、真实网络</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Self-validating 自校验</td>
                <td class="px-4 py-2 border border-slate-200">自动判定通过/失败，无需人肉看输出</td>
                <td class="px-4 py-2 border border-slate-200">打一行日志「看起来对了」</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Timely 及时</td>
                <td class="px-4 py-2 border border-slate-200">和功能代码一起写，甚至先写测试（TDD）</td>
                <td class="px-4 py-2 border border-slate-200">上线出事故后才补</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🧱 测试金字塔（项目里各类测试的比例）</p>
          <ul class="space-y-2 text-slate-600 text-sm">
            <li class="flex items-start gap-2"><span class="text-cyan-500 mt-0.5">▸</span><span><strong>单元测试（最多、最快）</strong>：只测一个类，依赖全部用 Mock / 内存实现替换。本页的主角。</span></li>
            <li class="flex items-start gap-2"><span class="text-cyan-500 mt-0.5">▸</span><span><strong>集成测试（适量）</strong>：启动 ASP.NET Core <code class="bg-slate-100 px-1 rounded text-xs font-mono">WebApplicationFactory</code> + Testcontainers 真数据库，验证 EF Core / 路由 / 序列化。</span></li>
            <li class="flex items-start gap-2"><span class="text-cyan-500 mt-0.5">▸</span><span><strong>端到端 E2E（最少）</strong>：起完整容器，从 HTTP 入口打到数据库，验证主流程。</span></li>
          </ul>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          单元测试像汽车零件厂的<strong>出厂抽检</strong>：每个螺丝、每个刹车片在装车之前单独放到检测台上量尺寸——量一个只要几秒，坏了立刻知道是哪颗螺丝。集成测试像<strong>整车装配后的下线检测</strong>，能发现接口不匹配；E2E 则像<strong>邀请用户把车开上真实马路</strong>。如果只做路试不做零件检测，出了问题你只知道「车坏了」，却不知道是哪颗螺丝松了；修一次得把整车拆开重来。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>测试代码也是代码，要跟生产代码一样保持可读：测试名写清「场景 + 预期」（<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">PayOrderAsync_GatewayDeclined_ThrowsAndDoesNotSave</code>），一个测试只验证一个行为，断言失败时一眼能看懂哪里错了。</p>
        </aside>
      </section>

      <!-- 2. 搭建 xUnit 项目 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          dotnet new xunit：搭建测试项目
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 的测试项目本身就是一个普通的类库项目，只是多引用了测试 SDK 和测试框架。推荐<strong>一个解决方案里拆成「被测项目 + 测试项目」两个工程</strong>，测试项目引用被测项目，生产项目不需要知道测试的存在。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="setupCode" title="📟 Terminal" />
        </div>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100 text-sm text-slate-600">
          <p class="font-semibold text-slate-700 mb-2">📁 生成后的目录结构</p>
          <pre class="font-mono text-xs leading-relaxed text-slate-600">Shop/
├── Shop.sln
├── Shop/                         <span class="text-cyan-700"># 被测项目（classlib）</span>
│   ├── OrderCalculator.cs
│   ├── Order.cs
│   └── Shop.csproj
└── Shop.Tests/                   <span class="text-cyan-700"># 测试项目（xunit）</span>
    ├── OrderCalculatorTests.cs
    ├── OrderServiceTests.cs
    ├── UnitTest1.cs              <span class="text-amber-600"># 模板自带的空测试，删掉或改写</span>
    └── Shop.Tests.csproj         <span class="text-cyan-700"># 引用 xunit、xunit.runner.visualstudio、Microsoft.NET.Test.Sdk、coverlet.collector</span></pre>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet test</code>：编译并运行测试项目，输出通过/失败/耗时统计；有失败时退出码非 0，适合 CI 卡门禁。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet test --filter "FullyQualifiedName~OrderService"</code>：只跑名字匹配的测试，写代码时提速用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet watch test</code>：保存文件自动重跑，TDD 体验。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>测试项目里 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">EnableDefaultCompileItems</code> 默认把目录下所有 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">*.cs</code> 编译进测试程序集。如果在测试项目里放了带顶级语句的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Program.cs</code>，会报「只能有一个顶级语句入口」——示例代码请放在被测项目里。</p>
        </aside>
      </section>

      <!-- 3. 第一个测试：Fact + AAA -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          第一个测试：[Fact] 与 Arrange-Act-Assert
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先写一个纯逻辑的订单金额计算器（没有外部依赖，最适合入门）。测试方法统一按 <strong>AAA</strong> 三段组织：<strong>Arrange</strong> 准备输入和依赖 → <strong>Act</strong> 调用被测方法 → <strong>Assert</strong> 验证结果。注意测试类的命名约定 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">被测类名 + Tests</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="orderCalculatorCode" title="Shop/OrderCalculator.cs" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="basicTestCode" title="Shop.Tests/OrderCalculatorTests.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="basicTestOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程拆解：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet test</code> 启动测试宿主，扫描测试程序集里带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Fact]</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Theory]</code> 的 public 方法。</li>
          <li>对<strong>每个测试方法</strong>，xUnit 都 new 一个新的测试类实例（所以构造函数里的字段天然每次都是干净的）。</li>
          <li>调用方法：Arrange 建数据 → Act 调 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CalculateTotal</code> → Assert 比较实际值与期望值。</li>
          <li>若断言失败，抛出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Xunit.Sdk.EqualException</code>，xUnit 记录失败原因并继续跑其余测试；全部跑完汇总统计。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          xUnit 在 .NET 里的位置就像前端项目里的 <strong>Jest / Vitest</strong>：一个测试文件 ≈ 一个测试类；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">[Fact]</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">test("...", () =&gt; {"{"}...{"}"})</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Assert.Equal(expected, actual)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">expect(actual).toEqual(expected)</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">[Theory]</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">test.each([...])</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Moq</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">jest.mock()</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">vi.fn()</code>。不同点：前端常用「一个文件里多个 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">describe</code>」，xUnit 用「一个类里多个方法」来分组，没有嵌套 describe；测试之间 xUnit 会自动建新实例，Jest 则共享模块级变量，需要自己 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">beforeEach</code> 清理。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>测试类和方法必须是 <strong>public</strong>（xUnit 默认要求），且测试方法不能有参数（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[Fact]</code> 场景）也不能是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async void</code>——异步测试要写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async Task</code>，否则测试会在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await</code> 还没回来时就结束，失败被吞掉。</p>
        </aside>
      </section>

      <!-- 4. Theory 参数化测试 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          参数化测试：[Theory] + [InlineData] / [MemberData]
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一个逻辑要用多组数据验证时，不要复制粘贴十个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Fact]</code>。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Theory]</code> 表示「这是一条带参数的通用规则」，数据源来自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[InlineData]</code>（编译期常量）或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[MemberData]</code>（运行时生成的复杂数据）。每组数据在报告中都是独立一条用例。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="theoryCode" title="Shop.Tests/OrderCalculatorTheoryTests.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="theoryOutput" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[InlineData(...)]</code></td>
                <td class="px-4 py-2 border border-slate-200">属性上写死常量</td>
                <td class="px-4 py-2 border border-slate-200">int / string / bool / double 等简单字面量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[MemberData]</code></td>
                <td class="px-4 py-2 border border-slate-200">指向静态属性/方法，返回 <code class="bg-slate-100 px-1 rounded text-xs font-mono">TheoryData&lt;...&gt;</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IEnumerable&lt;object[]&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">decimal、对象、数组、需要构造复杂输入</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[ClassData]</code></td>
                <td class="px-4 py-2 border border-slate-200">指向一个实现 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IEnumerable&lt;object[]&gt;</code> 的类</td>
                <td class="px-4 py-2 border border-slate-200">测试用例需要复用给多个测试方法时</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[InlineData(0.1)]</code> 里的数值是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">double</code>，<strong>不能写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[InlineData(0.1m)]</code></strong>——C# 特性参数只允许基元类型（decimal 不在其中），会报编译错误 CS0182。金额场景直接用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[MemberData]</code> 传 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TheoryData&lt;decimal, decimal, decimal&gt;</code>；另外 double 字面量转 decimal 会有精度坑（如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">(decimal)0.1</code> 是 0.1，但某些值会多出尾数）。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想让测试报告里显示中文用例名，可以把 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">TheoryData</code> 的第一个泛型参数换成 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">string</code> 当用例名（如 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">TheoryData&lt;string, decimal, decimal, decimal&gt;</code>），对应测试方法第一个参数接收名字、断言时忽略它即可——比看 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CalculateTotal_VariousDiscounts(unitPrice: 100, ...)</code> 更直观。</p>
        </aside>
      </section>

      <!-- 5. Assert 断言家族 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Assert 断言家族一览
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          断言是测试的「眼睛」。xUnit 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Assert</code> 是静态类，常用方法就那么十几个；核心原则：<strong>断言「可观察的行为」而不是实现细节</strong>，并且每个测试只在关键处断言。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="assertShowcaseCode" title="Shop.Tests/AssertShowcase.cs" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">坑点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Equal / NotEqual</code></td>
                <td class="px-4 py-2 border border-slate-200">值相等（集合按元素、对象按 Equals）</td>
                <td class="px-4 py-2 border border-slate-200">参数顺序是 expected 在前、actual 在后</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">True / False / Null / NotNull</code></td>
                <td class="px-4 py-2 border border-slate-200">布尔/空值断言</td>
                <td class="px-4 py-2 border border-slate-200">别写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Assert.True(x == 1)</code>，直接用 Equal 报错信息更好</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Throws / ThrowsAsync / ThrowsAny</code></td>
                <td class="px-4 py-2 border border-slate-200">断言抛出指定异常并返回异常对象</td>
                <td class="px-4 py-2 border border-slate-200">Throws 要求精确类型；基类告警用 ThrowsAny；异步必须 await</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Contains / DoesNotContain / StartsWith / Matches</code></td>
                <td class="px-4 py-2 border border-slate-200">字符串/集合包含与正则</td>
                <td class="px-4 py-2 border border-slate-200">不要断言整段错误文案，断言稳定关键字</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">InRange / Empty / NotEmpty / Single / All</code></td>
                <td class="px-4 py-2 border border-slate-200">范围与集合约束</td>
                <td class="px-4 py-2 border border-slate-200">浮点相等用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Equal(expected, actual, precision)</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>异步异常测试最常见的错误是写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Assert.ThrowsAsync&lt;...&gt;(() =&gt; sut.DoAsync())</code> 却<strong>不 await</strong>——返回的 Task 被丢弃，异常没被观察，测试「假通过」。正确写法是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Assert.ThrowsAsync&lt;T&gt;(() =&gt; sut.DoAsync())</code>，并把测试方法声明为 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async Task</code>。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>优先断言<strong>返回值 / 状态变化 / 对外可观察的调用</strong>；异常测试既断类型也断关键信息（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Assert.Contains("余额不足", ex.Message)</code>），但别把整段中文文案写死，否则改个错别字测试就红。</p>
        </aside>
      </section>

      <!-- 6. 接口与依赖注入 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          可测试性的根基：接口 + 依赖注入
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当被测类会访问数据库、发 HTTP 请求、读系统时间时，怎么「单测」它？答案不是用测试专用开关绕过，而是<strong>让它依赖接口，而不是具体实现</strong>，由外部（DI 容器或测试代码）把依赖「注入」进来。单元测试时传入 Mock / 内存 Fake，生产时传入 EF Core 仓储和真实支付网关。这里以「订单支付服务」为例。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="orderServiceCode" title="Shop/OrderService.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在 ASP.NET Core 里注册依赖注入（生产代码，不放在测试项目里）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="diRegistrationCode" title="OrderApi/Program.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          于是测试里可以<strong>用真的 DI 容器、只替换掉外部依赖</strong>，顺便验证「服务注册本身没漏」——这比手动 new 更接近生产装配方式：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="diTestCode" title="Shop.Tests/OrderServiceDiTests.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="diTestOutput" title="📟 Terminal" />
        </div>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🔍 执行流程：依赖注入如何让测试可控</p>
          <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
            <li>生产环境：<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">ServiceCollection</code> 把接口映射到真实实现；<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">OrderService</code> 的构造函数只声明需要什么。</li>
            <li>测试环境：测试代码构造 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">ServiceCollection</code>，把接口注册成 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">mock.Object</code> 和固定时钟。</li>
            <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">GetRequiredService&lt;OrderService&gt;()</code> 解析时，容器按构造函数参数类型找到我们塞进去的 Mock。</li>
            <li>业务代码照常调用接口方法 → 实际执行的是 Mock 预设的行为 → 测试完全脱离数据库/网络。</li>
          </ol>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>依赖抽象只抽<strong>外部边界</strong>（数据库、支付、消息队列、时钟、文件系统），不要为了测试给纯逻辑也抽一堆接口。像 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">OrderCalculator</code> 这种没有副作用的纯函数类直接 new 就好——过度抽象会让代码难懂。判断标准：这个依赖「快不快、稳不稳、是不是我能控制」。</p>
        </aside>
      </section>

      <!-- 7. Moq -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Moq：Mock / Setup / Verify / It.IsAny
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Moq</strong> 是 .NET 最常用的 Mock 库：运行时用 Castle DynamicProxy 动态生成接口实现，你可以<strong>设定某个调用返回什么（Setup → Returns）</strong>，也可以<strong>事后检查它有没有被按约定调用（Verify）</strong>。它的 API 只有四个核心概念：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Mock&lt;IFoo&gt;()</code>：创建 Mock，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Object</code> 得到可传入的接口实例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Setup(x =&gt; x.Method(...))</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Returns / ReturnsAsync / ThrowsAsync</code>：定义行为。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">It.IsAny&lt;T&gt;() / It.Is&lt;T&gt;(predicate)</code>：参数匹配器——不关心具体值，或者按条件匹配。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Verify(expr, Times.Once / Times.Never / Times.Exactly(n))</code>：验证调用次数与参数。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="moqTestsCode" title="Shop.Tests/OrderServiceTests.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="moqTestOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          对照上面的测试：「支付成功」用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Setup</code> 模拟仓储返回订单、网关扣款成功，再 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Verify</code> 确认<strong>恰好保存一次、恰好扣款一次</strong>；「网关拒绝」则把网关设为失败，断言抛出业务异常、订单未被标记已支付，并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Times.Never</code> 确认<strong>没有误保存脏数据</strong>；「订单不存在」确认<strong>根本没去扣款</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">It.IsAny&lt;T&gt;()</code></td>
                <td class="px-4 py-2 border border-slate-200">匹配任意 T 类型参数</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">It.IsAny&lt;CancellationToken&gt;()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">It.Is&lt;T&gt;(x =&gt; ...)</code></td>
                <td class="px-4 py-2 border border-slate-200">按谓词匹配参数</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">It.Is&lt;Order&gt;(o =&gt; o.TransactionId == "tx_001")</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">It.IsIn(...) / IsNotNull</code></td>
                <td class="px-4 py-2 border border-slate-200">枚举匹配 / 非空匹配</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">It.IsIn("CNY", "USD")</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Times.Once / Never</code></td>
                <td class="px-4 py-2 border border-slate-200">验证调用次数</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-xs font-mono">Verify(..., Times.Once)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MockBehavior.Strict</code></td>
                <td class="px-4 py-2 border border-slate-200">任何未 Setup 的调用直接抛异常</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new Mock&lt;IFoo&gt;(MockBehavior.Strict)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">VerifyAll()</code></td>
                <td class="px-4 py-2 border border-slate-200">所有 Setup 过的调用都必须发生</td>
                <td class="px-4 py-2 border border-slate-200">适合「约定必须全部触发」的场景</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Moq 只能 Mock <strong>接口</strong>和<strong>可重写（virtual / abstract）成员</strong>。想 Mock 的类方法如果没加 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">virtual</code> 会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">NotSupportedException: Unsupported expression</code>——此时应优先把外部依赖抽成接口，而不是给每个方法加 virtual。另外，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Setup</code> 没匹配上时（比如支付金额写错 120m vs 100m），默认 Mock 返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">default</code>（Task 返回 null），后续会以 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">NullReferenceException</code> 的形式炸出来，让人摸不着头脑——可在 Mock 上开 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">MockBehavior.Strict</code> 让不匹配立刻报错。</p>
        </aside>
      </section>

      <!-- 8. 测试隔离与可重复性 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          测试隔离与可重复性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          测试最常见的「玄学失败」（本地过、CI 挂、单独跑过、一起跑挂）几乎都来自三件事：<strong>共享状态</strong>、<strong>真实时间/随机数</strong>、<strong>并发写同一资源</strong>。xUnit 的几个机制能帮上忙：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每个测试方法单独实例化测试类</strong>：构造函数里 new 的 Mock、数据不会泄漏到下一个测试。需要跨测试共享只用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IClassFixture&lt;T&gt;</code>（同一个类内只建一次，如共享 Testcontainers 数据库）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认并行执行不同测试类</strong>：所以绝不能有进程内静态可变状态；需要串行共享资源时用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Collection("db")]</code> 把相关测试类放进同一集合。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>时间可控</strong>：.NET 8 起内置 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TimeProvider</code>，生产用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TimeProvider.System</code>，测试传固定时钟，彻底告别 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTime.Now</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="isolationCode" title="Shop.Tests/OrderServiceClockTests.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="isolationOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          测试隔离像<strong>实验室里的独立培养皿</strong>：每个实验都在全新、消毒过的皿里做，所以结果只取决于你放进去的试剂（输入），不受上一组实验残留污染；如果十几个实验共用一个没洗的杯子，某天恰好残留了一点催化剂导致结果异常，你根本查不出原因，只能把整组实验推翻重做。固定时钟则像<strong>把实验里的「等待 10 分钟」换成手动拧的秒表</strong>——想验证第 10 分钟发生什么，直接把表拧到第 10 分钟，不用真的干等。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>三件事会偷偷破坏可重复性：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Delay</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code> 等真实时间（慢且受负载影响，换 FakeTimeProvider 推进时钟）；测试里读写固定路径的临时文件或共享数据库表（用随机临时目录 / 每个测试独立事务或容器）；依赖 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Guid.NewGuid()</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Random</code> 又对其结果做断言（断言行为而不是具体随机值）。</p>
        </aside>
      </section>

      <!-- 9. 框架对比 / 覆盖率 / 反模式 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          xUnit vs NUnit/MSTest · 覆盖率 · 反模式
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 的三大测试框架能力接近，新项目官方模板默认就是 xUnit。真正的差别在风格：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">xUnit</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">NUnit</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MSTest</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">普通测试属性</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Fact]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Test]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[TestMethod]</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">参数化测试</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Theory] + [InlineData]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[TestCase]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[DataRow]</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">断言</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Assert.Equal / Throws</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Assert.That(..., Is.EqualTo(...))</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Assert.AreEqual / ThrowsException</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">测试类实例生命周期</td>
                <td class="px-4 py-2 border border-slate-200">每个测试方法一个实例（天然隔离）</td>
                <td class="px-4 py-2 border border-slate-200">每个测试一个实例（默认）</td>
                <td class="px-4 py-2 border border-slate-200">每个测试一个实例</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">并行执行</td>
                <td class="px-4 py-2 border border-slate-200">默认按测试类并行</td>
                <td class="px-4 py-2 border border-slate-200">需显式开启</td>
                <td class="px-4 py-2 border border-slate-200">默认支持</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">生态 / 模板默认</td>
                <td class="px-4 py-2 border border-slate-200">dotnet new xunit 默认；社区新项目主流</td>
                <td class="px-4 py-2 border border-slate-200">老项目多、扩展多</td>
                <td class="px-4 py-2 border border-slate-200">Visual Studio 原生、微软内部常用</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          无论用哪个框架，<strong>Moq / NSubstitute / FakeItEasy 都可以混用</strong>。下面看覆盖率怎么收集：
        </p>

        <div class="mb-4">
          <Code language="bash" :code="coverageCode" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          覆盖率回答的是「测试执行到了哪些行代码」，配置好 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">coverlet.collector</code> 后 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--collect:"XPlat Code Coverage"</code> 会输出 Cobertura XML，再用 ReportGenerator 生成 HTML 报告。看报告重点不是追 100%，而是找「核心分支完全没测到」。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="antiPatternsCode" title="Shop.Tests/AntiPatterns.cs" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>测试要像<strong>使用说明书</strong>一样描述行为——用业务语言命名、一个测试只测一个场景、数据具体可读、只 Mock 外部边界。补齐三类关键用例：<strong>正常路径</strong>、<strong>边界值</strong>（0、最大值、空集合、小数精度）、<strong>错误路径</strong>（非法参数、下游失败、超时/取消）。覆盖率当作雷达，不当 KPI。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>覆盖率命令里引号在 Git Bash / PowerShell / cmd 下表现不同。Git Bash 需要 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">--collect:"XPlat Code Coverage"</code> 保留引号；在 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">.csproj</code> 里持久化配置更省心：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">&lt;CollectCoverage&gt;true&lt;/CollectCoverage&gt;</code> 或直接跑 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet test --coverage</code>（.NET 9 的 Microsoft.Testing.Platform + coverlet 集成）。</p>
        </aside>
      </section>

      <!-- 10. 与 Go testing 对比 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          与 Go testing / table-driven test 对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          写过 Go 的话，你会发现两者的测试思想几乎一致：<strong>用表驱动把同一逻辑的多组用例写在一起</strong>。区别主要在「基础设施从哪来」：Go 把测试能力做进标准库和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">go test</code>，C# 则分成测试 SDK + 测试框架 + 断言库 + Mock 库的组合。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goCompareCode" title="shop/order_test.go" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# / xUnit</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">运行入口</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">go test ./...</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet test</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">测试声明</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">func TestXxx(t *testing.T)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Fact] / [Theory]</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">表驱动写法</td>
                <td class="px-4 py-2 border border-slate-200">切片字面量 + <code class="bg-slate-100 px-1 rounded text-xs font-mono">t.Run</code> 子测试</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Theory]</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">[MemberData]</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">断言</td>
                <td class="px-4 py-2 border border-slate-200">手写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">if got != want { t.Fatalf(...) }</code> 或 testify</td>
                <td class="px-4 py-2 border border-slate-200">内置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Assert.*</code> 全家桶</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Mock</td>
                <td class="px-4 py-2 border border-slate-200">手写 fake 实现接口，或 gomock/testify/mock</td>
                <td class="px-4 py-2 border border-slate-200">Moq / NSubstitute 运行时动态生成</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">依赖注入</td>
                <td class="px-4 py-2 border border-slate-200">构造函数手工传参（无官方容器）</td>
                <td class="px-4 py-2 border border-slate-200">Microsoft.Extensions.DependencyInjection 容器</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">时间控制</td>
                <td class="px-4 py-2 border border-slate-200">注入 <code class="bg-slate-100 px-1 rounded text-xs font-mono">now func() time.Time</code></td>
                <td class="px-4 py-2 border border-slate-200">注入 <code class="bg-slate-100 px-1 rounded text-xs font-mono">TimeProvider</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">[Theory] + [MemberData]</code> 就是 Go 的<strong>表驱动测试</strong>（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">tests := []struct{...}{...}</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">t.Run</code>）；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Assert.*</code> 对应手写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">if got != want { t.Fatalf(...) }</code>；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Moq</code> 对应 Go 里<strong>手写 fake struct 实现接口</strong>或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">go.uber.org/mock/gomock</code>。最大的理念差别：Go 推崇「小接口 + 手写 fake」，通常不需要动态 Mock 库；C# 接口成员多、事件/属性多，Moq 的动态代理能把 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Setup</code> 写得更省事，但也更容易 mock 过头。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          📝 小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>项目搭建</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet new xunit</code> 建测试工程，引用被测工程，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet test</code> 运行，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--filter</code> 精准跑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>[Fact] vs [Theory]</strong>：单场景用 Fact；同一规则多组数据用 Theory（InlineData 传常量，Decimal/复杂对象用 MemberData + TheoryData）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>AAA + 断言</strong>：Arrange-Act-Assert 三段清晰；用 Equal/True/Throws/ThrowsAsync；异步异常一定 await；浮点比较带精度。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可测试性设计</strong>：外部依赖抽象成接口 + 构造函数注入，测试里用 ServiceCollection 装配 Mock，生产用真实实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Moq 四板斧</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Mock&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Setup + ReturnsAsync</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">It.IsAny / It.Is</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Verify + Times</code>；只验证关键外部交互，不过度断言实现细节。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>隔离与可重复</strong>：xUnit 每个测试新实例、默认并行；用 TimeProvider 固定时间；拒绝 Sleep、共享状态、真实外部资源。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>覆盖率与反模式</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--collect:"XPlat Code Coverage"</code> 看漏测分支；避免巨型测试、断言实现细节、Mock 一切、依赖环境。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>和 Go 一脉相承</strong>：Theory ≈ table-driven test，Moq ≈ gomock/手写 fake，TimeProvider ≈ 注入 now 函数。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节我们要把这些代码真正<strong>打包交付</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet publish</code> 的框架依赖/自包含/单文件三种形态、Native AOT 的取舍，以及多阶段 Dockerfile 与 docker-compose 部署。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-7-6-ef-core'" text="← 上一节：Entity Framework Core 与数据库" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-7-8-deploy-docker'" text="下一节：发布、AOT 与 Docker 部署 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么写单元测试" },
  { id: "sec-2", name: "搭建 xUnit 项目" },
  { id: "sec-3", name: "Fact 与 AAA" },
  { id: "sec-4", name: "Theory 参数化测试" },
  { id: "sec-5", name: "Assert 断言家族" },
  { id: "sec-6", name: "接口与依赖注入" },
  { id: "sec-7", name: "Moq 入门" },
  { id: "sec-8", name: "测试隔离与可重复性" },
  { id: "sec-9", name: "框架对比与反模式" },
  { id: "sec-10", name: "与 Go testing 对比" },
  { id: "sec-11", name: "小结" },
]

const setupCode = `$ mkdir Shop && cd Shop
$ dotnet new sln -n Shop
$ dotnet new classlib -n Shop
$ dotnet new xunit -n Shop.Tests
$ dotnet sln add Shop/Shop.csproj Shop.Tests/Shop.Tests.csproj
$ dotnet add Shop.Tests/Shop.Tests.csproj reference Shop/Shop.csproj
$ cd Shop.Tests
$ dotnet add package Moq
$ dotnet add package Microsoft.Extensions.DependencyInjection

$ dotnet test
Test run for C:\\work\\Shop\\Shop.Tests\\bin\\Debug\\net9.0\\Shop.Tests.dll (.NETCoreApp,Version=v9.0)
VSTest version 17.12.0 (netcoreapp3.1)

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1, Duration: 25 ms - Shop.Tests.dll (net9.0)`

const orderCalculatorCode = `namespace Shop.Domain;

public sealed record OrderLine(string Sku, decimal UnitPrice, int Quantity);

public sealed class OrderCalculator
{
    public decimal CalculateTotal(IReadOnlyList<OrderLine> lines, decimal memberDiscountRate)
    {
        if (memberDiscountRate is < 0m or > 0.5m)
            throw new ArgumentOutOfRangeException(
                nameof(memberDiscountRate), "会员折扣率必须在 0 ~ 0.5 之间");

        var subtotal = lines.Sum(l => l.UnitPrice * l.Quantity);
        return Math.Round(subtotal * (1 - memberDiscountRate), 2, MidpointRounding.AwayFromZero);
    }
}`

const basicTestCode = `using Shop.Domain;
using Xunit;

namespace Shop.Tests;

public class OrderCalculatorTests
{
    // xUnit 会为每个测试方法 new 一个新的 OrderCalculatorTests，
    // 所以这里的字段不会在测试之间互相污染
    private readonly OrderCalculator _calc = new();

    [Fact]
    public void CalculateTotal_TwoLinesWithoutDiscount_ReturnsSubtotal()
    {
        // Arrange：准备输入
        var lines = new[]
        {
            new OrderLine("A-1", 19.90m, 2),
            new OrderLine("B-2", 5.00m, 1),
        };

        // Act：调用被测方法
        var total = _calc.CalculateTotal(lines, 0m);

        // Assert：验证结果（expected 在前，actual 在后）
        Assert.Equal(44.80m, total);
    }

    [Fact]
    public void CalculateTotal_TenPercentMemberDiscount_ReturnsRoundedTotal()
    {
        // Arrange
        var lines = new[] { new OrderLine("A-1", 19.90m, 2) };

        // Act
        var total = _calc.CalculateTotal(lines, 0.10m);

        // Assert: 39.80 * 0.9 = 35.82
        Assert.Equal(35.82m, total);
    }

    [Fact]
    public void CalculateTotal_InvalidDiscount_ThrowsArgumentOutOfRange()
    {
        // Arrange
        var lines = new[] { new OrderLine("A-1", 10m, 1) };

        // Act + Assert：断言异常类型，并拿到异常对象
        var ex = Assert.Throws<ArgumentOutOfRangeException>(
            () => _calc.CalculateTotal(lines, 0.8m));

        Assert.Contains("折扣率", ex.Message);
    }
}`

const basicTestOutput = `$ dotnet test

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     3, Skipped:     0, Total:     3, Duration: 48 ms - Shop.Tests.dll (net9.0)`

const theoryCode = `using Shop.Domain;
using Xunit;

namespace Shop.Tests;

public class OrderCalculatorTheoryTests
{
    private readonly OrderCalculator _calc = new();

    // InlineData 只能放编译期常量（int/string/bool/double 等）
    [Theory]
    [InlineData(-0.01)]
    [InlineData(0.51)]
    [InlineData(1.0)]
    public void CalculateTotal_OutOfRangeDiscount_Throws(double badRate)
    {
        var lines = new[] { new OrderLine("A-1", 10m, 1) };

        Assert.Throws<ArgumentOutOfRangeException>(
            () => _calc.CalculateTotal(lines, (decimal)badRate));
    }

    // 金额用 decimal，无法写进 InlineData（编译报错 CS0182），
    // 用 MemberData + TheoryData 传多组精确数据
    public static TheoryData<decimal, decimal, decimal> DiscountCases => new()
    {
        { 100m, 0.00m, 100.00m },
        { 100m, 0.10m, 90.00m },
        { 100m, 0.50m, 50.00m },
        { 99.99m, 0.15m, 84.99m },
    };

    [Theory]
    [MemberData(nameof(DiscountCases))]
    public void CalculateTotal_VariousDiscounts(decimal unitPrice, decimal rate, decimal expected)
    {
        var lines = new[] { new OrderLine("X-1", unitPrice, 1) };

        Assert.Equal(expected, _calc.CalculateTotal(lines, rate));
    }
}`

const theoryOutput = `$ dotnet test --filter "FullyQualifiedName~OrderCalculatorTheoryTests"

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     7, Skipped:     0, Total:     7, Duration: 41 ms - Shop.Tests.dll (net9.0)

# 7 条用例 = InlineData 3 条 + MemberData 4 条`

const assertShowcaseCode = `using Shop.Domain;
using Xunit;

namespace Shop.Tests;

public class AssertShowcase
{
    [Fact]
    public void EqualityAndBoolean()
    {
        Assert.Equal(44.80m, 44.8m);
        Assert.NotEqual(1, 2);
        Assert.True(1 + 1 == 2);
        Assert.False(1 > 2);
    }

    [Fact]
    public void NullAndString()
    {
        string? name = null;
        Assert.Null(name);
        Assert.NotNull("dotnet");
        Assert.Equal("unit-test", "UNIT-TEST".ToLowerInvariant());
        Assert.StartsWith("unit", "unit-test");
        Assert.Contains("test", "unit-test");
        Assert.Matches(@"^[a-z]+(-[a-z]+)+$", "unit-test");
    }

    [Fact]
    public void Collections()
    {
        var ids = new[] { 3, 1, 2 };

        Assert.Equal(3, ids.Length);
        Assert.Contains(2, ids);
        Assert.DoesNotContain(9, ids);
        Assert.All(ids, id => Assert.InRange(id, 1, 3));
        Assert.NotEmpty(ids);
        Assert.Empty(Array.Empty<int>());
    }

    [Fact]
    public async Task Exceptions()
    {
        var calc = new OrderCalculator();

        // 同步异常：直接传 lambda
        Assert.Throws<ArgumentOutOfRangeException>(
            () => calc.CalculateTotal(new[] { new OrderLine("A", 10m, 1) }, 0.9m));

        // 基类异常：ThrowsAny 接受派生类型
        var argEx = Assert.ThrowsAny<ArgumentException>(
            () => calc.CalculateTotal(new[] { new OrderLine("A", 10m, 1) }, -0.1m));
        Assert.Equal("memberDiscountRate", argEx.ParamName);

        // 异步异常：必须 await 返回的 Task
        var asyncEx = await Assert.ThrowsAsync<InvalidOperationException>(
            () => Task.FromException(new InvalidOperationException("boom")));
        Assert.Contains("boom", asyncEx.Message);
    }

    [Fact]
    public void FloatingPointAndRange()
    {
        // double 别直接 Equal，给精度（小数位）
        Assert.Equal(0.3, 0.1 + 0.2, precision: 12);

        var paidAt = DateTimeOffset.Parse("2026-01-15T08:00:00Z");
        Assert.InRange(paidAt,
            new DateTimeOffset(2026, 1, 1, 0, 0, 0, TimeSpan.Zero),
            new DateTimeOffset(2026, 12, 31, 0, 0, 0, TimeSpan.Zero));
    }
}`

const orderServiceCode = `namespace Shop.Domain;

public sealed class Order
{
    public Guid Id { get; }
    public decimal Amount { get; }
    public bool IsPaid { get; private set; }
    public string? TransactionId { get; private set; }
    public DateTimeOffset? PaidAt { get; private set; }

    public Order(Guid id, decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "订单金额必须大于 0");
        Id = id;
        Amount = amount;
    }

    public void MarkPaid(string transactionId, DateTimeOffset paidAt)
    {
        if (IsPaid)
            throw new InvalidOperationException("订单已支付，不能重复支付");
        IsPaid = true;
        TransactionId = transactionId;
        PaidAt = paidAt;
    }
}

public sealed record PaymentResult(bool Success, string? TransactionId, string? Error = null);

public interface IOrderRepository
{
    Task<Order?> FindByIdAsync(Guid id, CancellationToken ct = default);
    Task SaveAsync(Order order, CancellationToken ct = default);
}

public interface IPaymentGateway
{
    Task<PaymentResult> ChargeAsync(decimal amount, string cardToken, CancellationToken ct = default);
}

public sealed class PaymentFailedException(string message) : Exception(message);

public sealed class OrderService
{
    private readonly IOrderRepository _repo;
    private readonly IPaymentGateway _gateway;
    private readonly TimeProvider _clock;

    public OrderService(IOrderRepository repo, IPaymentGateway gateway, TimeProvider clock)
    {
        _repo = repo;
        _gateway = gateway;
        _clock = clock;
    }

    public async Task<Order> PayOrderAsync(Guid orderId, string cardToken, CancellationToken ct = default)
    {
        var order = await _repo.FindByIdAsync(orderId, ct)
            ?? throw new KeyNotFoundException($"订单 {orderId} 不存在");

        if (order.IsPaid)
            throw new InvalidOperationException("订单已支付，不能重复扣款");

        var result = await _gateway.ChargeAsync(order.Amount, cardToken, ct);
        if (!result.Success)
            throw new PaymentFailedException(result.Error ?? "支付失败");

        order.MarkPaid(result.TransactionId!, _clock.GetUtcNow());
        await _repo.SaveAsync(order, ct);
        return order;
    }
}`

const diRegistrationCode = `// 生产环境：在 DI 容器里把接口绑定到真实实现
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IOrderRepository, EfOrderRepository>();
builder.Services.AddScoped<IPaymentGateway, StripePaymentGateway>();
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddScoped<OrderService>();

var app = builder.Build();`

const diTestCode = `using Microsoft.Extensions.DependencyInjection;
using Moq;
using Shop.Domain;
using Xunit;

namespace Shop.Tests;

public class OrderServiceDiTests
{
    private static readonly Guid OrderId = Guid.Parse("11111111-1111-1111-1111-111111111111");

    [Fact]
    public async Task PayOrderAsync_ResolvedFromContainer_UsesMockedDependencies()
    {
        // Arrange：准备 Mock 对象
        var order = new Order(OrderId, 88m);
        var repo = new Mock<IOrderRepository>();
        repo.Setup(r => r.FindByIdAsync(OrderId, It.IsAny<CancellationToken>()))
            .ReturnsAsync(order);

        var gateway = new Mock<IPaymentGateway>();
        gateway.Setup(g => g.ChargeAsync(88m, "tok_visa", It.IsAny<CancellationToken>()))
               .ReturnsAsync(new PaymentResult(true, "tx_002"));

        // 用真实的 DI 容器装配，只替换外部依赖
        var services = new ServiceCollection();
        services.AddSingleton(repo.Object);
        services.AddSingleton(gateway.Object);
        services.AddSingleton<TimeProvider>(new FixedClock(new DateTimeOffset(2026, 1, 15, 8, 0, 0, TimeSpan.Zero)));
        services.AddScoped<OrderService>();

        await using var provider = services.BuildServiceProvider();
        using var scope = provider.CreateScope();
        var sut = scope.ServiceProvider.GetRequiredService<OrderService>();

        // Act
        var paid = await sut.PayOrderAsync(OrderId, "tok_visa");

        // Assert
        Assert.Equal("tx_002", paid.TransactionId);
        repo.Verify(r => r.SaveAsync(paid, It.IsAny<CancellationToken>()), Times.Once);
    }

    private sealed class FixedClock(DateTimeOffset now) : TimeProvider
    {
        public override DateTimeOffset GetUtcNow() => now;
    }
}`

const diTestOutput = `$ dotnet test --filter "FullyQualifiedName~OrderServiceDiTests"

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1, Duration: 37 ms - Shop.Tests.dll (net9.0)`

const moqTestsCode = `using Moq;
using Shop.Domain;
using Xunit;

namespace Shop.Tests;

public class OrderServiceTests
{
    private static readonly Guid OrderId = Guid.Parse("11111111-1111-1111-1111-111111111111");

    // 每个测试方法都会拿到一份全新的 Mock 实例
    private readonly Mock<IOrderRepository> _repo = new();
    private readonly Mock<IPaymentGateway> _gateway = new();
    private readonly FixedClock _clock = new(new DateTimeOffset(2026, 1, 15, 8, 0, 0, TimeSpan.Zero));

    private OrderService CreateSut() => new(_repo.Object, _gateway.Object, _clock);

    [Fact]
    public async Task PayOrderAsync_Success_MarksPaidAndSavesOnce()
    {
        // Arrange：仓储能找到订单；网关扣款成功
        var order = new Order(OrderId, 120m);
        _repo.Setup(r => r.FindByIdAsync(OrderId, It.IsAny<CancellationToken>()))
             .ReturnsAsync(order);
        _gateway.Setup(g => g.ChargeAsync(120m, "tok_visa", It.IsAny<CancellationToken>()))
                .ReturnsAsync(new PaymentResult(true, "tx_001"));

        // Act
        var result = await CreateSut().PayOrderAsync(OrderId, "tok_visa");

        // Assert：状态 + 外部交互
        Assert.True(result.IsPaid);
        Assert.Equal("tx_001", result.TransactionId);
        Assert.Equal(_clock.GetUtcNow(), result.PaidAt!.Value);
        _repo.Verify(r => r.SaveAsync(order, It.IsAny<CancellationToken>()), Times.Once);
        _gateway.Verify(g => g.ChargeAsync(120m, "tok_visa", It.IsAny<CancellationToken>()), Times.Once);
    }

    [Fact]
    public async Task PayOrderAsync_GatewayDeclined_ThrowsAndDoesNotSave()
    {
        // Arrange
        var order = new Order(OrderId, 120m);
        _repo.Setup(r => r.FindByIdAsync(OrderId, It.IsAny<CancellationToken>()))
             .ReturnsAsync(order);
        _gateway.Setup(g => g.ChargeAsync(It.IsAny<decimal>(), It.IsAny<string>(), It.IsAny<CancellationToken>()))
                .ReturnsAsync(new PaymentResult(false, null, "余额不足"));

        // Act & Assert
        var ex = await Assert.ThrowsAsync<PaymentFailedException>(
            () => CreateSut().PayOrderAsync(OrderId, "tok_bad"));

        Assert.Contains("余额不足", ex.Message);
        Assert.False(order.IsPaid);
        // 扣款失败绝不能写脏数据：保存一次都不该发生
        _repo.Verify(r => r.SaveAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()), Times.Never);
    }

    [Fact]
    public async Task PayOrderAsync_OrderNotFound_ThrowsAndNeverCharges()
    {
        // Arrange：仓储返回 null
        _repo.Setup(r => r.FindByIdAsync(OrderId, It.IsAny<CancellationToken>()))
             .ReturnsAsync((Order?)null);

        // Act & Assert
        await Assert.ThrowsAsync<KeyNotFoundException>(
            () => CreateSut().PayOrderAsync(OrderId, "tok_visa"));

        // 订单都找不到，就不该调用支付网关
        _gateway.Verify(
            g => g.ChargeAsync(It.IsAny<decimal>(), It.IsAny<string>(), It.IsAny<CancellationToken>()),
            Times.Never);
    }

    [Fact]
    public async Task PayOrderAsync_AlreadyPaid_ThrowsAndNeverCharges()
    {
        // Arrange：订单已支付
        var order = new Order(OrderId, 120m);
        order.MarkPaid("tx_old", _clock.GetUtcNow());
        _repo.Setup(r => r.FindByIdAsync(OrderId, It.IsAny<CancellationToken>()))
             .ReturnsAsync(order);

        // Act & Assert
        await Assert.ThrowsAsync<InvalidOperationException>(
            () => CreateSut().PayOrderAsync(OrderId, "tok_visa"));

        // 防重复扣款：网关一次都不能调
        _gateway.Verify(
            g => g.ChargeAsync(It.IsAny<decimal>(), It.IsAny<string>(), It.IsAny<CancellationToken>()),
            Times.Never);
        _repo.Verify(r => r.SaveAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()), Times.Never);
    }

    private sealed class FixedClock(DateTimeOffset now) : TimeProvider
    {
        public override DateTimeOffset GetUtcNow() => now;
    }
}`

const moqTestOutput = `$ dotnet test

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     4, Skipped:     0, Total:     4, Duration: 112 ms - Shop.Tests.dll (net9.0)`

const isolationCode = `using Moq;
using Shop.Domain;
using Xunit;

namespace Shop.Tests;

public class OrderServiceClockTests
{
    private static readonly Guid OrderId = Guid.Parse("22222222-2222-2222-2222-222222222222");

    [Fact]
    public async Task PayOrderAsync_RecordsPaidAtFromInjectedClock()
    {
        // 不依赖 DateTime.Now：注入固定时钟，任何时间、任何机器运行结果完全一样
        var fixedNow = new DateTimeOffset(2026, 1, 15, 8, 0, 0, TimeSpan.Zero);
        var order = new Order(OrderId, 66m);

        var repo = new Mock<IOrderRepository>();
        repo.Setup(r => r.FindByIdAsync(OrderId, It.IsAny<CancellationToken>()))
            .ReturnsAsync(order);

        var gateway = new Mock<IPaymentGateway>();
        gateway.Setup(g => g.ChargeAsync(66m, It.IsAny<string>(), It.IsAny<CancellationToken>()))
               .ReturnsAsync(new PaymentResult(true, "tx_003"));

        var sut = new OrderService(repo.Object, gateway.Object, new FixedClock(fixedNow));

        var result = await sut.PayOrderAsync(OrderId, "tok_visa");

        Assert.Equal(fixedNow, result.PaidAt!.Value);
    }
}

internal sealed class FixedClock(DateTimeOffset now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => now;
}`

const isolationOutput = `$ dotnet test --filter "FullyQualifiedName~OrderServiceClockTests"

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1, Duration: 31 ms - Shop.Tests.dll (net9.0)`

const coverageCode = `# 模板已自带 coverlet.collector；若没有则先安装：
$ dotnet add package coverlet.collector

# 运行测试并收集覆盖率（输出到 TestResults/ 下的 cobertura.xml）
$ dotnet test --collect:"XPlat Code Coverage"

Attachments:
  C:\\work\\Shop\\Shop.Tests\\TestResults\\a1b2c3d4\\coverage.cobertura.xml

# 可选：生成 HTML 报告（需要全局安装 reportgenerator 工具）
$ dotnet tool install -g dotnet-reportgenerator-globaltool
$ reportgenerator -reports:TestResults/**/coverage.cobertura.xml -targetdir:coveragereport -reporttypes:Html
# 打开 coveragereport/index.html 查看每个类的行覆盖率、分支覆盖率`

const antiPatternsCode = `// ❌ 反模式 1：一个测试塞 10 个断言，失败时不知道哪条规则坏了
[Fact]
public void EverythingWorks()
{
    var calc = new OrderCalculator();
    Assert.Equal(100m, calc.CalculateTotal(new[] { new OrderLine("A", 100m, 1) }, 0m));
    Assert.Equal(90m, calc.CalculateTotal(new[] { new OrderLine("A", 100m, 1) }, 0.1m));
    Assert.Equal(0m, calc.CalculateTotal(Array.Empty<OrderLine>(), 0.5m));
    // ... 再堆 7 条，任何一条挂了整个测试一起红
}

// ❌ 反模式 2：用 Sleep / 真实时间 / 真实网络，结果不可重复
[Fact]
public async Task Flaky()
{
    await Task.Delay(1000);              // 机器慢一点就失败
    Assert.True(DateTime.Now.Year >= 2024); // 换个时区/年份可能就挂
}

// ❌ 反模式 3：断言实现细节——行为没变但测试挂了
_repo.Verify(r => r.FindByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>()), Times.Exactly(2));
// 把两次查询合并成一次（加个缓存）→ 行为更好了，测试却失败

// ❌ 反模式 4：Mock 一切，包括没有外部依赖的值对象
// var line = new Mock<OrderLine>();  // record 不可变、无副作用，直接 new 即可

// ✅ 正确：一个测试一条规则，名字写清场景和预期，只验证关键行为
[Fact]
public void CalculateTotal_EmptyOrder_ReturnsZero()
{
    var calc = new OrderCalculator();
    Assert.Equal(0m, calc.CalculateTotal(Array.Empty<OrderLine>(), 0.5m));
}`

const goCompareCode = `package shop

import (
	"math"
	"testing"
)

type orderLine struct {
	Sku       string
	UnitPrice float64
	Quantity  int
}

func calcTotal(lines []orderLine, discount float64) float64 {
	var subtotal float64
	for _, l := range lines {
		subtotal += l.UnitPrice * float64(l.Quantity)
	}
	return math.Round(subtotal*(1-discount)*100) / 100
}

// 表驱动测试：相当于 C# 的 [Theory] + [MemberData]
func TestCalcTotal(t *testing.T) {
	tests := []struct {
		name     string
		lines    []orderLine
		discount float64
		want     float64
	}{
		{"无折扣", []orderLine{{"A-1", 19.90, 2}, {"B-2", 5.00, 1}}, 0, 44.80},
		{"9折", []orderLine{{"A-1", 100, 1}}, 0.1, 90},
		{"半折单行", []orderLine{{"X-1", 99.99, 1}}, 0.15, 84.99},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := calcTotal(tt.lines, tt.discount)
			if math.Abs(got-tt.want) > 1e-9 {
				t.Fatalf("calcTotal() = %.2f, want %.2f", got, tt.want)
			}
		})
	}
}

// 运行：go test ./... -run TestCalcTotal -v
// === RUN   TestCalcTotal/无折扣
// --- PASS: TestCalcTotal (0.00s)
//     --- PASS: TestCalcTotal/无折扣 (0.00s)
//     --- PASS: TestCalcTotal/9折 (0.00s)
//     --- PASS: TestCalcTotal/半折单行 (0.00s)
// PASS`
</script>

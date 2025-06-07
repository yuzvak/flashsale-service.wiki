<h1 class="text-2xl font-bold mt-1 text-text-100" level="1">Flash Sale Microservice</h1>
<p class="whitespace-normal break-words">Welcome to the <strong>Flash Sale Microservice</strong> documentation - a high-performance, production-grade Go service designed to handle massive traffic spikes during hourly flash sales.</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🎯 Overview</h2>
<p class="whitespace-normal break-words">This microservice implements a robust flash sale system that can handle <strong>10,000 items per hour</strong> with high concurrency and strict consistency guarantees. Built with Go's standard library and following Domain-Driven Design principles, it's optimized for maximum throughput while preventing overselling.</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">⚡ Key Features</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>High Throughput</strong>: Designed to handle thousands of concurrent requests</li>
<li class="whitespace-normal break-words" index="1"><strong>Atomic Operations</strong>: Prevents overselling with strict consistency guarantees</li>
<li class="whitespace-normal break-words" index="2"><strong>No Reservations</strong>: Items are only reserved during the actual purchase moment</li>
<li class="whitespace-normal break-words" index="3"><strong>Analytics Ready</strong>: All checkout attempts are logged for business intelligence</li>
<li class="whitespace-normal break-words" index="4"><strong>Zero Dependencies</strong>: Built with Go standard library only (minimal external deps)</li>
<li class="whitespace-normal break-words" index="5"><strong>Production Ready</strong>: Comprehensive monitoring, logging, and error handling</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🏗️ Architecture</h2>
<p class="whitespace-normal break-words">The service follows <strong>Domain-Driven Design (DDD)</strong> principles with clean separation of concerns:</p>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre-wrap; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>├── domain/          # Pure business logic (no external dependencies)
</span></span><span>├── application/     # Use cases and application services
</span><span>├── infrastructure/  # External concerns (DB, HTTP, Redis, etc.)
</span><span>└── pkg/            # Shared utilities and helpers</span></code></pre></div></div></pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🚀 Quick Start</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Prerequisites</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Go 1.24+</li>
<li class="whitespace-normal break-words" index="1">Docker &amp; Docker Compose</li>
<li class="whitespace-normal break-words" index="2">PostgreSQL 15+</li>
<li class="whitespace-normal break-words" index="3">Redis 7+</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Running the Service</h3>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">bash</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># Clone the repository</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">git</span><span> clone </span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>repository-url</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(209, 154, 102);">cd</span><span> flash-sale-service
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># Start with Docker Compose</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">docker-compose</span><span> up -d
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># Or build and run manually</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">make</span><span> build
</span></span><span>./flashsale</span></code></pre></div></div></pre>
<p class="whitespace-normal break-words">The service will be available at <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">http://localhost:8080</code></p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">📊 Performance Characteristics</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Target RPS</strong>: 10,000+ requests per second</li>
<li class="whitespace-normal break-words" index="1"><strong>Sale Duration</strong>: 1 hour per sale</li>
<li class="whitespace-normal break-words" index="2"><strong>Items Per Sale</strong>: 10,000 unique items</li>
<li class="whitespace-normal break-words" index="3"><strong>User Limit</strong>: 10 items per user per sale</li>
<li class="whitespace-normal break-words" index="4"><strong>Response Time</strong>: Sub-100ms for checkout, sub-200ms for purchase</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🔗 API Endpoints</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Core Endpoints</h3>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Method | Endpoint | Description
-- | -- | --
POST | /checkout?user_id={id}&item_id={id} | Add item to user's checkout
POST | /purchase?code={checkout_code} | Execute purchase with checkout code
GET | /sales/active | Get current active sale
GET | /sales/{id}/items | List items for a specific sale

</pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🛡️ Business Rules</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Sale Mechanics</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Duration</strong>: Each sale lasts exactly 1 hour</li>
<li class="whitespace-normal break-words" index="1"><strong>Items</strong>: 10,000 unique items generated per sale</li>
<li class="whitespace-normal break-words" index="2"><strong>Global Limit</strong>: Maximum 10,000 items can be sold per sale</li>
<li class="whitespace-normal break-words" index="3"><strong>User Limit</strong>: Each user can purchase maximum 10 items per sale</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Checkout Process</h3>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">User adds items to checkout (no reservation)</li>
<li class="whitespace-normal break-words" index="1">System generates/reuses unique checkout code</li>
<li class="whitespace-normal break-words" index="2">User can add up to 10 items before purchasing</li>
<li class="whitespace-normal break-words" index="3">All checkout attempts are logged for analytics</li>
</ol>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Purchase Process</h3>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">User submits checkout code for purchase</li>
<li class="whitespace-normal break-words" index="1">System atomically attempts to purchase all items</li>
<li class="whitespace-normal break-words" index="2">Already-sold items are reported in response</li>
<li class="whitespace-normal break-words" index="3">Successful purchases are immediately committed</li>
</ol>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🔧 Technology Stack</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Core Technologies</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Language</strong>: Go 1.21+ (standard library only)</li>
<li class="whitespace-normal break-words" index="1"><strong>Database</strong>: PostgreSQL 15+ with connection pooling</li>
<li class="whitespace-normal break-words" index="2"><strong>Cache</strong>: Redis 7+ for distributed state and atomic operations</li>
<li class="whitespace-normal break-words" index="3"><strong>Deployment</strong>: Docker with multi-stage builds</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Key Design Decisions</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>No Web Frameworks</strong>: Pure <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">net/http</code> for maximum performance</li>
<li class="whitespace-normal break-words" index="1"><strong>No ORM</strong>: Direct SQL with <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">database/sql</code> and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">pgx</code> driver</li>
<li class="whitespace-normal break-words" index="2"><strong>Minimal Dependencies</strong>: Only essential libraries (postgres driver, redis client, prometheus)</li>
<li class="whitespace-normal break-words" index="3"><strong>Bloom Filters</strong>: Fast rejection of already-sold items</li>
<li class="whitespace-normal break-words" index="4"><strong>Lua Scripts</strong>: Atomic Redis operations for consistency</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">📈 Monitoring &amp; Observability</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Metrics (Prometheus)</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Request latency histograms (P50, P95, P99)</li>
<li class="whitespace-normal break-words" index="1">Throughput counters (requests/second)</li>
<li class="whitespace-normal break-words" index="2">Error rates by type and endpoint</li>
<li class="whitespace-normal break-words" index="3">Business metrics (items sold, checkout attempts)</li>
<li class="whitespace-normal break-words" index="4">Database and Redis performance metrics</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Health Checks</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/health</code> - Service liveness and dependency status</li>
<li class="whitespace-normal break-words" index="1"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/metrics</code> - Prometheus metrics endpoint</li>
<li class="whitespace-normal break-words" index="2">Database connection monitoring</li>
<li class="whitespace-normal break-words" index="3">Redis connectivity and performance</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Logging</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Structured JSON logging with correlation IDs</li>
<li class="whitespace-normal break-words" index="1">Request/response logging with performance metrics</li>
<li class="whitespace-normal break-words" index="2">Error tracking with full context</li>
<li class="whitespace-normal break-words" index="3">Business event logging for analytics</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🧪 Testing</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Load Testing</h3>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">bash</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># Light load test</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">make</span><span> load-test-light
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># Heavy load test  </span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">make</span><span> load-test-heavy
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># Stress test</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">make</span><span> load-test-stress
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># Realistic user behavior simulation</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">make</span><span> realistic-test</span></span></code></pre></div></div></pre>
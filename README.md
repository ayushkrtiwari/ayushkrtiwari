<!-- HEADER BANNER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:1E293B&height=195&section=header&text=Ayush%20Kumar%20Tiwari&fontSize=42&fontColor=38BDF8&animation=fadeIn&fontAlignY=34&desc=Distributed%20Systems%20%7C%20Low-Latency%20C%2B%2B17%20%7C%20Cloud-Native%20Security&descAlignY=57&descSize=16" width="100%" />

  <!-- SOCIAL, COMPETITIVE CODING & LIVE DEPLOYMENT BADGES -->
  <p>
    <a href="https://www.linkedin.com/in/ayush-kumar-tiwari-72086728b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="mailto:tiwariayush4373@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
    <a href="https://codeforces.com/profile/ayushtiwari123"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces"/></a>
    <a href="https://www.codechef.com/users/iamayushias"><img src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef"/></a>
    <a href="https://cpduel.dev"><img src="https://img.shields.io/badge/CodeDuel-0F172A?style=for-the-badge&logo=googlechrome&logoColor=38BDF8" alt="CodeDuel Live"/></a>
    <a href="https://ctf.hackelite.app"><img src="https://img.shields.io/badge/CodeIntrusion-0F172A?style=for-the-badge&logo=kalilinux&logoColor=38BDF8" alt="CodeIntrusion Live"/></a>
  </p>

  <!-- 6-SECOND IMPACT METRICS STRIP -->
  <p>
    <code><b>ICPC</b> Asia West Regionalist</code> ·
    <code><b>Jane Street</b> Ascent Semi-Finalist (#57)</code> ·
    <code><b>85 ns</b> C++17 Order Book (11.78M ops/s)</code> ·
    <code><b>1,000 VUs</b> Distributed Arena (p50 &lt; 500ms)</code> ·
    <code><b>500+ Global Users</b> 48h Cloud CTF</code>
  </p>
</div>

---

### Engineering Philosophy & Overview
Computer Science & Engineering undergrad at **[IIIT Bhagalpur](https://www.iiitbh.ac.in/) (2023–2027)** focused on building **production-grade distributed backends, sub-100ns C++17 systems, and isolated cloud infrastructure**. I approach engineering from first principles—eliminating bottlenecks through lock-free concurrency, cache-aligned memory layouts, write-behind caching, idempotent state machines, and automated IaC.

- **Distributed Systems & High-Throughput Backends:** Multi-process NestJS/Node.js architectures, Kafka event pipelines, Redis Pub/Sub & distributed locks (`SET NX EX`), BullMQ delayed-job state machines, and Kubernetes HPA autoscaling
- **Low-Latency Systems & Quantitative C++:** Cache-line aligned lock-free SPSC ring buffers (`acquire/release` atomics), custom `std::pmr` arena/slab allocators, intrusive data structures, Win32 I/O Completion Ports, and multithreaded stochastic Monte Carlo engines
- **Cloud Native, Security & DevOps:** Ephemeral AWS EC2 sandbox orchestration, serverless Lambda portability, HashiCorp Packer golden AMIs, OpenTelemetry distributed tracing, and full-stack RBAC/OAuth hardening

---

### Deep-Dive Engineering Projects

#### 1. [CodeDuel](https://cpduel.dev) ([GitHub](https://github.com/ayushkrtiwari/code-duel)) — Distributed Real-Time 1v1 Coding & Tournament Platform
`TypeScript` · `NestJS` · `Next.js 16` · `React 19` · `PostgreSQL (Prisma)` · `Redis` · `Kafka` · `BullMQ` · `Socket.IO` · `Kubernetes` · `OpenTelemetry` · `Prometheus` · `Sentry` · `Docker` · `pnpm Monorepo`

*Collaborated with 8-member engineering team to architect and ship **[cpduel.dev](https://cpduel.dev)**, a horizontally scalable real-time competitive programming arena and multi-round elimination tournament engine.*

- **Microservice & Process Decoupling:** Split the real-time NestJS API/WebSocket gateway, BullMQ code-execution workers (`concurrency: 5`), and standalone Kafka matchmaking consumer into independent processes, isolating CPU-bound evaluation from low-latency socket I/O and sustaining **p50 < 500 ms latency**, **p95 < 800 ms latency**, and **< 1% error rate** under **1,000 concurrent virtual users** in `k6` and `Artillery` load tests.
- **Horizontal WebSocket Scaling:** Eliminated single-node sticky-session bottlenecks across Socket.IO replicas using `@socket.io/redis-adapter` with dedicated pub/sub clients, cross-node `fetchSockets()` presence verification, and a Redis `match-events` channel bridging async worker completions back to connected clients.
- **Event-Driven ELO Matchmaking & Async Orchestration:** Built a `kafkajs` matchmaking pipeline (`matchmaking.requests` topic keyed by `userId`) paired with a 2-second polling loop over Redis Sorted Sets that dynamically widens ELO search windows (`±200` initial range, expanding `+50` ELO every 10s up to a 10m TTL). Orchestrated multi-round `log2(N)` elimination tournaments and 60s disconnect grace periods using BullMQ delayed-job state machines with deterministic job IDs (for idempotent reconnect cancellation), exponential backoff retries, and Judge0 batch polling (`/submissions/batch`).
- **Write-Behind Caching & Concurrency Control:** Eliminated PostgreSQL write contention during live matches by buffering active match states, submission counters, and live opponent code snapshots in Redis Hashes, flushing finalized match results and ELO deltas atomically at match end via `prisma.$transaction` blocks and idempotent `createMany({ skipDuplicates: true })`. Prevented duplicate round eliminations across replicas using TTL-bounded Redis `SET NX EX` distributed locks and served `O(log N)` composite-score ZSET tournament leaderboards alongside SHA-256 execution result caching (3600s TTL).
- **Server-Authoritative Match Mechanics & Security:** Built a speed/difficulty-weighted ELO rating engine (`0.8x–1.2x` difficulty multipliers + dynamic solve-speed bonuses) and client-side `requestAnimationFrame` deadline interpolation synced via authoritative `timer_sync` events. Hardened dual Next.js 16 / React 19 apps (Monaco Editor arena & RBAC admin console) with Google/GitHub OAuth 2.0, dual JWT access/refresh rotation, 5-tier RBAC guards, Cloudflare Turnstile bot verification, 60s MD5 submission deduplication, and timing-safe HMAC-SHA256 Razorpay webhook verification.
- **Observability, Kubernetes & Local CI Parity:** Instrumented distributed traces and metrics via OpenTelemetry (`OTLPTraceExporter`), Prometheus (`/metrics` custom histograms/gauges), and Sentry with graceful `SIGINT`/`SIGTERM` connection draining. Deployed on Kubernetes with `HorizontalPodAutoscaler` (`2–10` worker replicas on CPU/memory thresholds), pruned multi-stage Docker builds (`pnpm deploy`), GitHub Actions service-backed CI, and Husky pre-push local CI parity gates.

---

#### 2. [CodeIntrusion](https://ctf.hackelite.app) ([GitHub](https://github.com/ayushkrtiwari/Code-Intrusion-Backend)) — Cloud-Native CTF & Ephemeral Sandbox Platform
`Node.js` · `Express 5` · `PostgreSQL (Sequelize)` · `AWS (EC2, Lambda, API Gateway, CloudFormation, SAM, S3)` · `HashiCorp Packer` · `GitHub Actions` · `JWT`

*Architected and live-hosted **[ctf.hackelite.app](https://ctf.hackelite.app)** for 48 consecutive hours supporting 500+ participants (including international competitors) without control-plane throttling or orphaned VMs.*

- **On-Demand Ephemeral EC2 Sandbox Orchestration:** Engineered a per-user challenge environment provisioner using AWS SDK v3 (`RunInstancesCommand`, `TerminateInstancesCommand` in `ap-south-1`) that dynamically launches tagged `t2.nano` instances with challenge-specific AMIs and Security Groups. Enforced idempotent launch reuse (returning existing `PENDING`/`RUNNING` instances instead of spawning duplicates), a hard 2-instance per-user concurrency quota, and time-bounded 1-hour leases with gated `<= 30-minute` TTL extensions.
- **Two-Tier EC2 Lifecycle Sync & Dual-Compute Portability:** Prevented AWS `DescribeInstancesCommand` rate-limit throttling by separating lazy AWS state-reconciliation polling (for `PENDING` instances) from zero-AWS-API PostgreSQL status reads. Wrapped the Express 5 application with `serverless-http` to support zero-code-change deployment across both AWS Lambda (`nodejs24.x` behind API Gateway `/{proxy+}`) and EC2/ALB hosts.
- **Relational Integrity, Concurrency Guards & N+1 Query Elimination:** Modeled a normalized 6-table PostgreSQL schema with 13 reversible Sequelize migrations, ENUM state machines, and composite unique constraints (`unique_user_question` paired with atomic `findOrCreate`) to prevent race-condition duplicate flag awards under concurrent submissions. Reduced challenge-list queries from `O(N)` to `O(1)` via `Op.in` batching and pushed multi-criteria `SUM`/`COUNT(DISTINCT)` tie-broken leaderboard pagination into SQL.
- **Immutable Golden AMIs & Multi-Environment CI/CD:** Built a GitHub Actions + AWS SAM (`CloudFormation` + S3 artifact staging) pipeline for serverless deployments alongside a HashiCorp Packer pipeline (`Amazon Linux 2023`) that pre-bakes Node.js, `pm2`, dependencies, and a self-healing `systemd` (`Restart=always`) service unit into golden AMIs to eliminate auto-scaling boot drift.
- **Contest Governance & Network Isolation:** Isolated intentionally vulnerable CTF machines against lateral movement using per-challenge AWS Security Groups, enforced strict competition start/end lockouts (`403` post-contest), and prevented flag/PII leakage via stateless 32h HS256 JWTs, `bcryptjs` hashing, and strict SQL field projections.

---

#### 3. [Real-Time Order Matching Engine](https://github.com/ayushkrtiwari?tab=repositories&q=order) — Ultra-Low-Latency C++17 Limit Order Book
`C++17` · `STL` · `Lock-Free Concurrency` · `Atomics` · `Custom Allocators` · `CMake` · `GoogleTest` · `ASan/UBSan` · `GCC (-O3, LTO) / MSVC`

*Engineered an institutional-style C++17 limit order book supporting limit, market, cancel, and modify operations with deterministic sub-100ns execution latency.*

- **Pluggable Order Book Architectures (Strategy Pattern):** Designed three interchangeable matching engines behind a unified `IOrderBook` interface to benchmark memory-layout trade-offs:
  1. Pointer-based `std::map` + `std::list` baseline
  2. Slab `ObjectPool` allocator with intrusive FIFO doubly-linked lists and an open-addressed `FlatHashMap`
  3. **32-byte cache-packed flat arrays** with `uint64_t` active-level bitsets and index-based intrusive FIFO queues
- **Sub-100ns Throughput & Latency Benchmarks:** Cut mean per-operation cost from **281 ns to 85 ns (3.27x speedup)** on a 2-million-order workload under GCC 16.2 (`-O3`, LTO), sustaining **11.78M orders/sec** with **p50 = 87.5 ns** and **p99 = 218.8–300 ns** (and up to **28M orders/sec / 35 ns** in isolated in-memory benchmarks).
- **Lock-Free SPSC Ring Buffer & Deterministic Verification:** Decoupled gateway and matching threads using a cache-line aligned, lock-free Single-Producer Single-Consumer (SPSC) ring buffer built on `std::atomic` `acquire`/`release` memory ordering (**4.11M ops/sec**). Verified correctness across **76 parameterized GoogleTest cases**, SPSC stress tests, and seeded randomized differential tests with zero AddressSanitizer/UndefinedBehaviorSanitizer errors.

---

#### 4. [Multithreaded Quantitative Options Pricing Library](https://github.com/ayushkrtiwari?tab=repositories&q=option) — Header-Only C++17 Engine
`C++17` · `Header-Only` · `std::thread` · `Custom Thread Pool` · `SIMD / PRNG` · `Numerical Methods` · `CMake` · `GoogleTest`

*Built a zero-dependency, header-only C++17 quantitative derivatives pricing library implementing analytical, lattice, and parallel stochastic models behind a Factory interface.*

- **Comprehensive Derivatives & Volatility Models:** Implemented closed-form Black-Scholes-Merton pricing, full analytical Greeks ($\Delta, \Gamma, \mathcal{V}, \Theta, \rho$), safeguarded hybrid Newton-Raphson + bisection implied volatility solvers, and `O(N)`-space binomial trees supporting both European and early-exercise American options.
- **High-Throughput Parallel Monte Carlo Simulation:** Accelerated antithetic variate Monte Carlo pricing using a custom `std::thread` worker pool, thread-local `xoshiro256++` PRNGs, and a 128-layer Ziggurat normal distribution generator—scaling from **104.8M to 792.6M paths/sec (7.57x speedup)** on 12 threads (**679.0M paths/sec** on 8 threads, **2.44x faster** than Box-Muller) and pricing an option in **49 ns**.
- **Mathematical Verification Suite:** Validated numerical stability via GoogleTest suites checking convergence against closed-form analytical solutions, finite-difference Greeks, American early-exercise bounds, and put-call parity invariants.

---

#### 5. [Concurrent File Indexer for Windows](https://github.com/ayushkrtiwari?tab=repositories&q=file) & [HFT Latency Challenge Systems](https://github.com/ayushkrtiwari?tab=repositories)
`C++17` · `Win32 API (IOCP, SRWLOCK)` · `std::pmr` · `WinDbg` · `Cache-Aware Data Structures`

- **Win32 IOCP Concurrent File Search Engine:** Built a high-throughput Windows filesystem indexer utilizing an asynchronous thread pool backed by **I/O Completion Ports (IOCP)** and an `SRWLOCK`-synchronized concurrent index—indexing **1M+ files in under 40 seconds (5x faster** than single-threaded traversal) and verified race-free with WinDbg.
- **HFT University Latency Challenge (2.3x Speedup):** Optimized a real-time Best Price Tracker limit order book benchmark from `633 cycles/op` down to **`278 cycles/op` (2.3x)** via custom memory management, polymorphic memory resources (`std::pmr`), and cache-friendly data layouts.

---

### Complete Technical Arsenal

| Category | Technologies, Internals & Tooling |
| :--- | :--- |
| **Programming Languages** | ![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) |
| **Low-Latency C++ & Systems** | `STL` · `Templates & RAII` · `Move Semantics` · `std::pmr (Custom Allocators)` · `Intrusive Data Structures` · `Cache-Line Alignment` · `std::thread & Futures` · `Mutexes & SRWLOCK` · `std::atomic & Memory Ordering` · `Lock-Free SPSC Queues` · `Thread Pools` · `IPC (Pipes, Shared Memory, Sockets)` · `Win32 API & IOCP` |
| **Compilers, Debuggers & Profilers** | `GCC (-O3, LTO)` · `MSVC` · `CMake` · `GDB` · `WinDbg` · `AddressSanitizer (ASan)` · `UndefinedBehaviorSanitizer (UBSan)` · `Linux perf` · `Flamegraphs` · `GoogleTest` |
| **Backend & Distributed Systems** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Express](https://img.shields.io/badge/Express%205-000000?style=flat-square&logo=express&logoColor=white) ![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white) `BullMQ` · `Microservices` · `Event-Driven Architecture` · `Saga & Strategy/Factory Patterns` · `REST APIs` · `OAuth 2.0` · `JWT Rotation` · `RBAC` |
| **Databases, ORMs & Caching** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) `Sequelize` · `Composite Indexing` · `Query Tuning` · `ACID Transactions` · `Write-Behind Caching` · `Redis Sorted Sets (ZSET)` · `Distributed Locks (SET NX EX)` · `Pub/Sub` |
| **Frontend & AI Orchestration** | ![React](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) `Monaco Editor` · `LangChain` · `LangGraph` |
| **Cloud, IaC, DevOps & Testing** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white) `AWS (EC2, Lambda, API Gateway, CloudFormation, SAM, S3)` · `HashiCorp Packer` · `systemd` · `pm2` · `Prometheus` · `Sentry` · `k6` · `Artillery` · `Playwright` · `pnpm Monorepo` |
| **Quantitative Finance & Security** | `Black-Scholes-Merton` · `Analytical Greeks` · `Implied Volatility` · `Antithetic Monte Carlo` · `Binomial Trees` · `Order Book Microstructure` · `Alpha Research & Backtesting` · `Nmap` · `Nessus` · `Metasploit` · `ASLR & Binary/Web CTFs` |

---

### Competitions, Quantitative Research & Open Source

- **ICPC Asia West Regionalist:** [Prelims Rank **368**](https://lnkd.in/p/deqPte4J); qualified for dual Regionals at [Kanpur (**Rank 65**)](https://kanpur.indiaicpc.in/onsite2026.html#selected) and [Amritapuri (**Rank 138**)](https://amritaicpc.in/prelims-ranklist)
- **Jane Street Ascent (AMS):** National [Semi-Finalist](https://drive.google.com/file/d/1F_y_1soDml1wD7hmYBsCc4SSUzYfs2FQ/view?usp=drivesdk) (**Rank 57**), evaluated on C++, low-level systems architecture, OOP, and OS internals
- **WorldQuant BRAIN:** **[Gold Level](https://drive.google.com/file/d/1eLvPBYHO8TglvvlmXjlOaaNd_hu-RJ_t/view?usp=drivesdk)** (`20,000+` points) — designed and backtested `200+` quantitative alphas achieving **2.74 Sharpe** and **1.78 Fitness**
- **HFT University Latency Challenge:** Achieved **2.3x latency reduction** (`633` to `278 cycles/op`) on a limit order book engine
- **Hackathons & Global ML:** **Top 10** in TnP Hackathon Finalist and [IIIT Gwalior Ideathon Finals](https://lnkd.in/p/dYZe7iik) · Global Rank **122** in Zindi IBM Hydropower ML Challenge
- **Open Source:** [Contributed in open source](https://github.com/cp-algorithms/cp-algorithms) to [`cp-algorithms`](https://cp-algorithms.com/) and `IM Arpa` [`Bigint Library`](https://github.com/indy256/codelibrary/blob/main/cpp/numeric/bigint.cpp); Managed **[OPCode](https://github.com/OPCODE-Open-Spring-Fest)**, the Annual Technical Open Source fest <a href="https://github.com/OPCODE-Open-Spring-Fest/QuantResearch"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="QuantResearch GitHub"/></a>

---

### Leadership, Mentorship & Credentials

- **Technical Head, [IIIT Bhagalpur](https://www.iiitbh.ac.in/)** *(Present)* — Coordinate college technical clubs and managed technical events
- **[Club-in-Charge](https://lnkd.in/p/d8DUZtis), Quant Club, IIIT Bhagalpur** *(Aug 2025 – Jul 2026)* — Led club operations and delivered technical workshops on probability, expectation, stochastic finance, optimization, algorithms, and low-latency C++
- **Technical & Academic Mentorship** *(Aug 2024 – Jul 2025)* — Guided `300+` students as **[Network Lead, Adhyaay](https://lnkd.in/p/dvZKCcMt)**; mentored peers in **[Coding](https://lnkd.in/p/dQT7ZQgz) Club** and **[Cyber Security Club](https://github.com/HackElite-IIIT-Bhagalpur)** (OS internals, OOP, ASLR, cache architecture, bug bounty, and CTFs)

**Certifications & Security Labs:** Oracle Cloud Infrastructure Generative AI Professional · TryHackMe & TCM Security Hands-On Labs

---

### GitHub Activity & Language Footprint

<div align="center">
  <img height="175" src="https://streak-stats.demolab.com?user=ayushkrtiwari&theme=tokyonight&hide_border=true&background=0F172A&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ayushkrtiwari&layout=compact&theme=tokyonight&hide_border=true&bg_color=0F172A&title_color=38BDF8&text_color=E2E8F0" />
</div>
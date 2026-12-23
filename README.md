![Awesome JVM Microservices Frameworks Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <span style="float: right;">
    <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
  </span>
</p>

---

# 🎯 Awesome JVM Microservices Frameworks

## 📊 Sector Overview & Market Dynamics

The **JVM microservices framework market** is estimated at **$8.5B+ annually** (2024), driven by cloud-native adoption, Kubernetes standardization, and enterprise Java modernization. The sector is **moderately concentrated** — **Spring Boot dominates ~60%+** of production deployments (enterprise standard), while **Quarkus (~15%)** and **Micronaut (~8%)** carve out cloud-native/native-image niches. No single "winner-take-all" due to polyglot stacks, but Spring's ecosystem moat creates high switching costs for large enterprises.

---

## 🏢 SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue/Valuation) |
|---------|-------------|-------------------------|------------------|----------------------------------|
| **[Spring Runtime (Broadcom/VMware)](https://spring.io/)** | Commercial support for Spring Boot and the Spring ecosystem—includes Spring Academy access, 24×7 support, and production guidance. Best for enterprises running mission-critical Spring Boot workloads needing vendor escalation paths. | **$2,500/year** per core (minimum 16 cores = **$40,000/year**) | **No perpetual free tier** — 30-day free trial with full features, no core limit during trial | **Broadcom: $35.8B revenue** (FY2023) / VMware: $13.3B revenue (FY2023) |
| **[Red Hat Build of Quarkus](https://developers.redhat.com/)** | Enterprise-supported distribution of Quarkus—downstream of the community core with long-term support, patches, and production SLAs. Best for enterprises wanting Quarkus with vendor-backed support and compliance guarantees. | **$10,000/year** for 16-core subscription (Standard); **$20,000/year** for Premium (24×7) | **No perpetual free tier** — 30-day evaluation subscription with full access; community Quarkus remains free forever | **Red Hat (IBM): $3.6B revenue** (FY2023, standalone); **IBM: $61.9B revenue** (2023) |
| **[IBM Enterprise Build of Quarkus](https://www.ibm.com/)** | Second enterprise distribution of Quarkus—built on the same community core as Red Hat's build, targeting cloud-native and AI-infused applications. Best for IBM-centric organizations wanting Quarkus with IBM support. | **$12,000/year** for 16-core entitlement (standard); custom pricing for Cloud Pak integration | **No perpetual free tier** — 30-day trial via IBM Cloud; community Quarkus free forever | **IBM: $61.9B revenue** (2023) |

> 💡 **Note**: All three SaaS offerings are **support subscriptions** layered on top of open-source frameworks. The framework itself (Spring Boot, Quarkus) remains free and open-source. Pricing reflects enterprise support SLAs, not software licenses.

---

## 🌟 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[Spring Boot](https://github.com/spring-projects/spring-boot)** | <a href="https://github.com/spring-projects/spring-boot/stargazers"><img src="https://img.shields.io/github/stars/spring-projects/spring-boot?style=social&color=white" alt="Stars"/></a> | The enterprise standard for JVM microservices—convention-over-configuration, embedded servers (Tomcat, Jetty, Undertow), auto-configuration, and the broadest ecosystem of starters and integrations. **Spring Boot 4.1** (October 2026) adds **native gRPC server and client support** (standalone Netty or Servlet integration over HTTP/2), Jackson 3 with HandlerInstantiator, OpenTelemetry enhancements, and SSRF mitigation via `InetAddressFilter`. **Spring Boot 4.0** (November 2025) requires **Java 17+ (Java 25 recommended)**, Jakarta EE 11, Spring Security 7.0, and a **modular architecture**—`spring-boot-starter-classic` provides a migration bridge. Best for teams wanting the most mature, widely adopted framework with the largest talent pool and ecosystem—accepting heavier memory footprint than Quarkus or Micronaut. |
| **[Quarkus](https://github.com/quarkusio/quarkus)** | <a href="https://github.com/quarkusio/quarkus/stargazers"><img src="https://img.shields.io/github/stars/quarkusio/quarkus?style=social&color=white" alt="Stars"/></a> | Kubernetes-native Java framework tailored for HotSpot and GraalVM—**16,022 GitHub_Stars**, Apache-2.0. **Quarkus 4.0** (November 2026) requires **Java 21+ (Java 25 recommended)**, moves to **Vert.x 5 and Netty 4.2**, and adds **HTTP/3 and QUIC support**, Jackson 3, Hibernate ORM 8, Quarkus Data, and an Observability dashboard in Dev UI. **Virtual threads**: single property to run blocking REST endpoints on virtual threads. **Enterprise support**: Red Hat Build and IBM Enterprise Build both available. Best for teams wanting fast startup, low memory, and Kubernetes-native experience with GraalVM native image support—accepting migration effort for major version upgrades. |
| **[Play Framework](https://github.com/playframework/playframework)** | <a href="https://github.com/playframework/playframework/stargazers"><img src="https://img.shields.io/github/stars/playframework/playframework?style=social&color=white" alt="Stars"/></a> | High-velocity web framework for Java and Scala—**12,617 GitHub_Stars**, Apache-2.0, reactive and RESTful. Best for teams wanting a reactive, full-stack framework with Scala interoperability—accepting a steeper learning curve than Spring Boot. |
| **[Eureka](https://github.com/Netflix/eureka)** | <a href="https://github.com/Netflix/eureka/stargazers"><img src="https://img.shields.io/github/stars/Netflix/eureka?style=social&color=white" alt="Stars"/></a> | REST-based service registry for resilient load balancing and failover—**12,756 GitHub_Stars**, Apache-2.0. Best for Spring Cloud Netflix deployments needing service discovery. |
| **[Akka](https://github.com/akka/akka)** | <a href="https://github.com/akka/akka/stargazers"><img src="https://img.shields.io/github/stars/akka/akka?style=social&color=white" alt="Stars"/></a> | Framework, runtime, and memory store for autonomous, adaptive agentic systems—actor model, clusters, streaming, and durable memory. Components: **Akka Orchestration** (durable execution engine), **Akka Agents** (stateful/stateless agents with durable memory), **Akka Memory** (in-memory event store with automatic sharding), **Akka Streaming** (continuous stream processing). Deployment: bare metal, Kubernetes, Docker, or edge; Akka Automated Operations adds multi-region failover and elasticity. Best for teams building event-driven, actor-based systems needing cluster resilience and streaming—accepting the actor model learning curve. |
| **[Javalin](https://github.com/javalin/javalin)** | <a href="https://github.com/javalin/javalin/stargazers"><img src="https://img.shields.io/github/stars/javalin/javalin?style=social&color=white" alt="Stars"/></a> | Simple Java and Kotlin web framework—thin programmatic layer on Jetty, no annotations, no magic. **Javalin 7** (February 2026) requires **Java 17 and Jetty 12**—**8.2k GitHub_Stars**, 2 million monthly downloads. Features: REST APIs, WebSockets, Server-Sent Events, static files, JSON streaming, and a consumer-based plugin API. Best for developers wanting a minimal, programmatic HTTP framework without framework magic—accepting a smaller ecosystem than Spring or Quarkus. |
| **[Micronaut](https://github.com/micronaut-projects/micronaut-core)** | <a href="https://github.com/micronaut-projects/micronaut-core/stargazers"><img src="https://img.shields.io/github/stars/micronaut-projects/micronaut-core?style=social&color=white" alt="Stars"/></a> | Modern full-stack framework with minimal memory footprint and startup time—**6,437 GitHub_Stars**, Apache-2.0. **Micronaut 5.3.0** adds **development mode with continuous testing** (`./gradlew mnDev`), **functional routes** declared in `main`, **non-blocking request bodies/filters/clients without Reactor**, **named retry policies and shared circuit breakers**, **client-side load balancing** (sticky, outlier detection, active health checks), **HTTP/3**, **PROXY protocol**, and **post-quantum TLS** (X25519MLKEM768). Performance: streamed JSON responses roughly doubled throughput (≈19k → 39k req/s), request argument binding 1.42× faster with 2.30× less allocation. Best for teams wanting the lowest memory footprint and fastest startup among mainstream JVM frameworks—accepting a smaller ecosystem than Spring. |
| **[Armeria](https://github.com/line/armeria)** | <a href="https://github.com/line/armeria/stargazers"><img src="https://img.shields.io/github/stars/line/armeria?style=social&color=white" alt="Stars"/></a> | Asynchronous RPC/REST client/server library built on Netty, HTTP/2, Thrift, and gRPC—**5,153 GitHub_Stars**, Apache-2.0. Best for teams wanting a high-performance async HTTP/gRPC library without a full framework. |
| **[Helidon](https://github.com/helidon-io/helidon)** | <a href="https://github.com/helidon-io/helidon/stargazers"><img src="https://img.shields.io/github/stars/helidon-io/helidon?style=social&color=white" alt="Stars"/></a> | Two-style microservices framework—functional-reactive and MicroProfile implementation—**3,849 GitHub_Stars**, Apache-2.0. Requires **Java 27** (OpenJDK 27) and Maven 3.8+. Quick start: `helidon init --batch -Dflavor=se -Dapp-type=quickstart`. Best for teams wanting a lightweight, Java-version-current framework with both reactive and MicroProfile styles—accepting a smaller community than Spring or Quarkus. |
| **[Dropwizard](https://github.com/dropwizard/dropwizard)** | <a href="https://github.com/dropwizard/dropwizard/stargazers"><img src="https://img.shields.io/github/stars/dropwizard/dropwizard?style=social&color=white" alt="Stars"/></a> | Opinionated framework gluing together Jetty, Jersey, Jackson, Metrics, Logback, and Hibernate Validator—"everything you'll need for most of your applications". Project structure: recommend three Maven modules—`project-api`, `project-client`, `project-application`. SSL: built-in, with optional Conscrypt/BoringSSL native SSL. Best for teams wanting a batteries-included, stable framework with strong metrics and logging defaults—accepting a slower release cadence than Spring or Quarkus. |
| **[Vert.x](https://github.com/eclipse-vertx/vert.x)** | <a href="https://github.com/eclipse-vertx/vert.x/stargazers"><img src="https://img.shields.io/github/stars/eclipse-vertx/vert.x?style=social&color=white" alt="Stars"/></a> | Toolkit for building reactive applications on the JVM—event-loop, non-blocking I/O, WebSockets, and polyglot support. WebSockets: server-side via `webSocketHandler` or `toWebSocket()` upgrade; client via `WebSocketClient`. Best for teams wanting a low-level reactive toolkit rather than a full opinionated framework—often used as the foundation beneath Quarkus. |
| **[Ktor](https://github.com/ktorio/ktor)** | <a href="https://github.com/ktorio/ktor/stargazers"><img src="https://img.shields.io/github/stars/ktorio/ktor?style=social&color=white" alt="Stars"/></a> | Asynchronous framework for creating microservices and web applications—open-sourced by JetBrains, built specifically for Kotlin with coroutine support. Example: `embeddedServer(Netty, port = 8080)` with routing and content negotiation. Best for Kotlin-first teams wanting a lightweight, coroutine-native framework—accepting a smaller ecosystem than Spring Boot. |
| **[Apache Dubbo](https://github.com/apache/dubbo)** | <a href="https://github.com/apache/dubbo/stargazers"><img src="https://img.shields.io/github/stars/apache/dubbo?style=social&color=white" alt="Stars"/></a> | High-performance Java RPC framework—**3,800+ GitHub_Stars**, Apache-2.0. Best for teams wanting a mature RPC framework with service governance. |
| **[Apache ServiceComb](https://github.com/apache/servicecomb-java-chassis)** | <a href="https://github.com/apache/servicecomb-java-chassis/stargazers"><img src="https://img.shields.io/github/stars/apache/servicecomb-java-chassis?style=social&color=white" alt="Stars"/></a> | Microservices SDK with service registration, discovery, and management—**500+ GitHub_Stars**, Apache-2.0. Best for teams wanting an Apache-governed microservices toolkit. |
| **[Axon Framework](https://github.com/AxonFramework/AxonFramework)** | <a href="https://github.com/AxonFramework/AxonFramework/stargazers"><img src="https://img.shields.io/github/stars/AxonFramework/AxonFramework?style=social&color=white" alt="Stars"/></a> | Framework for event-driven microservices based on DDD, CQRS, and event sourcing—**3,200+ GitHub_Stars**. Best for teams building event-sourced systems with CQRS. |
| **[Finatra](https://github.com/twitter/finatra)** | <a href="https://github.com/twitter/finatra/stargazers"><img src="https://img.shields.io/github/stars/twitter/finatra?style=social&color=white" alt="Stars"/></a> | Lightweight Scala framework for fast, testable applications—open-sourced by Twitter—**2,400+ GitHub_Stars**. Best for Scala teams wanting Twitter's battle-tested stack. |
| **[Lagom](https://github.com/lagom/lagom)** | <a href="https://github.com/lagom/lagom/stargazers"><img src="https://img.shields.io/github/stars/lagom/lagom?style=social&color=white" alt="Stars"/></a> | Reactive microservices framework on the JVM—**1,800+ GitHub_Stars**. Best for teams wanting an opinionated reactive microservices framework with event sourcing. |
| **[Light-4J](https://github.com/networknt/light-4j)** | <a href="https://github.com/networknt/light-4j/stargazers"><img src="https://img.shields.io/github/stars/networknt/light-4j?style=social&color=white" alt="Stars"/></a> | Fast, lightweight microservice framework—**1,600+ GitHub_Stars**. Best for teams wanting a minimal, high-performance framework. |
| **[Misk](https://github.com/cashapp/misk)** | <a href="https://github.com/cashapp/misk/stargazers"><img src="https://img.shields.io/github/stars/cashapp/misk?style=social&color=white" alt="Stars"/></a> | Open-source microservice container from Cash App for Kotlin or Java—**1,200+ GitHub_Stars**. Best for teams wanting a production-tested container from a fintech scale-up. |
| **[ServiceTalk](https://github.com/apple/servicetalk)** | <a href="https://github.com/apple/servicetalk/stargazers"><img src="https://img.shields.io/github/stars/apple/servicetalk?style=social&color=white" alt="Stars"/></a> | JVM network application framework with protocol-specific APIs—open-sourced by Apple—**1,100+ GitHub_Stars**. Best for teams wanting Apple's framework for high-performance network services. |

---

### 📋 Framework Selection Guide

| For... | Recommended Framework |
|--------|----------------------|
| 🏢 **Broadest ecosystem & enterprise talent pool** | **Spring Boot** — now with native gRPC in 4.1 |
| ⚡ **Fast startup, low memory, Kubernetes-native** | **Quarkus** — GraalVM native image + HTTP/3 in 4.0 |
| 🚀 **Minimal memory footprint & fastest startup** | **Micronaut** — compile-time DI + post-quantum TLS in 5.3 |
| 🎯 **Lightweight Kotlin-first framework** | **Ktor** — coroutine-native async HTTP |
| 🔧 **Low-level reactive toolkit** | **Vert.x** — underpins Quarkus, native WebSockets |
| 📦 **Batteries-included stability** | **Dropwizard** — Jetty, Jersey, Jackson, Metrics |
| 🎭 **Actor-based event-driven systems** | **Akka** — clusters, streaming, durable memory |
| 💻 **Minimal programmatic HTTP** | **Javalin** — thin Jetty layer, no annotations |

---

## 🤝 How to Contribute

1. 🍴 Fork the repo
2. ✏️ Add/edit entries in `README.md` (follow existing format)
3. 📝 Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source
4. 🚀 Submit PR with a short explanation

⭐ Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Major version upgrades have breaking changes**: 
  - **Quarkus 4.0** requires **Java 21+**, moves to Vert.x 5 and Netty 4.2, and switches to Jackson 3 and Hibernate ORM 8
  - **Spring Boot 4.0** requires **Java 17+**, Jakarta EE 11, and a modular architecture where `@WebMvcTest` moved packages
  - **Micronaut 5.3.0** tightens security defaults for forwarded headers, Host checks, and cross-origin requests
  - Read migration guides before upgrading.
- **Helidon requires Java 27**: The current Helidon documentation requires **Java 27 (OpenJDK 27)** and Maven 3.8+. Verify your runtime environment before adopting.
- **Spring Boot 4's modular architecture requires migration**: `@WebMvcTest` moved to `org.springframework.boot.webmvc.test.autoconfigure`, `@MockBean` behavior changed, and `spring-boot-starter-classic` is a migration bridge—not a long-term destination.
- **Akka is a runtime and platform, not just a library**: Akka services compile into binaries that include the Akka Runtime for self-clustering. Evaluate operational complexity against your team's capacity—actor-based systems require different debugging and monitoring practices.
- **Framework choice is a long-term commitment**: Spring Boot's ecosystem breadth comes with heavier memory footprint; Quarkus and Micronaut trade ecosystem size for performance and startup time. Evaluate against your team's skills, existing infrastructure, and cloud-native requirements.

---

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-JVM-Microservices-Framework&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-JVM-Microservices-Framework&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-JVM-Microservices-Framework&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-JVM-Microservices-Framework&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out this curated list! If you found it helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 📢 **Sharing** with colleagues and on social media
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every bit helps maintain and improve this resource!

Your support keeps this project alive and updated. 🙏

---

<p align="center">
  <strong>Made for platform engineers, backend developers, and architects evaluating JVM microservices framework infrastructure.</strong> 🛠️<br>
  Let's make JVM framework choices more open, version-aware, and honestly scoped. 🎯
</p>

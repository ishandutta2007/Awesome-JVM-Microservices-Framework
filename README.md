# Awesome-JVM-Microservices-Framework

# Top JVM Microservices Framework Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud-Native Runtimes, Reactive Stacks & Self-Hosted Microservice Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **JVM Microservices Frameworks**. These tools provide the runtime, HTTP layer, dependency injection, and cloud-native integrations needed to build and operate microservices on the Java Virtual Machine—trading the monolithic application server model for independently deployable, horizontally scalable services.

**Examples** include Spring Boot, Quarkus, Micronaut, Helidon, Ktor, Vert.x, Dropwizard, Play Framework, Akka, Javalin, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category is **overwhelmingly open-source at the framework layer**. **Spring Boot** is the enterprise standard with the broadest ecosystem, now at **4.1** with native gRPC support and modular architecture . **Quarkus** is the Kubernetes-native challenger, now at **4.0** requiring Java 21 with Vert.x 5, Netty 4.2, and HTTP/3 . **Micronaut** focuses on minimal memory footprint and startup time, now at **5.3** with development mode, functional routes, and post-quantum TLS . **Helidon** offers a functional-reactive style with Java 27 requirements . The "SaaS" section is minimal because these frameworks are libraries you embed in your application—the commercial offerings are support subscriptions and managed platforms built on top.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Red Hat Build of Quarkus](https://developers.redhat.com/)**  
  **Enterprise-supported distribution of Quarkus**—downstream of the community core with long-term support, patches, and production SLAs. **Best for**: enterprises wanting Quarkus with vendor-backed support and compliance guarantees.

- **[IBM Enterprise Build of Quarkus](https://www.ibm.com/)**  
  **Second enterprise distribution of Quarkus**—built on the same community core as Red Hat's build, targeting cloud-native and AI-infused applications. **Best for**: IBM-centric organizations wanting Quarkus with IBM support.

- **[Spring Runtime (Broadcom/VMware)](https://spring.io/)**  
  **Commercial support for Spring Boot and the Spring ecosystem**—includes Spring Academy access, 24×7 support, and production guidance. **Best for**: enterprises running mission-critical Spring Boot workloads needing vendor escalation paths.

## Open-Source GitHub Projects

- **[Spring Boot](https://github.com/spring-projects/spring-boot)**  
  **The enterprise standard for JVM microservices**—convention-over-configuration, embedded servers (Tomcat, Jetty, Undertow), auto-configuration, and the broadest ecosystem of starters and integrations. **Spring Boot 4.1** (October 2026) adds **native gRPC server and client support** (standalone Netty or Servlet integration over HTTP/2), Jackson 3 with HandlerInstantiator, OpenTelemetry enhancements, and SSRF mitigation via `InetAddressFilter` . **Spring Boot 4.0** (November 2025) requires **Java 17+ (Java 25 recommended)**, Jakarta EE 11, Spring Security 7.0, and a **modular architecture**—`spring-boot-starter-classic` provides a migration bridge . **Best for**: teams wanting the most mature, widely adopted framework with the largest talent pool and ecosystem—accepting heavier memory footprint than Quarkus or Micronaut.

- **[Quarkus](https://github.com/quarkusio/quarkus)**  
  **Kubernetes-native Java framework tailored for HotSpot and GraalVM**—**16,022 GitHub stars**, Apache-2.0 . **Quarkus 4.0** (November 2026) requires **Java 21+ (Java 25 recommended)**, moves to **Vert.x 5 and Netty 4.2**, and adds **HTTP/3 and QUIC support**, Jackson 3, Hibernate ORM 8, Quarkus Data, and an Observability dashboard in Dev UI . **Virtual threads**: single property to run blocking REST endpoints on virtual threads . **Enterprise support**: Red Hat Build and IBM Enterprise Build both available . **Best for**: teams wanting fast startup, low memory, and Kubernetes-native experience with GraalVM native image support—accepting migration effort for major version upgrades.

- **[Micronaut](https://github.com/micronaut-projects/micronaut-core)**  
  **Modern full-stack framework with minimal memory footprint and startup time**—**6,437 GitHub stars**, Apache-2.0 . **Micronaut 5.3.0** adds **development mode with continuous testing** (`./gradlew mnDev`), **functional routes** declared in `main`, **non-blocking request bodies/filters/clients without Reactor**, **named retry policies and shared circuit breakers**, **client-side load balancing** (sticky, outlier detection, active health checks), **HTTP/3**, **PROXY protocol**, and **post-quantum TLS** (X25519MLKEM768) . **Performance**: streamed JSON responses roughly doubled throughput (≈19k → 39k req/s), request argument binding 1.42× faster with 2.30× less allocation . **Best for**: teams wanting the lowest memory footprint and fastest startup among mainstream JVM frameworks—accepting a smaller ecosystem than Spring.

- **[Helidon](https://github.com/helidon-io/helidon)**  
  **Two-style microservices framework**—functional-reactive and MicroProfile implementation—**3,849 GitHub stars**, Apache-2.0 . **Requires Java 27** (OpenJDK 27) and Maven 3.8+ . **Quick start**: `helidon init --batch -Dflavor=se -Dapp-type=quickstart` . **Best for**: teams wanting a lightweight, Java-version-current framework with both reactive and MicroProfile styles—accepting a smaller community than Spring or Quarkus.

- **[Ktor](https://github.com/ktorio/ktor)**  
  **Asynchronous framework for creating microservices and web applications**—open-sourced by JetBrains, built specifically for Kotlin with coroutine support . **Example**: `embeddedServer(Netty, port = 8080)` with routing and content negotiation . **Best for**: Kotlin-first teams wanting a lightweight, coroutine-native framework—accepting a smaller ecosystem than Spring Boot.

- **[Vert.x](https://github.com/eclipse-vertx/vert.x)**  
  **Toolkit for building reactive applications on the JVM**—event-loop, non-blocking I/O, WebSockets, and polyglot support . **WebSockets**: server-side via `webSocketHandler` or `toWebSocket()` upgrade; client via `WebSocketClient` . **Best for**: teams wanting a low-level reactive toolkit rather than a full opinionated framework—often used as the foundation beneath Quarkus.

- **[Dropwizard](https://github.com/dropwizard/dropwizard)**  
  **Opinionated framework gluing together Jetty, Jersey, Jackson, Metrics, Logback, and Hibernate Validator**—"everything you'll need for most of your applications" . **Project structure**: recommend three Maven modules—`project-api`, `project-client`, `project-application` . **SSL**: built-in, with optional Conscrypt/BoringSSL native SSL . **Best for**: teams wanting a batteries-included, stable framework with strong metrics and logging defaults—accepting a slower release cadence than Spring or Quarkus.

- **[Play Framework](https://github.com/playframework/playframework)**  
  **High-velocity web framework for Java and Scala**—**12,617 GitHub stars**, Apache-2.0, reactive and RESTful . **Best for**: teams wanting a reactive, full-stack framework with Scala interoperability—accepting a steeper learning curve than Spring Boot.

- **[Akka](https://github.com/akka/akka)**  
  **Framework, runtime, and memory store for autonomous, adaptive agentic systems**—actor model, clusters, streaming, and durable memory . **Components**: **Akka Orchestration** (durable execution engine), **Akka Agents** (stateful/stateless agents with durable memory), **Akka Memory** (in-memory event store with automatic sharding), **Akka Streaming** (continuous stream processing) . **Deployment**: bare metal, Kubernetes, Docker, or edge; Akka Automated Operations adds multi-region failover and elasticity . **Best for**: teams building event-driven, actor-based systems needing cluster resilience and streaming—accepting the actor model learning curve.

- **[Javalin](https://github.com/javalin/javalin)**  
  **Simple Java and Kotlin web framework**—thin programmatic layer on Jetty, no annotations, no magic . **Javalin 7** (February 2026) requires **Java 17 and Jetty 12**—**8.2k GitHub stars**, 2 million monthly downloads . **Features**: REST APIs, WebSockets, Server-Sent Events, static files, JSON streaming, and a consumer-based plugin API . **Best for**: developers wanting a minimal, programmatic HTTP framework without framework magic—accepting a smaller ecosystem than Spring or Quarkus.

### Additional Strong Open-Source Options

- **Armeria** — Asynchronous RPC/REST client/server library built on Netty, HTTP/2, Thrift, and gRPC—**5,153 GitHub stars**, Apache-2.0 . **Best for**: teams wanting a high-performance async HTTP/gRPC library without a full framework.
- **Eureka** — REST-based service registry for resilient load balancing and failover—**12,756 GitHub stars**, Apache-2.0 . **Best for**: Spring Cloud Netflix deployments needing service discovery.
- **Apache Dubbo** — High-performance Java RPC framework . **Best for**: teams wanting a mature RPC framework with service governance.
- **Apache ServiceComb** — Microservices SDK with service registration, discovery, and management . **Best for**: teams wanting an Apache-governed microservices toolkit.
- **Axon** — Framework for event-driven microservices based on DDD, CQRS, and event sourcing . **Best for**: teams building event-sourced systems with CQRS.
- **Finatra** — Lightweight Scala framework for fast, testable applications—open-sourced by Twitter . **Best for**: Scala teams wanting Twitter's battle-tested stack.
- **Lagom** — Reactive microservices framework on the JVM . **Best for**: teams wanting a opinionated reactive microservices framework with event sourcing.
- **Light-4J** — Fast, lightweight microservice framework . **Best for**: teams wanting a minimal, high-performance framework.
- **Misk** — Open-source microservice container from Cash App for Kotlin or Java . **Best for**: teams wanting a production-tested container from a fintech scale-up.
- **ServiceTalk** — JVM network application framework with protocol-specific APIs—open-sourced by Apple . **Best for**: teams wanting Apple's framework for high-performance network services.

**Frameworks for building custom systems**: For **the broadest ecosystem and enterprise talent pool**, **Spring Boot** is the default—now with native gRPC in 4.1 . For **fast startup, low memory, and Kubernetes-native experience**, **Quarkus** delivers GraalVM native image support and HTTP/3 in 4.0 . For **minimal memory footprint and fastest startup**, **Micronaut** offers compile-time DI and post-quantum TLS in 5.3 . For **a lightweight Kotlin-first framework**, **Ktor** provides coroutine-native async HTTP . For **a low-level reactive toolkit**, **Vert.x** underpins Quarkus and supports WebSockets natively . For **batteries-included stability**, **Dropwizard** glues Jetty, Jersey, Jackson, and Metrics with minimal fuss . For **actor-based event-driven systems**, **Akka** provides clusters, streaming, and durable memory . For **minimal programmatic HTTP**, **Javalin** offers a thin Jetty layer with no annotations .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Major version upgrades have breaking changes**: **Quarkus 4.0** requires **Java 21+**, moves to Vert.x 5 and Netty 4.2, and switches to Jackson 3 and Hibernate ORM 8 . **Spring Boot 4.0** requires **Java 17+**, Jakarta EE 11, and a modular architecture where `@WebMvcTest` moved packages . **Micronaut 5.3.0** tightens security defaults for forwarded headers, Host checks, and cross-origin requests . Read migration guides before upgrading.
- **Helidon requires Java 27**: The current Helidon documentation requires **Java 27 (OpenJDK 27)** and Maven 3.8+ . Verify your runtime environment before adopting.
- **Spring Boot 4's modular architecture requires migration**: `@WebMvcTest` moved to `org.springframework.boot.webmvc.test.autoconfigure`, `@MockBean` behavior changed, and `spring-boot-starter-classic` is a migration bridge—not a long-term destination .
- **Akka is a runtime and platform, not just a library**: Akka services compile into binaries that include the Akka Runtime for self-clustering . Evaluate operational complexity against your team's capacity—actor-based systems require different debugging and monitoring practices.
- **Framework choice is a long-term commitment**: Spring Boot's ecosystem breadth comes with heavier memory footprint; Quarkus and Micronaut trade ecosystem size for performance and startup time. Evaluate against your team's skills, existing infrastructure, and cloud-native requirements.

---

**Made for platform engineers, backend developers, and architects evaluating JVM microservices framework infrastructure.**  
Let's make JVM framework choices more open, version-aware, and honestly scoped.

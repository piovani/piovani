<img src="https://komarev.com/ghpvc/?username=piovani&color=blue" alt="Profile Views" align="right" />

# Allison Piovani

**Senior Backend Engineer** · Distributed systems · Go · Cloud

Based in Maringá, Brazil. 8+ years building and scaling backend systems, with a focus on reliable, observable and compliant platforms that operate at global scale.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/allison-piovani/)
[![Dev.to](https://img.shields.io/badge/dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/allisonpiovani)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@ap_tech0)
[![Linktree](https://img.shields.io/badge/Linktree-43E55E?style=for-the-badge&logo=linktree&logoColor=white)](https://linktr.ee/apiovani)

## What I do

I work at [Clever Advertising](https://cleveradvertising.com/), on the backend of a global advertising platform. Recent work:

- **Legacy to microservices.** Completed the migration of a legacy service to a microservices architecture.
- **Search performance and real-time observability.** Improved search performance and built monitoring and observability with millisecond-level delay.
- **Multi-brand, multi-country integrations.** Integrated data from many brands and websites efficiently, while complying with the advertising regulations of each country where ads are shown.
- **Partner discovery at global scale.** Built a system that discovers new partner websites to display our advertising worldwide.

## Technical focus

| Area | Tools |
| --- | --- |
| Languages | Go, PHP, Java, Python, Node.js |
| Data | PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch / OpenSearch |
| Cloud | AWS, GCP (basic) |
| Messaging and APIs | Kafka, SQS / SNS, Pub/Sub, Pulsar, RabbitMQ, NATS, gRPC, REST, GraphQL, WebSockets |
| Infra | Docker, Kubernetes, Helm, ArgoCD, Terraform, Vault |
| Observability | OpenTelemetry, Grafana, Prometheus, Jaeger, New Relic, Datadog, Sentry |
| Dev tooling | Git, GitHub Actions, GitLab CI, SonarQube, Jira, Postman / Insomnia |
| AI | Claude, Gemini, Cursor, GitHub Copilot |

## Writing and videos

I write and record about backend engineering, mostly Go and cloud:

- [Go with ARM](https://www.linkedin.com/pulse/go-arm-allison-piovani-tvwuf) (also on dev.to)
- [4 Reasons for your Company to use Go](https://dev.to/apiovanidev/4-reasons-for-your-company-to-use-go-3e5l), [Why doesn't Go have Ternary?](https://dev.to/apiovanidev/why-doesnt-go-have-ternary-4anl), [UUID](https://dev.to/apiovanidev/uuid-4pmd): all on [dev.to](https://dev.to/allisonpiovani)
- Videos on Go, AWS and developer tooling on [Piovani.Dev (YouTube)](https://www.youtube.com/@ap_tech0)

## Featured projects

**[pix_fake](https://github.com/piovani/pix_fake)**: a Pix wallet in Go + gRPC built against mocks of Bacen's DICT and SPI (ISO 20022), with the same contracts as the real thing. End-to-end tested, observable with OpenTelemetry and Grafana, and driven by a web simulator.

**[RAGscope](https://github.com/piovani/RAGscope)**: a Go lab that benchmarks RAG configurations on Brazil's data protection law (LGPD), with a golden set and confidence intervals.

**[oracle](https://github.com/piovani/oracle)**: a Go CLI that syncs B3 stock quotes into Postgres, builds next-day swing-trade plans and backtests them day by day. Unit and integration tested.

## Open source contributions

I mostly contribute to Go projects: the language tooling, cloud native infrastructure, web frameworks and payments.

### ☸️ [Kubernetes](https://github.com/kubernetes/kubernetes)

- **kubernetes**: [return the Stat error from GetProcessStart](https://github.com/kubernetes/kubernetes/pull/145186) in component-base
- **controller-runtime**: [document that conversion does not guarantee a deep copy](https://github.com/kubernetes-sigs/controller-runtime/pull/3730)

### 🐹 [Go](https://github.com/golang)

- **x/tools**: [remove ExitIfSmallMachine](https://github.com/golang/tools/commit/53dd174f) from internal/testenv
- **In review**: [clearer `cmd/go` diagnostics, fixes and examples](https://github.com/golang/go/pulls/piovani) in golang/go, and [decoding of the arm64 CAS instructions](https://github.com/golang/arch/pull/33) in x/arch

### 🍸 [Gin](https://github.com/gin-gonic/gin)

- [Encode spaces as %20 in `FileAttachment` filenames](https://github.com/gin-gonic/gin/pull/4951)
- [Apply `ReadHeaderTimeout` in `RunUnix`](https://github.com/gin-gonic/gin/pull/4950)

### ⚡ [gofiber](https://github.com/search?q=author%3Apiovani+org%3Agofiber+is%3Apr+is%3Amerged&type=pullrequests)

- **template**: new Jinja template engine
- **cli**: interactive middleware selection when creating a project
- **storage**: fix the SurrealDB sign-in order
- **fiber**: docs, test coverage and test cleanup

### 🏦 [moov-io](https://github.com/search?q=author%3Apiovani+org%3Amoov-io+is%3Apr+is%3Amerged&type=pullrequests) · payments and banking

- **cryptfs**: reject messages not signed by a configured public key
- **tr31**: return errors instead of panicking on truncated key blocks
- **signedxml**: compute reference digests in the element's namespace context
- **bertlv**: limit composite nesting depth when decoding
- **rtp20022**: use the US Eastern date in generated IDs
- **achgateway**: Slack webhooks for error alerting

### 🌍 More

[buildtools](https://github.com/bazel-contrib/buildtools), [protolint](https://github.com/yoheimuta/protolint), [zk](https://github.com/zk-org/zk), [enmime](https://github.com/jhillyerd/enmime), [go-mitmproxy](https://github.com/lqqyt2423/go-mitmproxy) and [HttpArena](https://github.com/http-arena/HttpArena).

## Contact

[LinkedIn](https://www.linkedin.com/in/allison-piovani/) · [Linktree](https://linktr.ee/apiovani)

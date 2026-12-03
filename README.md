# Awesome-API-Sandbox-Testing-Environments

# Awesome API Sandbox & Testing Environments [![Awesome](https://awesome.re)](https://awesome.re)

Top API Sandbox Testing Environments (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source API sandbox & testing environments, HTTP/gRPC/GraphQL API mocking & service virtualization tools, cloud & third-party API emulators (LocalStack / Stripe Mock alternatives), Kubernetes preview & traffic-replay sandboxes, API testing & contract verification suites, and commercial SaaS API sandbox platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [API Mocking, Stubbing & Service Virtualization Servers](#api-mocking-stubbing--service-virtualization-servers)
  - [Cloud Infrastructure & Third-Party Service Emulators (LocalStack / Stripe Mock)](#cloud-infrastructure--third-party-service-emulators-localstack--stripe-mock)
  - [API Clients, Automated Testing & Load Benchmarking Suites](#api-clients-automated-testing--load-benchmarking-suites)
  - [Contract Testing, Traffic Replay & Chaos Fault Injection](#contract-testing-traffic-replay--chaos-fault-injection)
  - [Kubernetes Ephemeral Sandboxes & Preview Environments](#kubernetes-ephemeral-sandboxes--preview-environments)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### API Mocking, Stubbing & Service Virtualization Servers

* [WireMock](https://wiremock.org) - Flexible, industry-standard open-source API mocking and service virtualization tool supporting stubbing, stateful behavior, request verification, and fault injection. ([Source Code](https://github.com))
* [Mockoon](https://mockoon.com) - Easiest and quickest open-source desktop and CLI tool to design, run, and deploy mock REST APIs locally with dynamic templating and proxy modes. ([Source Code](https://github.com))
* [Stoplight Prism](https://stoplight.io) - Open-source HTTP mock and validation proxy server powered by OpenAPI v2/v3 specifications for contract-first API development. ([Source Code](https://github.com))
* [Microcks](https://microcks.io) - CNCF open-source Kubernetes-native tool for mocking and contract-testing REST, OpenAPI, GraphQL, gRPC, and AsyncAPI (Kafka/MQTT) microservices. ([Source Code](https://github.com))
* [Mountebank](http://mbtest.org) - Cross-platform, multi-protocol open-source test double and service virtualization tool supporting HTTP, HTTPS, TCP, and SMTP. ([Source Code](https://github.com))
* [MockServer](https://mock-server.com) - Open-source mocking and proxying server for HTTP and HTTPS systems allowing programmatic verification of requests in Java, JavaScript, and Docker. ([Source Code](https://github.com))
* [Hoverfly](https://hoverfly.io) - Lightweight, open-source API simulation and service virtualization proxy written in Go for capturing and replaying HTTP/HTTPS traffic. ([Source Code](https://github.com))
* [JSON Server](https://github.com) - Zero-coding open-source utility that spins up a full fake REST API with persistence from a single JSON file in seconds.

### Cloud Infrastructure & Third-Party Service Emulators (LocalStack / Stripe Mock)

* [LocalStack (Community Edition)](https://localstack.cloud) - Leading open-source cloud service emulator that runs a fully functional local AWS cloud stack (S3, Lambda, DynamoDB, SQS, API Gateway) inside a single Docker container. ([Source Code](https://github.com))
* [Moto](https://getmoto.org) - Open-source Python library allowing developers to easily mock out AWS services in unit and integration tests. ([Source Code](https://github.com))
* [stripe-mock](https://github.com) - Official open-source mock HTTP server from Stripe responding like the real Stripe API for fast offline payment integration testing.
* [Azurite](https://github.com) - Official open-source Microsoft Azure Storage emulator providing a free local environment for testing Azure Blob, Queue, and Table APIs.
* [Fake GCS Server](https://github.com) - Open-source Google Cloud Storage emulator for local testing and CI pipelines without cloud credentials.
* [Testcontainers](https://testcontainers.com) - Open-source framework providing throwaway, lightweight instances of databases, message brokers, and mock APIs in Docker containers for integration tests. ([Source Code](https://github.com))

### API Clients, Automated Testing & Load Benchmarking Suites

* [Hoppscotch](https://hoppscotch.io) - Open-source, lightweight web-based API development and testing ecosystem (Postman alternative) supporting REST, GraphQL, WebSockets, and gRPC. ([Source Code](https://github.com))
* [Bruno](https://usebruno.com) - Fast, Git-friendly open-source API client storing API collections and test scripts directly in plain-text markup files on your filesystem. ([Source Code](https://github.com))
* [Hurl](https://hurl.dev) - Command-line open-source tool powered by curl that runs HTTP requests defined in a simple plain-text format for chaining API assertions and CI/CD tests. ([Source Code](https://github.com))
* [Venom](https://github.com) - Open-source declarative integration testing suite written in Go for testing HTTP APIs, gRPC, databases, and queues via YAML test suites.
* [k6 (Grafana)](https://k6.io) - Modern, developer-centric open-source load and performance testing tool for benchmarking APIs with JavaScript tests. ([Source Code](https://github.com))
* [RestAssured](https://rest-assured.io) - Popular open-source Java DSL for testing and validating REST services with expressive syntax. ([Source Code](https://github.com))

### Contract Testing, Traffic Replay & Chaos Fault Injection

* [Pact](https://pact.io) - Code-first consumer-driven contract testing framework for verifying HTTP and message integrations between microservices without brittle end-to-end sandboxes. ([Source Code](https://github.com))
* [Keploy](https://keploy.io) - Open-source AI-assisted API testing tool that records real network traffic and database calls to automatically generate test cases and data mocks. ([Source Code](https://github.com))
* [GoReplay](https://goreplay.org) - Open-source network monitoring and traffic replay tool that captures live HTTP traffic and replays it into staging or sandbox environments. ([Source Code](https://github.com))
* [Toxiproxy (Shopify)](https://github.com) - Open-source TCP proxy built by Shopify to simulate network latency, packet loss, timeouts, and upstream failures in test environments.
* [Schemathesis](https://schemathesis.io) - Open-source property-based API testing tool that automatically generates thousands of edge-case test payloads from OpenAPI and GraphQL schemas. ([Source Code](https://github.com))

### Kubernetes Ephemeral Sandboxes & Preview Environments

* [Mirrord](https://mirrord.dev) - Open-source developer tool that lets you run local backend code in the context of a remote Kubernetes cluster, mirroring traffic, env vars, and files safely. ([Source Code](https://github.com))
* [Telepresence](https://telepresence.io) - CNCF open-source tool enabling fast local microservice development by connecting your local workstation directly to a remote Kubernetes cluster. ([Source Code](https://github.com))
* [vCluster](https://vcluster.com) - Open-source virtual Kubernetes clusters running inside regular host namespaces to spin up isolated, low-cost multi-tenant API sandboxes. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Stripe Sandboxes](https://stripe.com) - Isolated testing environments inside Stripe allowing developers to configure, test, and simulate payment workflows, webhooks, and billing lifecycles without affecting live data.
* [Postman (Mock Servers & Workspaces)](https://postman.com) - Collaborative cloud API platform offering hosted mock servers, automated collection runners, API monitoring, and shared team sandboxes.
* [WireMock Cloud](https://wiremock.io) - Managed SaaS API mocking and simulation platform built on WireMock featuring visual stub builders, OpenAPI import, chaos testing, and team collaboration.
* [Mockoon Cloud](https://mockoon.comcloud/) - Hosted cloud companion to Mockoon enabling teams to deploy, share, and collaborate on mock API environments without managing servers.
* [Beeceptor](https://beeceptor.com) - No-code cloud HTTP mock server, request interceptor, and webhook sandbox for simulating API responses, latency, and error payloads instantly.
* [Speedscale](https://speedscale.com) - Kubernetes-native API traffic replay and service virtualization platform that captures production traffic to automatically generate load tests and mock backends.
* [Signadot](https://signadot.com) - Cloud-native Kubernetes sandbox platform enabling teams to spin up lightweight, request-routed microservice preview environments for PR testing.
* [Apidog](https://apidog.com) - All-in-one collaborative API development platform combining API design, specification, smart mock servers, automated testing, and documentation.
* [SwaggerHub (SmartBear)](https://swagger.io) - Enterprise API design and documentation platform with built-in auto-mocking sandboxes generated directly from OpenAPI definitions.

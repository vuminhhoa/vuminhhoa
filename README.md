# Hi, I'm James M. Vu (Vũ Minh Hoà) 👋

Software engineer at **[Sapo](https://www.sapo.vn)** in Hanoi, working mostly in **Java & Spring Boot** on the order-processing platform for enterprise merchants (10k+ orders a day for the largest one), with some React and React Native along the way.

Outside work I run **[AtticLoom](https://github.com/atticloom)**, a one-person studio: I build local-first apps and self-host them on my own servers, then write up what broke.

[Website](https://vuminhhoa.com) · [Blog](https://vuminhhoa.com/en/blog) · [AtticLoom](https://atticloom.com) · [LinkedIn](https://www.linkedin.com/in/hoavuminh/) · [X](https://x.com/heyjamesvu) · [Email](mailto:hoavm.work@gmail.com)

## Projects

| Project | What it is | Stack |
|---|---|---|
| **[MacSentry](https://github.com/vuminhhoa/macsentry)** | Open-source macOS security monitor: a root daemon and an Endpoint Security helper that report remote access, persistence and tampering to Telegram | Swift, Endpoint Security, launchd |
| **[seo-analyzer](https://github.com/vuminhhoa/seo-analyzer)** | Open-source SEO and readability checker [on npm](https://www.npmjs.com/package/@vuminhhoa/seo-analyzer): 29 checks reviewed against current Google guidance, forked from Yoast's `yoastseo` and synced with upstream | JavaScript, React, Vitest |
| **[Finance](https://finance.atticloom.com/)** | Local-first budgeting PWA: works offline, two-way sync in one request, tamper-evident PostgreSQL audit log | React, Fastify, PostgreSQL, IndexedDB |
| **[Plan](https://plan.atticloom.com/)** | Day planner built around fixed anchors; offline-first, real-time sync across devices | React, RxDB, Spring Boot, SSE, Redis |
| **[News](https://news.atticloom.com/)** | Pulls ~95 Vietnamese news feeds, clusters articles into topics and summarizes what drives each one | Bun, SQLite, embeddings, HDBSCAN, LLM |
| **[Chat](https://chat.atticloom.com/)** | Chat with end-to-end encryption: only the people in a conversation can read it | React, Fastify, Socket.IO, libsodium |
| **[Homelab](https://status.atticloom.com/)** | Proxmox at home running these backends, with infrastructure and monitoring as code | Proxmox, OpenTofu, Ansible, Docker, Cloudflare Tunnel, Prometheus, Grafana, Loki |

Finance, Plan, Chat and News are [AtticLoom](https://atticloom.com) products (sign-ups are invite-only for now, News is open); their source is private.

## Recent writing

<!-- BLOG-POST-LIST:START -->
- [Stale InnoDB statistics made MySQL hash-join a million rows](https://vuminhhoa.com/en/blog/mysql-stale-innodb-statistics-hash-join)
- [Docker internal networks for egress, after my own guard broke backups](https://vuminhhoa.com/en/blog/docker-internal-networks-egress-control)
- [SSE cost 118 KB per device on Spring MVC: moving to Centrifugo](https://vuminhhoa.com/en/blog/sse-tomcat-to-centrifugo)
- [grep -q under pipefail: how a match made my deploy script skip the deploy](https://vuminhhoa.com/en/blog/grep-q-pipefail-sigpipe-bash)
- [One-click updates for a macOS app built from source, with a root daemon](https://vuminhhoa.com/en/blog/macos-app-self-update-from-source)
- [Merging two repos into a monorepo: what git log, blame and --follow see](https://vuminhhoa.com/en/blog/git-subtree-monorepo-keep-history)<!-- BLOG-POST-LIST:END -->

[All posts →](https://vuminhhoa.com/en/blog)

## Stack

- **Languages:** Java, TypeScript, JavaScript, Python, Swift
- **Backend:** Spring Boot, Node.js, Kafka
- **Frontend:** React, React Native
- **Data:** PostgreSQL, SQL Server, MongoDB, Redis, Elasticsearch
- **Infra & observability:** Docker, AWS, Firebase, Grafana, Loki

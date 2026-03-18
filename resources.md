# System Design Interview — Exhaustive Resource Guide

---

## 1. Books

| # | Book | Author(s) | Why It's Essential |
|---|------|-----------|-------------------|
| 1 | *Designing Data-Intensive Applications (DDIA)* | Martin Kleppmann | The gold standard for distributed systems concepts — replication, partitioning, consistency, stream/batch processing |
| 2 | *System Design Interview — An Insider's Guide, Vol. 1* | Alex Xu | Step-by-step walkthroughs of 13 common design problems (URL shortener, news feed, chat, etc.) |
| 3 | *System Design Interview — An Insider's Guide, Vol. 2* | Alex Xu & Sahn Lam | Deeper problems — proximity service, Google Maps, S3-like storage, hotel reservation, etc. |
| 4 | *Web Scalability for Startup Engineers* | Artur Ejsmont | Practical guide to building scalable web apps from day one |
| 5 | *Building Microservices* (2nd ed.) | Sam Newman | Patterns, deployment, testing, and organizational aspects of microservices |
| 6 | *Understanding Distributed Systems* | Roberto Vitillo | Concise primer on networking, coordination, scalability, and resiliency |
| 7 | *Database Internals* | Alex Petrov | Deep dive into storage engines, distributed DB internals, and consensus |
| 8 | *The Art of Scalability* | Martin Abbott & Michael Fisher | Scale cube model, organizational scaling, architectural principles |
| 9 | *Site Reliability Engineering (SRE Book)* | Betsy Beyer et al. (Google) | How Google runs production systems — monitoring, incident response, capacity planning |
| 10 | *Fundamentals of Software Architecture* | Mark Richards & Neal Ford | Architectural styles, trade-off analysis, decision-making |

---

## 2. Online Courses & Platforms

| # | Course / Platform | Provider | Link | Notes |
|---|-------------------|----------|------|-------|
| 1 | Grokking the System Design Interview | Design Gurus (Educative) | https://www.designgurus.io/course/grokking-the-system-design-interview | The original and most recommended paid course; 20+ problems |
| 2 | Grokking the Advanced System Design Interview | Design Gurus (Educative) | https://www.designgurus.io/course/grokking-the-advanced-system-design-interview | Real-world systems — Kafka, Dynamo, Chubby, GFS, MapReduce |
| 3 | Grokking System Design Fundamentals | Design Gurus (Educative) | https://www.designgurus.io/course/grokking-system-design-fundamentals | Foundations — networking, caching, databases, load balancing |
| 4 | ByteByteGo | Alex Xu | https://bytebytego.com | Animated visual explanations, structured courses, 1M+ newsletter subscribers |
| 5 | SystemsExpert | AlgoExpert | https://www.algoexpert.io/systems/product | 25+ video walkthroughs by ex-FAANG engineers |
| 6 | Hello Interview — System Design in a Hurry | Hello Interview | https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction | Free, well-structured crash course + problem breakdowns by FAANG staff engineers |
| 7 | Hello Interview — Problem Breakdowns | Hello Interview | https://www.hellointerview.com/learn/system-design/problem-breakdowns/overview | Detailed step-by-step breakdowns of the most common interview problems |
| 8 | Exponent | Exponent | https://www.tryexponent.com/courses/system-design-interview | Video lessons + peer mock interviews |
| 9 | System Design Masterclass | Karan Pratap Singh | https://github.com/karanpratapsingh/system-design | Free open-source course covering fundamentals + real-world problems |
| 10 | MIT 6.824 Distributed Systems | MIT OCW | https://pdos.csail.mit.edu/6.824/ | Academic but excellent for understanding Raft, MapReduce, GFS, etc. |

---

## 3. GitHub Repositories

| # | Repository | Stars | Link | What It Covers |
|---|-----------|-------|------|---------------|
| 1 | donnemartin/system-design-primer | 290k+ | https://github.com/donnemartin/system-design-primer | THE comprehensive resource — concepts, interview questions, solutions with code, Anki flashcards |
| 2 | ByteByteGoHq/system-design-101 | 65k+ | https://github.com/ByteByteGoHq/system-design-101 | Visual, beginner-friendly system design concepts with diagrams |
| 3 | karanpratapsingh/system-design | 35k+ | https://github.com/karanpratapsingh/system-design | Full course covering fundamentals through real-world design problems |
| 4 | checkcheckzz/system-design-interview | 28k+ | https://github.com/checkcheckzz/system-design-interview | Curated collection of system design interview questions and resources |
| 5 | shashank88/system_design | 9k+ | https://github.com/shashank88/system_design | Topics like consistent hashing, CAP theorem, real problems |
| 6 | codekarle/system-design | — | https://github.com/codekarle/system-design | Companion repo for CodeKarle YouTube — diagrams, notes for each video |
| 7 | alex/what-happens-when | 40k+ | https://github.com/alex/what-happens-when | Deep answer to "What happens when you type google.com?" |
| 8 | binhnguyennus/awesome-scalability | 58k+ | https://github.com/binhnguyennus/awesome-scalability | Curated reading list on scalability, availability, stability patterns |
| 9 | madd86/awesome-system-design | 9k+ | https://github.com/madd86/awesome-system-design | Another curated awesome list for system design |
| 10 | InterviewReady/system-design-resources | 16k+ | https://github.com/InterviewReady/system-design-resources | Video + article resources organized by topic |
| 11 | ashishps1/awesome-system-design-resources | 20k+ | https://github.com/ashishps1/awesome-system-design-resources | Comprehensive collection including blogs, videos, and practice problems |

---

## 4. YouTube Channels & Playlists

| # | Channel | Link | What to Expect |
|---|---------|------|---------------|
| 1 | **CodeKarle** | https://www.youtube.com/@codeKarle | Structured interview-focused walkthroughs — Uber, Netflix, WhatsApp, Airbnb, Twitter, Zoom, URL Shortener |
| 2 | **Gaurav Sen** | https://www.youtube.com/@gaborsen | Core concepts (consistent hashing, load balancing) + end-to-end designs (WhatsApp, Netflix, Tinder) |
| 3 | **ByteByteGo (Alex Xu)** | https://www.youtube.com/@ByteByteGo | Animated, concise, visually-rich explainers of system design concepts and architectures |
| 4 | **Hussein Nasser** | https://www.youtube.com/@haborsen | Backend engineering deep dives — databases, proxies, protocols, networking |
| 5 | **Tech Dummies / Narendra L** | https://www.youtube.com/@TechDummiesNaworksaL | Large-scale system design walkthroughs and architecture case studies |
| 6 | **Tushar Roy** | https://www.youtube.com/@tusaboroy2525 | System design concepts and interview walkthroughs |
| 7 | **sudoCODE** | https://www.youtube.com/@sudoCODE | System design in Hindi/English — beginner-friendly approach |
| 8 | **Jordan Has No Life** | https://www.youtube.com/@JordanHasNoLife | Goes through DDIA chapter by chapter + system design problems |
| 9 | **System Design Fight Club** | https://www.youtube.com/@SDFC | Mock interviews and breakdowns |
| 10 | **InfoQ** | https://www.youtube.com/@infoq | Conference talks from top engineers on real-world architecture |
| 11 | **Martin Kleppmann (Lectures)** | https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB | University lectures on distributed systems (academic, thorough) |
| 12 | **Concept && Coding (Shreyansh)** | https://www.youtube.com/@ConceptandCoding | HLD and LLD walkthroughs with coding |
| 13 | **Arpit Bhayani** | https://www.youtube.com/@ArpitBhayani | Deep dives on database internals, distributed systems, real-world architectures |
| 14 | **System Design Interview (by Alex Xu)** | Podcast: https://podcasts.apple.com/us/podcast/id1745257325 | Podcast format — "Acing the System Design Interview" series |
| 15 | **Exponent** | https://www.youtube.com/@tryexponent | Mock system design interviews with real candidates |

---

## 5. Tech Company Engineering Blogs

These blogs provide real-world architecture insights — the foundation of great system design answers.

| # | Company | Blog URL | Notable Topics |
|---|---------|----------|---------------|
| 1 | **Netflix** | https://netflixtechblog.com | Microservices, Chaos Engineering, CDN (Open Connect), resilience, streaming |
| 2 | **Uber** | https://eng.uber.com | Real-time dispatch, geospatial indexing, Kafka at scale, Ringpop |
| 3 | **Meta (Facebook)** | https://engineering.fb.com | TAO (social graph), Memcache at scale, Cassandra, news feed ranking |
| 4 | **Google** | https://cloud.google.com/blog & https://research.google | Spanner, Bigtable, MapReduce, Borg, Colossus |
| 5 | **Amazon / AWS** | https://aws.amazon.com/blogs/architecture/ | DynamoDB, S3 internals, well-architected framework |
| 6 | **Twitter / X** | https://blog.x.com/engineering | Timeline architecture, Manhattan (KV store), snowflake IDs |
| 7 | **Airbnb** | https://medium.com/airbnb-engineering | Search ranking, payments, service-oriented architecture |
| 8 | **Stripe** | https://stripe.com/blog/engineering | Payment processing, idempotency, distributed systems |
| 9 | **LinkedIn** | https://engineering.linkedin.com/blog | Kafka (created here), Espresso, Brooklin, Feed architecture |
| 10 | **Spotify** | https://engineering.atspotify.com | Microservices, Backstage, event-driven architecture |
| 11 | **Dropbox** | https://dropbox.tech | Magic Pocket (storage), sync engine, migration off AWS |
| 12 | **Pinterest** | https://medium.com/pinterest-engineering | Real-time indexing, ads architecture, Kubernetes at scale |
| 13 | **Slack** | https://slack.engineering | Real-time messaging, Vitess migration, channel architecture |
| 14 | **Cloudflare** | https://blog.cloudflare.com | Edge computing, DNS, DDoS protection, Workers architecture |
| 15 | **GitHub** | https://github.blog/engineering/ | Git architecture at scale, availability, CI/CD |
| 16 | **Shopify** | https://shopify.engineering | Flash sales, multi-tenant architecture, Rails at scale |
| 17 | **Figma** | https://www.figma.com/blog/section/engineering/ | Real-time collaboration, multiplayer architecture, CRDTs |
| 18 | **Discord** | https://discord.com/blog (engineering posts) | Real-time messaging at scale, Elixir, data pipeline |
| 19 | **Instacart** | https://tech.instacart.com | Real-time logistics, search, marketplace design |
| 20 | **Canva** | https://canva.dev/blog/ | Rendering at scale, collaborative editing |

---

## 6. Newsletters & Blogs (Individual)

| # | Newsletter / Blog | Link | Frequency / Focus |
|---|------------------|------|-------------------|
| 1 | **ByteByteGo Newsletter** | https://blog.bytebytego.com | Weekly — visual system design deep dives (1M+ subscribers) |
| 2 | **Quastor** | https://blog.quastor.org | 3×/week — summaries of engineering blog posts from top tech companies |
| 3 | **System Design One** | https://newsletter.systemdesign.one | Weekly — curated system design content |
| 4 | **The Pragmatic Engineer** | https://newsletter.pragmaticengineer.com | Weekly — engineering culture, system design, career advice (by Gergely Orosz) |
| 5 | **High Scalability** | http://highscalability.com | Long-running blog with real-world architecture case studies |
| 6 | **Hello Interview Substack** | https://hellointerview.substack.com | System design prep strategies and problem breakdowns |
| 7 | **Architecture Notes** | https://architecturenotes.co | Visual guides to system design concepts (Redis, load balancing, etc.) |
| 8 | **DEV Community — System Design tag** | https://dev.to/t/systemdesign | Community-written articles, cheat sheets, and resource compilations |
| 9 | **GeeksforGeeks — System Design** | https://www.geeksforgeeks.org/system-design-tutorial/ | Comprehensive tutorials and problem walkthroughs |
| 10 | **Medium — System Design tag** | https://medium.com/tag/system-design | Large collection of community-written design articles and case studies |

---

## 7. Reddit Communities

| # | Subreddit | Link | What You'll Find |
|---|-----------|------|-----------------|
| 1 | **r/systemdesign** | https://reddit.com/r/systemdesign | Dedicated to system design discussions, resource sharing, mock interview prep |
| 2 | **r/ExperiencedDevs** | https://reddit.com/r/ExperiencedDevs | Senior+ engineers discussing interview prep, system design at a higher level |
| 3 | **r/cscareerquestions** | https://reddit.com/r/cscareerquestions | General career advice including system design interview tips and resource threads |
| 4 | **r/leetcode** | https://reddit.com/r/leetcode | Some system design discussion threads alongside coding prep |
| 5 | **r/softwarearchitecture** | https://reddit.com/r/softwarearchitecture | Architecture patterns, trade-offs, and design discussions |
| 6 | **r/distributed** | https://reddit.com/r/distributed | Distributed systems concepts, papers, and discussions |

### Top Reddit Threads to Look For
- "How I prepared for system design interviews at FAANG" mega-threads on r/cscareerquestions
- Weekly system design discussion threads on r/systemdesign
- Resource compilation posts on r/ExperiencedDevs
- "What resources helped you the most?" posts across all the above subreddits

---

## 8. Mock Interview Platforms

| # | Platform | Link | Type |
|---|----------|------|------|
| 1 | **Pramp** | https://www.pramp.com | Free peer-to-peer mock interviews |
| 2 | **interviewing.io** | https://interviewing.io | Anonymous mock interviews with real engineers |
| 3 | **Exponent** | https://www.tryexponent.com | Structured courses + mock interviews |
| 4 | **Hello Interview** | https://www.hellointerview.com | AI-powered system design practice with feedback |
| 5 | **Prepfully** | https://prepfully.com | Mock interviews with FAANG employees |
| 6 | **IGotAnOffer** | https://igotanoffer.com | Mock interviews and coaching for big tech |

---

## 9. Research Papers (Classic Distributed Systems Papers)

Understanding these papers gives you a significant edge in system design interviews.

| # | Paper | Year | Key Concept |
|---|-------|------|-------------|
| 1 | *Dynamo: Amazon's Highly Available Key-Value Store* | 2007 | Consistent hashing, vector clocks, sloppy quorum |
| 2 | *Bigtable: A Distributed Storage System for Structured Data* | 2006 | Column-family store, SSTables, tablet servers |
| 3 | *MapReduce: Simplified Data Processing on Large Clusters* | 2004 | Distributed batch processing paradigm |
| 4 | *The Google File System (GFS)* | 2003 | Distributed file system, chunk servers, master |
| 5 | *Spanner: Google's Globally-Distributed Database* | 2012 | TrueTime, external consistency, global transactions |
| 6 | *Kafka: A Distributed Messaging System for Log Processing* | 2011 | Event streaming, partitioned log, consumer groups |
| 7 | *Cassandra: A Decentralized Structured Storage System* | 2010 | Wide-column store, gossip protocol, tunable consistency |
| 8 | *Raft: In Search of an Understandable Consensus Algorithm* | 2014 | Leader election, log replication (simpler than Paxos) |
| 9 | *Paxos Made Simple* | 2001 | Distributed consensus algorithm |
| 10 | *TAO: Facebook's Distributed Data Store for the Social Graph* | 2013 | Read-optimized graph store, caching |
| 11 | *Zanzibar: Google's Consistent, Global Authorization System* | 2019 | Permission/authorization at scale |
| 12 | *Scaling Memcache at Facebook* | 2013 | Caching at extreme scale, consistency challenges |

---

## 10. Concepts & Cheat Sheets

### Core Topics to Master
- **Networking**: DNS, CDN, load balancers (L4 vs L7), reverse proxy
- **Storage**: SQL vs NoSQL, CAP theorem, ACID vs BASE, sharding, replication
- **Caching**: Cache-aside, write-through, write-back, eviction policies (LRU, LFU)
- **Message Queues**: Kafka, RabbitMQ, SQS — pub/sub vs point-to-point
- **Databases**: Relational, document, columnar, graph, time-series, key-value
- **APIs**: REST vs GraphQL vs gRPC, rate limiting, pagination, idempotency
- **Consistency Models**: Strong, eventual, causal consistency, linearizability
- **Scaling Patterns**: Horizontal vs vertical, database partitioning, read replicas
- **Microservices**: Service discovery, API gateway, circuit breaker, saga pattern
- **Real-Time**: WebSockets, SSE, long polling, MQTT
- **Search**: Inverted index, Elasticsearch, ranking algorithms
- **Monitoring**: Metrics, logging, tracing, alerting (the three pillars of observability)

### Useful Cheat Sheets
- ByteByteGo visual cheat sheets (available on their site and social media)
- System Design Primer Anki flashcards: https://github.com/donnemartin/system-design-primer#anki-flashcards
- Hello Interview patterns page: https://www.hellointerview.com/learn/system-design/in-a-hurry/patterns
- Design Gurus System Design Roadmap: https://www.designgurus.io/path/system-design-interview-playbook

---

## 11. Recommended Study Plan

| Phase | Focus | Duration | Resources |
|-------|-------|----------|-----------|
| **1. Fundamentals** | Networking, databases, caching, load balancing, CAP theorem | 2-3 weeks | System Design Primer, Grokking Fundamentals, ByteByteGo basics |
| **2. Deep Knowledge** | Read DDIA or Alex Xu's books cover-to-cover | 3-4 weeks | DDIA, System Design Interview Vol 1 & 2 |
| **3. Problem Practice** | Work through 20-30 common design problems | 3-4 weeks | Hello Interview, Grokking, CodeKarle, Gaurav Sen |
| **4. Company Blogs** | Study real-world architectures from top companies | 1-2 weeks | Netflix, Uber, Meta, Google engineering blogs |
| **5. Mock Interviews** | Practice with peers or platforms | 1-2 weeks | Pramp, interviewing.io, Exponent |

---

*Last updated: March 2026*

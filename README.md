# System Design

A comprehensive, structured collection of **67 system design problems with detailed solutions** — built from scratch using AI-assisted research and generation.

Every solution follows a consistent 11-section template mirroring a real 45-60 minute system design interview, complete with architecture diagrams, Mermaid sequence diagrams, back-of-the-envelope estimations, API designs, data models, deep dives, and trade-off analysis.

---

## Repository Structure

```
system-design/
├── README.md                  # This file
├── CHANGELOG.md               # Version history
├── resources.md               # Exhaustive list of learning resources
├── problems.md                # Master list of all 67 problems
└── solutions/
    ├── solution-template.md   # Template every solution follows
    ├── easy/                  # 14 solutions
    ├── medium/                # 38 solutions
    └── hard/                  # 15 solutions
```

---

## What's Inside

### resources.md
Exhaustive collection of system design resources across 11 categories: books, online courses, GitHub repos, YouTube channels, engineering blogs (20 companies), newsletters, Reddit communities, mock interview platforms, research papers, cheat sheets, and a recommended study plan.

### problems.md
Master list of 67 system design problems organized by category (Social Media, Messaging, Streaming, E-Commerce, Infrastructure, etc.) with difficulty ratings and source attribution.

### solution-template.md
The standardized 11-section template used for every solution:

1. **Requirements Clarification** — FRs, NFRs, out of scope
2. **Back-of-the-Envelope Estimation** — DAU, RPS, storage, bandwidth, cache
3. **API Design** — REST endpoints with request/response
4. **Data Model / Schema Design** — DB choice, entities, relationships
5. **High-Level Design** — ASCII architecture diagram + component table
6. **Core Workflow** — Mermaid sequence diagram + step-by-step walkthrough
7. **Deep Dive** — 2-3 critical components with trade-off tables
8. **Scalability & Performance** — Scaling per layer, sharding, optimizations
9. **Reliability & Fault Tolerance** — Failure scenarios, durability, availability
10. **Monitoring & Observability** — Key metrics, logging, tracing
11. **Trade-offs & Alternatives** — Decision summary table

### solutions/

#### Easy (14 problems)
| # | Problem |
|---|---------|
| 32 | Search Autocomplete |
| 38 | Pastebin |
| 39 | URL Shortener |
| 44 | UPI (Unified Payments Interface) |
| 45 | Rate Limiter |
| 46 | Load Balancer |
| 47 | CDN (Content Delivery Network) |
| 48 | Distributed Cache |
| 49 | Distributed Key-Value Store |
| 55 | Unique ID Generator |
| 62 | Authentication System |
| 65 | Parking Lot |
| 66 | Vending Machine |
| 67 | Elevator System |

#### Medium (38 problems)
| # | Problem |
|---|---------|
| 1 | Twitter / X |
| 2 | Instagram |
| 3 | Facebook |
| 4 | Facebook News Feed |
| 5 | TikTok |
| 6 | Reddit |
| 7 | LinkedIn |
| 8 | Pinterest |
| 9 | WhatsApp |
| 10 | Facebook Messenger |
| 11 | Slack |
| 12 | Discord |
| 13 | Notification Service |
| 14 | Email / Mail Server |
| 16 | YouTube |
| 17 | Spotify |
| 24 | Amazon E-Commerce |
| 25 | Amazon Sales Ranking |
| 26 | Shopify |
| 27 | Airbnb |
| 28 | Hotel Reservation |
| 29 | Flight Booking |
| 31 | Google Search |
| 33 | Web Crawler |
| 34 | Recommendation System |
| 40 | Payment System |
| 41 | Digital Wallet |
| 42 | Mint (Personal Finance) |
| 50 | Distributed Message Queue |
| 51 | Distributed Job Scheduler |
| 54 | Scaling on AWS |
| 56 | Analytics Platform |
| 57 | Ads Aggregation |
| 58 | Gaming Leaderboard |
| 59 | Newsfeed / Activity Feed |
| 60 | Online Code Editor |
| 63 | Online Multiplayer Game |
| 64 | Tinder / Dating App |

#### Hard (15 problems)
| # | Problem |
|---|---------|
| 15 | Netflix |
| 18 | Zoom / Video Conferencing |
| 19 | Live Streaming (Twitch) |
| 20 | Uber / Lyft |
| 21 | Google Maps |
| 22 | Yelp / Nearby Places |
| 23 | Food Delivery (DoorDash) |
| 30 | Ticket Booking (BookMyShow) |
| 35 | Dropbox / Google Drive |
| 36 | Google Docs |
| 37 | Distributed Cloud Storage (S3) |
| 43 | Stock Exchange |
| 52 | Distributed Locking Service |
| 53 | Code Deployment System |
| 61 | Distributed Web Crawler |

---

## How to Use This Repo

**For interview prep:** Pick a problem from `problems.md`, try solving it on your own using `solution-template.md` as a guide, then compare with the solution in `solutions/`.

**For study:** Start with `resources.md` to build foundational knowledge, then work through problems by difficulty — easy first, then medium, then hard.

**For quick reference:** Each solution is self-contained. Jump directly to any problem you need to review.

---

## The Prompt That Started It All

This entire repository was generated in a single conversation using Claude (Anthropic). Here is the original prompt and the iterative refinements that shaped the project:

### Original Prompt

> I want to prepare for the system design interview. For that I want you to:
>
> 1. Prepare an exhaustive list of resources where we can find system design related problems, problems and solutions and create a file named `resources.md` in the system-design directory shared with you. To prepare the list of resources you can look for popular tech blogs, medium articles, list system-design related sub-reddits, go through individual sub-reddit's top posts for resources, refer YouTube playlists like @codekarle and many others.
>
> 2. Once you have created `resources.md`, wait for me to review it and once I ask you to proceed for the next step then list all the problems mentioned on all the sources in a file named `problems.md` in the system-design directory shared with you.
>
> 3. Once I review and give you the go ahead then create a file named `solution-template.md` in which we will define the format in which each problem will be solved.
>
> 4. Once we agreed on `solution-template.md` then spawn multiple agents to prepare solutions for all problems listed in `problems.md` and name the solution file as `<number>_<problem_name>.md`. E.g. `1_URL_Shortener.md`

### Refinements During the Conversation

- **Template improvement:** Added Mermaid sequence diagrams to the Core Workflow section (Section 5.3) so diagrams render properly in any markdown viewer (GitHub, VS Code, Obsidian, etc.)

- **Directory structure:** Solutions organized by difficulty instead of flat files:
  ```
  solutions/
  ├── easy/
  ├── medium/
  └── hard/
  ```

- **Numbering:** Each solution retains its original problem number from `problems.md` (e.g., `39_URL-Shortener.md` in `easy/`, not renumbered per folder).

---

## Sources Researched

Solutions and resources were compiled from:

- **GitHub:** System Design Primer (donnemartin), awesome-system-design-resources, ByteByteGo system-design-101, karanpratapsingh/system-design, checkcheckzz/system-design-interview
- **Courses:** Grokking the System Design Interview (Design Gurus), ByteByteGo, Hello Interview
- **YouTube:** CodeKarle, Gaurav Sen, ByteByteGo, Hussein Nasser, Arpit Bhayani, Jordan Has No Life, Exponent
- **Engineering Blogs:** Netflix, Uber, Meta, Google, Amazon, Twitter, Stripe, LinkedIn, Spotify, Dropbox, Discord, Figma, Cloudflare, and more
- **Books:** Designing Data-Intensive Applications (Kleppmann), System Design Interview Vol 1 & 2 (Alex Xu)
- **Papers:** Dynamo, Bigtable, GFS, Spanner, Kafka, Raft, Paxos, TAO, Zanzibar

---

## Contributing

Found an error, want to add a new problem, or improve a solution? PRs are welcome!

---

## License

This repository is for educational purposes. Solutions represent one possible approach — system design is inherently open-ended with multiple valid solutions.

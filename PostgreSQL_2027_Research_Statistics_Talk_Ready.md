# PostgreSQL Community Engagement Research — Statistics for the 2027 Learning Roadmap

**Research snapshot:** 14 December 2026  
**Purpose:** Measure how engagement changed across the supplied PostgreSQL community platforms, examine the technical-topic mix where aggregate topic data exists, and use those signals alongside conference programmes to inform what PostgreSQL professionals should learn in 2027.

> **Central message for the talk:** PostgreSQL community engagement has changed across the platforms in this study. First measure the volume and participation shift; then examine what share of the available mailing-list activity was associated with each PostgreSQL topic; finally consider what professionals should learn next. Every message counts as engagement, including greetings and social messages. Topic classification is a separate analysis and does not need to account for every message.

---

## 1. Executive summary — talk-ready findings

1. **The supplied chat exports show a substantial engagement decline after 2023.** From 2024 to 2025, user-message counts fell by approximately 52% in Telegram group 1, 53% in Telegram group 2 and 62% in the WhatsApp export. These are trends in the supplied groups, not a measurement of the entire PostgreSQL community.
2. **The decline appears across three independently exported chat communities.** From 2023 to 2025, the corresponding reductions were approximately 61%, 70% and 74%.
3. **The mailing-list archive also shows lower email-record volume.** PostgreSQL-general CSV records fell from 952 in 2023 and 929 in 2024 to 528 in 2025; January–October 2026 contains 217 records. These are archived email records, not a verified count of unique discussion threads.
4. **Participation also changed in the WhatsApp export.** Active sender strings fell from 476 in 2023 to 314 in 2025, while messages per sender string fell from 15.2 to 6.1. Sender strings are not verified unique people.
5. **Topic distribution is a second, separate view.** The PostgreSQL-general dataset has existing topic labels for some records and an Other/Misc category for 49.9% of all records. Topic percentages should be read against the full 2,626-record denominator; it is acceptable—and expected—that PostgreSQL topic categories do not explain every community message.
6. **AI references are more visible as a share of the smaller chat-message population, but remain a small minority.** This is a lexical signal, not proof of AI adoption, migration to AI, or causation.
7. **Conference programmes show both emerging AI themes and enduring PostgreSQL engineering depth.** Internals, performance, HA, recovery, security and migration remain prominent alongside AI/LLM/agentic sessions.
8. **The 2027 learning implication:** retain deep PostgreSQL fundamentals while expanding into cloud/platform engineering, automation, security and safe AI-enabled DBA workflows.

**Measurement rule:** Every user message counts toward platform engagement, regardless of whether it is technical, social, a greeting, an announcement or a reply. Service/system entries are reported separately where available. Topic analysis is performed separately on the dataset that has topic labels; do not force every message into a PostgreSQL category.

---

## 2. Dataset inventory

| Source | Ingested records | Date coverage | Interpretation |
|---|---:|---|---|
| Telegram — `pgsql` / PostgreSQL | **502,102 user messages** | 28 Apr 2016 – 13 Dec 2026 | Large long-running community export |
| Telegram — PostgreSQL | **66,490 user messages** | 22 Jul 2018 – 12 Dec 2026 | Second community export |
| WhatsApp — PostgreSQL Experts | **27,788 user messages** | 5 Jul 2018 – 26 Feb 2026 | Practitioner group export |
| PostgreSQL-general CSV | **2,626 email records** | Jan 2023 – Oct 2026 | Archived mailing-list records with existing topic labels |
| WildChat parts 1 + 2 | **6,539 rows**; **4,820 unique conversation hashes** | 2 Jan 2024 – 31 Jul 2025 | Candidate AI conversations/prompts |
| PGConf / PGHyd programmes | Programmes supplied | 2025–2026 | Conference and training agenda signals |

### Community message inventory

| Source | User messages | Service/system entries (where counted separately) | Unique sender strings |
|---|---:|---:|---:|
| Telegram group 1 | 502,102 | 33,674 | 9,076 |
| Telegram group 2 | 66,490 | 2,790 | 1,738 |
| WhatsApp | 27,788 | 1,866 | 958 |

**Community total:** 596,380 user messages across the three exports.

**Important:** Sender strings are not verified unique people. Do not add sender counts across platforms. Message counts are not question counts or unique discussion threads. Telegram exports may contain overlapping people or cross-posted content; do not interpret the combined total as unique PostgreSQL discussions.

---

## 3. Community activity over time

### Annual message counts

These are parsed user-message counts in the supplied exports. All user messages count as engagement, including social messages and greetings. Telegram group 1 began in 2016; the table below starts at 2018 to align the three sources. WhatsApp ends in February 2026, so its 2026 figure is not a full-year comparison.

| Year | Telegram group 1 | Telegram group 2 | WhatsApp |
|---|---:|---:|---:|
| 2018 | 49,648 | 868 | 1,435 |
| 2019 | 58,167 | 9,242 | 4,915 |
| 2020 | 60,477 | 11,593 | 2,963 |
| 2021 | 56,803 | 19,566 | 2,027 |
| 2022 | 63,425 | 10,742 | 2,054 |
| 2023 | **67,115** | 6,995 | **7,238** |
| 2024 | 54,492 | 4,572 | 5,026 |
| 2025 | 26,188 | 2,130 | 1,906 |
| 2026* | 10,150 | 782 | 224 |

\*2026 Telegram exports run through 12–13 December; WhatsApp runs only through 26 February.

### 2024 → 2025 change

| Source | 2024 messages | 2025 messages | Change |
|---|---:|---:|---:|
| Telegram group 1 | 54,492 | 26,188 | **−51.9%** |
| Telegram group 2 | 4,572 | 2,130 | **−53.4%** |
| WhatsApp | 5,026 | 1,906 | **−62.1%** |

### 2023 → 2025 change

| Source | 2023 messages | 2025 messages | Change |
|---|---:|---:|---:|
| Telegram group 1 | 67,115 | 26,188 | **−61.0%** |
| Telegram group 2 | 6,995 | 2,130 | **−69.5%** |
| WhatsApp | 7,238 | 1,906 | **−73.7%** |

### Indexed trend (2023 = 100)

| Year | Telegram group 1 | Telegram group 2 | WhatsApp |
|---|---:|---:|---:|
| 2023 | 100.0 | 100.0 | 100.0 |
| 2024 | 81.2 | 65.4 | 69.4 |
| 2025 | 39.0 | 30.5 | 26.3 |

**Talk interpretation:** All three supplied exports show a strong decline in message volume after 2023. This is a robust observation about these exports. It does **not** prove that global PostgreSQL community activity declined, that the number of active PostgreSQL engineers fell, or that AI caused the change.

### WhatsApp participation signal

| Year | Active sender strings | Messages | Messages per sender string |
|---|---:|---:|---:|
| 2023 | 476 | 7,238 | 15.2 |
| 2024 | 456 | 5,026 | 11.0 |
| 2025 | 314 | 1,906 | 6.1 |

This suggests that both message volume and the number of distinct sender strings decreased in this export. Sender strings are not verified individual identities.

---

## 4. PostgreSQL-general: email engagement and topic mix

**Dataset:** 2,626 archived email records, January 2023–October 2026. The source provides 14 topic labels. For this section, each archived email record contributes to total mailing-list engagement. The topic labels provide a separate view of the subject mix; they are not a requirement that every record be assigned to a PostgreSQL technical topic.

### Topic distribution — percentage of all mailing-list records

| Topic | Records | Share of all 2,626 |
|---|---:|---:|
| SQL / Functions / PL/pgSQL | 239 | 9.1% |
| Query Performance / Indexing | 179 | 6.8% |
| Replication / HA / DR | 170 | 6.5% |
| Backup / Recovery / PITR | 145 | 5.5% |
| Install / Config / Upgrade / Extension | 140 | 5.3% |
| Security / Auth / Permissions | 126 | 4.8% |
| Schema / DDL / Design | 96 | 3.7% |
| VACUUM / Bloat / MVCC / Freeze | 62 | 2.4% |
| Connection / Pooling / Drivers | 53 | 2.0% |
| Migration (to/from PostgreSQL) | 38 | 1.4% |
| Locking / Deadlock / Concurrency | 37 | 1.4% |
| Monitoring / Stats / Logging | 22 | 0.8% |
| AI / Vector / pgvector | 9 | 0.3% |
| Other / Misc | 1,310 | 49.9% |
| **Total** | **2,626** | **100%** |

The six largest named technical categories (SQL, performance, replication, backup, install/configuration and security) total **999 records**, or **38.0% of all 2,626 mailing-list records**. Within the 1,316 records assigned to a named non-Misc category, they account for 75.9%. Both denominators are useful, but the full-dataset share is the appropriate measure when describing each topic as a share of total mailing-list engagement.

**Other/Misc:** 1,310 records (49.9%) remain in this category. They still count fully toward mailing-list engagement. They are not discarded merely because they do not fit the selected topic labels. The existing labels are a separate descriptive classification, not a complete accounting of all engagement.

### Annual mailing-list volume

| Year | Records | Average per month |
|---|---:|---:|
| 2023 | 952 | 79.3 |
| 2024 | 929 | 77.4 |
| 2025 | 528 | 44.0 |
| 2026 Jan–Oct | 217 | 21.7 |

2023–2024 were relatively stable; 2025 and the first ten months of 2026 show lower volume. The 2026 period is incomplete.

### Category changes: 2023 → 2025

| Topic | 2023 | 2025 | Change |
|---|---:|---:|---:|
| SQL / Functions / PL/pgSQL | 98 | 44 | **−55%** |
| Connection / Pooling / Drivers | 27 | 9 | **−67%** |
| Migration to/from PostgreSQL | 17 | 3 | **−82%** |
| Schema / DDL / Design | 37 | 14 | **−62%** |
| VACUUM / Bloat / MVCC / Freeze | 23 | 8 | **−65%** |
| Install / Config / Upgrade / Extension | 44 | 26 | **−41%** |
| Query Performance / Indexing | 63 | 38 | **−40%** |
| Replication / HA / DR | 61 | 36 | **−41%** |
| Backup / Recovery / PITR | 40 | 34 | **−15%** |

These are email-record counts under the CSV's existing topic labels. They are not counts of unique semantic questions or verified discussion threads, and they do not prove that the underlying engineering need has disappeared.

### Examples of topics represented in the mailing-list records

- **SQL and PL/pgSQL:** function return types, ambiguous references, interval/date calculations, set-returning functions, type resolution and query semantics.
- **Performance and indexing:** planner estimates, partial indexes, hash joins, work_mem, GIN/GiST behavior, EXPLAIN and unexpected plans.
- **Replication and HA:** corrupt or retained WAL, logical replication behavior, replication slots, pg_rewind, lag and crash recovery.
- **Backup and recovery:** missing history/WAL files, restore conflicts, crash recovery behavior, authentication compatibility and recovery targets.
- **Install/configuration/upgrade:** major-version upgrades, ICU/locale behavior, extension installation and platform-specific setup.
- **Security:** Active Directory authentication, grants, public schema privileges, RLS, role behavior and transactional semantics of GRANT/REVOKE.
- **VACUUM/MVCC:** wraparound prevention, TOAST bloat, buffer pins, snapshots and VACUUM versus VACUUM FULL.
- **Concurrency:** deadlocks, concurrent index operations, lock behavior and dynamic partition creation under write load.

---

## 5. AI / LLM signals in community messages

A preliminary lexical scan was run across Telegram and WhatsApp for terms including `AI`, `artificial intelligence`, `LLM`, `GPT`, `ChatGPT`, `Copilot`, `Claude`, `Gemini`, `RAG` and `agentic`.

### Share of messages containing one or more AI/LLM terms

| Source | 2023 | 2024 | 2025 | 2026* |
|---|---:|---:|---:|---:|
| Telegram group 1 | 0.13% | 0.13% | 0.24% | 0.62% |
| Telegram group 2 | 0.56% | 0.48% | 0.70% | 4.35% |
| WhatsApp | 0.69% | 0.82% | 1.15% | 4.91% |

\*WhatsApp 2026 covers January–February; Telegram covers most of 2026. The 2026 Telegram group 2 denominator is small (782 messages).

A combined exploratory count across the Telegram exports found approximately 124 AI-term matches in 2023, 93 in 2024, 77 in 2025 and 97 in 2026 through the export dates. Treat these as lexical matches, not verified AI-related technical questions.

**Interpretation:** AI-related terms occupy a larger share of a smaller message population. The absolute number of matches did not rise continuously. This does not demonstrate that AI caused the decline in community messages.

---

## 6. WildChat: AI prompt dataset quality and signals

### Dataset profile

| Metric | Result |
|---|---:|
| Part 1 rows | 6,210 |
| Part 2 rows | 329 |
| Total rows | **6,539** |
| Unique conversation hashes | **4,820** |
| Repeated hash rows | **1,719** |
| Distinct exact first-prompt texts | **3,028** |
| Date range | 2 Jan 2024 – 31 Jul 2025 |
| Languages represented | 30+ |
| English rows | 4,942 (75.6%) |
| Russian rows | 1,130 (17.3%) |
| gpt-4o-2024-08-06 rows | 4,766 (72.9%) |
| Median turn count | 2 |
| 90th percentile turn count | 2 |
| Maximum turn count | 230 |

### Major sampling anomaly

- **4,662 of 6,539 rows (71.3%)** are dated November 2024.
- After deduplicating conversation hashes, **2,963 of 4,820 records (61.5%)** remain in November 2024.
- One repeated recruiter/job-description prompt appears 771 times.
- A lexical scan identifies 4,645 hash-level records containing PostgreSQL-related terms, but many are not genuine PostgreSQL technical questions.
- 494 hash-level prompts exceed 50,000 characters.

### How to use this source

Potentially useful for studying:
- SQL generation and conversion;
- PostgreSQL application-development tasks;
- troubleshooting and explanation requests;
- database administration prompts;
- pgvector, embeddings and RAG-related tasks.

Do **not** present 4,645 as the number of PostgreSQL AI questions. Job descriptions, recruitment tasks and unrelated prompts can mention PostgreSQL without asking a PostgreSQL engineering question. The export contains the first user prompt and turn count, not complete dialogue content.

An earlier extraction was discussed with 837,989 scanned records and 913 candidate conversations. Its relationship to this two-file export (6,539 rows) has not been established. Keep those extraction stages separate until provenance is reconciled.

---

## 7. Conference programme signals: PGConf / PGHyd 2025–2026

The supplied PGConf India 2026 programme contains **seven agenda slots explicitly mentioning AI, LLMs or agentic AI** in the reviewed programme classification. Two of the eight training workshops explicitly focused on AI/agentic AI.

Examples of AI-oriented programme themes:
- Agentic AI with Semantic Kernel and Graph RAG on PostgreSQL.
- Agentic AI applications with Google Cloud.
- SQL rewrites using LLMs.
- PostgreSQL and Artificial Intelligence.
- Oracle-to-PostgreSQL modernization with AI.
- PostgreSQL on Azure with AI and developer workflows.
- Migration validation with agentic AI.

These seven agenda slots include different event types, including keynotes and sponsor sessions. They must not be represented as seven independent community-contributed technical talks.

### PostgreSQL engineering themes remain prominent

The same programme features:
- SSI and transaction isolation;
- MVCC and tuple lifecycle;
- buffer management and memory;
- WAL and crash recovery;
- logical and physical replication;
- quorum, split-brain and failover;
- locking and concurrency;
- query performance and SQL optimization;
- security, migration and modernization.

Examples include:
- Deep Dive into SSI: Serializable Snapshot Isolation in PostgreSQL.
- The Life of a Tuple in Logical Replication.
- Beyond shared_buffers: On-Demand Memory in Modern PostgreSQL.
- Understanding Locking and Concurrency in PostgreSQL.
- From Disk to Data: Exploring PostgreSQL's Buffer Management.
- The End of ANALYZE Hell: PostgreSQL 18's Statistics Preservation Story.
- Inside PostgreSQL High Availability: Quorum, Split-Brain, and Failover at Scale.
- PostgreSQL Internals Deep Dive: From Startup to Crash Recovery, Physical Replication and Beyond.

**Interpretation:** AI is becoming more visible in conference programming, but it is appearing alongside—not instead of—deep PostgreSQL engineering.

---

## 8. Evidence-based learning priorities for 2027

The following are roadmap recommendations derived from the recurring mailing-list categories, community discussions and conference programme signals. They are not a statistically computed ranking of all PostgreSQL skills.

### Master — core PostgreSQL engineering

1. **SQL and PL/pgSQL:** type resolution, functions, query semantics, dynamic SQL and advanced SQL.
2. **Performance engineering:** EXPLAIN ANALYZE, planner estimates, statistics, indexing, joins, memory and workload benchmarking.
3. **HA and replication:** physical/logical replication, WAL, synchronous commit, slots, failover, Patroni and recovery.
4. **Backup and recovery:** pg_dump/pg_restore, parallel restore, physical backup, WAL archiving, PITR and restore validation.
5. **PostgreSQL internals:** MVCC, locks, vacuum, memory, buffers, transaction processing and crash recovery.

### Expand — production and platform capability

6. **Security:** roles, grants, SCRAM, TLS, LDAP/AD, RLS and least privilege.
7. **Cloud and platform engineering:** managed PostgreSQL, AWS/Azure, Kubernetes, infrastructure as code, observability and cost control.
8. **Migration and modernization:** Oracle/SQL Server migration, compatibility, data validation, CDC, cutover and rollback.
9. **Automation and operations:** repeatable provisioning, configuration management, scripting, monitoring and incident response.
10. **Connection and application integration:** PgBouncer, libpq, drivers, connection capacity and prepared-statement behavior.

### Explore — emerging capabilities

11. **AI-enabled DBA workflows:** LLM-assisted troubleshooting, SQL review and operational knowledge retrieval.
12. **RAG and pgvector:** embeddings, vector indexing, hybrid retrieval and evaluation.
13. **Agentic database operations:** safe automation, approvals, tool permissions, observability and rollback.
14. **AI output validation:** verify generated SQL, execution plans, scripts, configuration and operational recommendations against PostgreSQL behavior.

---

## 9. Suggested talk-ready conclusions

### Finding 1 — Community engagement has fallen in the supplied chat exports
**All three supplied chat exports show a substantial reduction in user-message volume from 2024 to 2025: approximately 52–62%.** The same direction is visible in the 2023–2025 comparison. This is evidence about the supplied groups, not the entire global PostgreSQL community.

### Finding 2 — The mailing list shows a similar reduction in archived email volume
PostgreSQL-general records were 952 in 2023, 929 in 2024, 528 in 2025 and 217 in the first ten months of 2026. Compare full years with full years; treat 2026 as partial.

### Finding 3 — Participation changed as well as message volume
In the WhatsApp export, both active sender strings and messages per sender string declined between 2023 and 2025. This suggests reduced activity in that export, while recognizing that sender strings are not verified people.

### Finding 4 — Topic mix is not the same as total engagement
The mailing-list topic labels show where some of the email activity was concentrated. Other/Misc remains part of the total. A topic's percentage is measured against all 2,626 records, not only the records assigned to technical categories. Greetings and social messages still count as engagement even when they do not belong to a PostgreSQL topic.

### Finding 5 — AI is a possible contextual signal, not an established cause
AI-related terms occupy a larger share of a smaller message population. Neither the community exports nor the WildChat sample establish that AI caused the engagement decline or that participants migrated to AI tools.

### Finding 6 — The 2027 PostgreSQL professional needs fundamentals plus modern capabilities
Conference programmes continue to emphasize deep PostgreSQL engineering while adding AI, LLM and agentic themes. The learning roadmap should reflect both.

### Suggested closing line
> The question is not just what PostgreSQL professionals discussed. It is how the community's engagement changed, where the conversations were happening, and what skills matter next.

---

## 10. Research limitations — do not overclaim

1. **The exports are not the entire PostgreSQL community.** Findings describe only the supplied Telegram groups, WhatsApp group and mailing-list archive.
2. **Coverage periods differ.** WhatsApp ends in February 2026; the Telegram exports run through December 2026; PostgreSQL-general CSV collection ends in October 2026. Do not compare partial 2026 totals directly with full-year totals.
3. **User messages and service/system entries are different units.** The chat totals in the main engagement tables count user messages; system entries are shown separately where available.
4. **Sender strings are not verified people.** One person may use different names or handles, and a sender identity may not map one-to-one to a person.
5. **Cross-platform overlap is not reconciled.** Do not add sender counts and call them unique people. The combined 596,380 is a sum of user messages in three exports, not a deduplicated count of unique people or conversations.
6. **Email records are not automatically unique discussion threads.** The PostgreSQL-general CSV contains 2,626 unique normalized Message-IDs, but that does not establish 2,626 distinct conversations. For engagement-volume reporting, call them email records.
7. **Topic labels do not need to explain all engagement.** The 1,310 Other/Misc records (49.9%) remain part of total mailing-list activity. Do not force social messages, greetings or uncategorized content into PostgreSQL technical categories.
8. **Topic percentages depend on the denominator.** When describing a topic's share of mailing-list engagement, divide by all 2,626 records. A percentage calculated only among named technical categories answers a different question and must be labelled accordingly.
9. **The supplied keyword-consistency check is not a gold-standard accuracy study.** A user-supplied review reports 1,214 of 1,307 selected classified records (92.9%) as keyword-consistent. Treat this as a keyword-consistency signal, not independently validated classification accuracy. The 1,307 denominator excludes the nine AI/Vector records from the 1,316 non-Misc records; document that denominator if quoting it.
10. **WildChat is highly skewed.** November 2024 dominates the export; repeated hashes and prompts occur; keyword matches include non-technical content. It is not representative enough to measure PostgreSQL engineers' AI usage or explain community engagement changes.
11. **Conference agendas are curated programmes.** Separate technical talks, keynotes, sponsor sessions, workshops, lightning talks and non-technical events before making comparisons.
12. **Declining public activity does not prove declining need or migration.** It may reflect channel choice, group lifecycle, export coverage, participation patterns or other factors. No causal link between AI and the decline has been established.
13. **A rare topic can still be critical.** Disaster recovery, security and corruption handling may be infrequent but high consequence.

---

## 11. Recommended next research step

For the engagement-shift talk, the next work should stay lightweight and aggregate-focused:

1. Produce a clean monthly and yearly message-count chart for each supplied chat platform.
2. Keep service/system entries separate from user messages.
3. Show monthly active sender strings and messages per sender where the export supports them.
4. Show PostgreSQL-general email-record volume by month and year, clearly marking the January–October 2026 partial period.
5. Present the existing mailing-list topic distribution as a separate view, with topic shares calculated against all 2,626 records and Other/Misc retained in the denominator.
6. Use conference programmes to contextualize the 2027 learning roadmap.
7. Discuss AI as a possible factor or parallel ecosystem shift, not as a proven explanation for declining public engagement.

There is no need to parse and classify every message in the half-million-message chat exports to answer the primary engagement question. Use aggregate counts already extracted; only perform additional content analysis if a specific claim genuinely requires it.

**Use the statistics as descriptive evidence about the supplied archives. Keep each denominator, date range and platform visible. The central result is the change in observed community engagement—not a count of unique technical questions.**

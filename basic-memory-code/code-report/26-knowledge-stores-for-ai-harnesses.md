# Knowledge stores for AI harnesses

[Collection index](README.md)

**Basic Memory is a Markdown knowledge base for AI agents.** It combines editable records, a knowledge graph, and hybrid search. Basic Memory indexes observations and named relations from notes in SQLite or PostgreSQL. A harness can find a decision by keyword or meaning, then follow its recorded links to supporting evidence. [Data model](03-data-model-and-note-format.md) · [Search, storage, and graph context](06-indexing-search-and-context.md)

This survey groups systems by what the harness can write, how it can query that data, and what the result establishes. It draws on project documentation, standards, and original research reviewed through 2026-11-25. The workload examples and selection criteria are design judgments. The survey does not rank market share or report measured product performance.

## 1. Stores that own the records

First identify the unit the harness can read or change. Several products support more than one of these models.

| Family and examples | Unit and native operation | Good harness workload | Important boundary |
| --- | --- | --- | --- |
| Files and object stores. [Obsidian](https://obsidian.md/help/data-storage) · [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) | Open a file by path or fetch an object by bucket and key. A file can hold Markdown, JSON Lines, a PDF, or an image. | Keep an editable decision or the original evidence behind a citation. | A path or object key addresses content. Searching inside the content needs a scan, parser, or index. |
| Key-value stores. [Redis](https://redis.io/docs/latest/develop/using-commands/keyspace/) | Read or replace a value by key. A key can have an expiration time. | Fetch a session setting or reuse a recent tool result. | Expiration and [eviction settings](https://redis.io/docs/latest/develop/reference/eviction/) matter if the only copy of a record is here. |
| Wide-column stores. [Apache Cassandra](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/data-modeling_logical.html) | Select a partition by key, then read rows in clustering-key order. | Read recent observations for a known device or agent. | Design the partition and ordering around the query. A different query can require another table. |
| Relational databases. [SQLite](https://www.sqlite.org/whentouse.html) · [PostgreSQL](https://www.postgresql.org/docs/current/tutorial-transactions.html) | Join rows by keys, enforce constraints, and commit related changes in one transaction. | Claim a task conditionally, then save its result and completion state together. SQLite suits a local process. PostgreSQL suits a shared service. | Correct task ownership still needs a conditional update or a lock. A transaction alone does not define who wins a claim. [Row locks](https://www.postgresql.org/docs/current/explicit-locking.html) |
| Document databases. [MongoDB](https://www.mongodb.com/docs/manual/data-modeling/) | Store nested objects and arrays. Query and update fields inside each document. | Keep tool outputs whose structure varies by tool, but whose fields the agent must query. | Decide which fields belong in one document and which records need references. |
| Property graphs. [Neo4j and Cypher](https://neo4j.com/docs/cypher-manual/current/queries/concepts/) | Give nodes and directed relationships identities and properties. Match paths with named relationship types. | Trace a requirement through a decision to the tests that verify it. | Results cover the recorded edges within the query scope. A missing edge leaves a gap in the evidence. |
| RDF graphs and triple stores. [W3C RDF](https://www.w3.org/TR/rdf11-concepts/) · [SPARQL](https://www.w3.org/TR/sparql11-query/) · [Apache Jena Fuseki](https://jena.apache.org/documentation/fuseki2/) | Represent statements as subject, predicate, and object. Join graph patterns across statements using shared identifiers. | Integrate catalogs from different organizations that publish compatible vocabularies. | The harness needs mappings when sources use different identifiers for the same entity. Inference also needs an applicable entailment regime or reasoner. [Jena inference](https://jena.apache.org/documentation/inference/) |
| Event stores. [KurrentDB](https://docs.kurrent.io/clients/node/v1.1/appending-events) · [Event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) | Append an event to a stream. Reconstruct state by applying events in stream order. | Explain how a run reached a state, including retries and corrections. | Current-state views can lag. Replaying a recorded tool result and executing the external tool again have different effects. |

The same JSON record can live in a file, a Redis value, or a MongoDB document. The operations distinguish them. Read the file by path, expire the Redis value by key, or query an indexed field in MongoDB. [Redis keys](https://redis.io/docs/latest/develop/using-commands/keyspace/) · [MongoDB data modeling](https://www.mongodb.com/docs/manual/data-modeling/)

A hosted wiki gives the harness another source interface. Confluence exposes pages and versions. Notion exposes blocks with IDs and child blocks. When people maintain the wiki, a harness can cite the original page or block and apply the reader's access rights when retrieving a copy. [Confluence pages](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-page/) · [Notion blocks](https://developers.notion.com/reference/retrieve-a-block) · [Document access in search](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)

## 2. Indexes and engines that answer questions

Choose the query method by the evidence the answer requires. A single source collection can support several methods.

| Query family | Mechanism and example | What the harness gets |
| --- | --- | --- |
| Exact filters and joins | Match a known ID or apply predicates to structured fields. Join records on declared keys. [PostgreSQL keys and constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) | The set of records that meets the stated conditions. Use this for “Which tasks in this run still need review?” |
| Lexical search | An inverted index maps terms to documents. BM25 ranks term matches. Examples include [SQLite FTS5](https://www.sqlite.org/fts5.html) and [OpenSearch](https://docs.opensearch.org/latest/search-plugins/keyword-search/). | Passages containing a distinctive term or phrase. Tokenization matters for error codes and symbols. |
| Vector similarity | An embedding model maps passages and queries into a shared space. The index returns nearby vectors. [Qdrant](https://qdrant.tech/documentation/overview/) and [pgvector](https://github.com/pgvector/pgvector) support this pattern. | Candidates for “Have we seen a similar failure?” Approximate search can miss neighbors. A similarity score alone cannot verify a claim. |
| Hybrid retrieval | Run lexical and semantic searches, then combine their scores or ranks. [OpenSearch hybrid search](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/) | One candidate list for a query that mixes an exact identifier with a description. Evaluate the combined ranking on both kinds of query. |
| Graph traversal | Start from an entity and follow stored relations. Basic Memory uses recursive SQL to follow incoming and outgoing links. [Basic Memory graph context](06-indexing-search-and-context.md#what-graph-context-actually-does) | Related notes and the links that connect them. Depth, time, and result limits determine which evidence a context request can return. |
| Symbol and reference indexes | A language indexer records occurrences of symbols and links references to definitions. [SCIP](https://github.com/scip-code/scip) | Source locations for “Where is this function defined or referenced?” Coverage depends on the indexed language, build, and revision. |
| Rule evaluation and inference | Evaluate explicit rules against input facts. Rego evaluates policies over structured data. Jena can derive RDF statements under selected rules. [Open Policy Agent](https://www.openpolicyagent.org/docs/policy-language) · [Jena](https://jena.apache.org/documentation/inference/) | A policy decision or a derived statement. Its authority depends on the rule version, input facts, and their completeness. |
| Hierarchical and graph-based retrieval | Build summaries at several levels. RAPTOR recursively groups and summarizes text. GraphRAG can summarize communities of extracted entities. [RAPTOR paper](https://arxiv.org/abs/2401.18059) · [GraphRAG indexing](https://microsoft.github.io/graphrag/index/overview/) | Broad themes across many documents. Generated summaries and extracted links need a path back to the source for specific claims. |
| Federated queries | A query engine reads several systems through connectors. Trino exposes catalogs that a SQL query can join. [Trino concepts](https://trino.io/docs/current/overview/concepts.html) | A result assembled from existing stores. Its freshness and access rules depend on the sources and connector configuration. |

Input format is another independent choice. A PDF, screenshot, or recording can remain in object storage. The searchable representation might be extracted text, a transcript, or an image embedding. To cite a match, retain the original object and its page, region, or time offset. [S3 objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) · [Qdrant multimodal search](https://qdrant.tech/documentation/tutorials-basics/multimodal-search/)

## 3. Analytical and historical workloads

These options specialize in different questions about many records or about time. They can share a relational interface.

| Question | Technical distinction | Example |
| --- | --- | --- |
| Which workflow has the highest retry rate? | A columnar analytical engine scans selected columns and aggregates many rows. This suits run comparisons and evaluation data. | [DuckDB](https://duckdb.org/why_duckdb) |
| When did model latency increase? | A time-series database partitions measurements by time. The harness can restrict its query to a time range and aggregate by interval. | [Timescale hypertables](https://www.tigerdata.com/docs/learn/hypertables/understand-hypertables) |
| Which policy applied on Monday, according to what we knew on Friday? | A bitemporal model records both the period when a fact applies and the period when the database knew it. A later correction can change one timeline without erasing the earlier view. | [XTDB time model](https://docs.xtdb.com/about/time-in-xtdb.html) |

An event stream can reconstruct the events the harness recorded. Answering when a policy applied also requires its effective date. Recording run timestamps alone cannot answer both questions. [Event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) · [XTDB time model](https://docs.xtdb.com/about/time-in-xtdb.html)

## 4. Systems that assemble agent memory

These systems decide what to capture, when to update it, or how to put it back into the model's context. The [agent memory and retrieval survey](27-agent-memory-and-retrieval-systems.md) compares their write and read behavior, correction policies, and workload tests.

| System or pattern | What the harness gives it | What the harness gets back |
| --- | --- | --- |
| [Basic Memory](03-data-model-and-note-format.md) | Editable Markdown, categorized observations, and explicit relations. | Notes, ranked search results, and a bounded graph neighborhood. File, relation, and search updates can become visible at different times. [Index consistency and traversal](06-indexing-search-and-context.md) |
| [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) | Workflow state at execution steps, identified by thread. Cross-thread records can go into a separate store. | A checkpoint for resuming a particular run, or stored information available to later threads. |
| [Mem0](https://docs.mem0.ai/core-concepts/how-it-works) | Conversation turns and an identity that scopes memory. | Extracted memories that the application can retrieve for later conversations. Test what happens when a preference changes. |
| [Graphiti](https://github.com/getzep/graphiti) | Episodes from messages or other sources. | A temporal graph of entities and facts linked to their source episodes. Useful when a relationship changes and its history matters. |
| [Microsoft GraphRAG](https://microsoft.github.io/graphrag/query/global_search/) | A document corpus that the indexing pipeline processes into entities, relationships, and community reports. | A cross-document synthesis for questions such as “Which themes recur across the incident reports?” |
| [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html) | Connected sources and an ingestion or synchronization process. | Retrieved passages, or a generated answer with citations. Check freshness after source changes. [Source synchronization](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html) |

Terms such as *episodic*, *semantic*, and *procedural* describe what an agent remembers. An episode records an experience, semantic memory retains facts, and procedural memory retains instructions. Any of these can use files, tables, or graphs. For example, a harness can keep a procedure in Markdown and use vector search to find it. [Agent memory concepts](https://docs.langchain.com/oss/python/concepts/memory)

## 5. Choosing a design for a harness

| Harness task | Smallest useful combination | Test that exposes a poor fit |
| --- | --- | --- |
| Resume local engineering work | Keep a Markdown checkpoint with a repository revision. Add a symbol index if the next step depends on code references. | Rename a function and rebuild the index. Can the harness open the definition at the requested revision? |
| Answer questions from a document collection | Keep original documents and passage locations. Start with keyword search. Add vectors if paraphrased queries miss relevant passages. | Try an exact error code and a paraphrase. Does each answer cite the correct passage and revision? |
| Coordinate several agents | Keep task ownership and results in a transactional store. Use notes for rationale. Add an event stream if the order of changes matters. | Let two workers claim one task, then interrupt the winner. Check ownership, recovery, and duplicate external effects separately. |
| Trace requirements to evidence | Store stable IDs and typed edges. Use SQL joins for fixed paths or a graph engine for variable-length paths. | Include a cycle and a missing target. Can the harness show the path it followed and identify the unresolved link? |
| Recall changing preferences or policies | Store facts with scope, source, and applicable dates. Keep the original episode if later review matters. | Correct a fact retroactively. Ask what applies today and what the agent could have known before the correction. |
| Compare runs or explain trends | Record runs and measurements with common identifiers. Use an analytical engine for counts and rates. | Compare the reported rate with a direct count over a fixed population that includes retries and failed runs. |

For a retrieval evaluation, keep a small set of questions with known source passages. Measure how often a correct passage appears in the first few results. Then check whether the answer actually cites that passage. Record time to reflect an edit or deletion, response latency, and cost per correct answer. For shared collections, repeat the query with two users who have different access rights. [Document-level access control](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)

For an existing Basic Memory harness, the first design question is which operation is missing. Add transactional coordination for task claims, a graph query engine for exhaustive path queries over a defined snapshot, or an analytical engine for run statistics. The existing [search and graph context chapter](06-indexing-search-and-context.md) describes the boundary for each retrieval decision.

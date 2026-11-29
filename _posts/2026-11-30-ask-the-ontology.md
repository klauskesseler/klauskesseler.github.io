---
layout: post
title: "Ask the ontology, not the model"
date: 2026-11-30 00:00:00 +0100
image: /images/ask-the-ontology-comic.jpg
excerpt: "Most teams connect an LLM to their documents and hope the right chunks come back. An ontology compiled into a graph gives every role, and any model, answers that are deterministic, cheap and checkable."
---

![Comic: asked which customers "have" invoice export, a robot answers twelve, then three. The ontology card says seven paid for it, five are live and two use it without paying.](/images/ask-the-ontology-comic.jpg)

Most teams connect an LLM to their documents and hope the right chunks come back. More advanced teams build and deploy several RAG servers to keep the context window small and search fast. Either way, ask "which customers paid for use case X, and which test proves it works on their tenant?" and the answer depends on which paragraphs a similarity search happened to pick. Rephrase the question and you can get a different answer.

What else to do? Don't ask the model what's true. Ask the ontology. Let the model do what it is good at: understand the question and explain the answer. Let something you built, and can check, decide what is true: an ontology, compiled into a graph.

The example below is an invented SaaS vendor. The method comes from building one, and it fits any domain with structure: a hospital, a law firm, a factory.

![Diagram: what a SaaS team knows becomes an ontology; its systems are compiled against it into a graph db; the graph is queried without an LLM, and every role reaches it through a read-only MCP server and any model.](/images/ontology-graph.svg)

## A data model stores facts. An ontology stores what they mean.

A well-designed ontology represents your team's knowledge, from every role: what sales commits to, what architects decide, what R&D builds into the product, what engineering configures for each customer, what QA proves and what ops has to keep running.

A data model says there is an orders table with a `use_case_code` column. An ontology says what a use case is, what it means for a customer to have paid for one, and what has to be true before you can call it delivered. Tom Gruber's classic definition calls an ontology "an explicit specification of a conceptualization". In plain terms: the way your team thinks about its work, written down precisely enough that a machine can check it.

For the SaaS example, the ontology holds statements like these:

- **What each thing is, and at what grain.** A use case is one thing the product does for a customer end to end, such as exporting invoices to the customer's ERP. Each way it can run, say nightly batch or real time, is a variant of it.
- **What each link means, and how many there can be.** A customer pays for use cases and chooses variants. Each order line points to exactly one use case in the catalogue; if its code doesn't match exactly one, the link is left out and the raw code is kept.
- **Identity.** The same tenant ID in staging and in production is two different tenants.
- **Derived meaning.** A use case a customer paid for counts as delivered only when every variant they bought has a test with a passing run on their production tenant.
- **Where facts must not go.** Prices and terms stay on the order. What a use case does stays in the catalogue and isn't copied onto the customer.
- **One name per concept.** Sales says solution, support says feature, R&D says capability. The ontology picks one name, use case, and records the others as aliases, so every role's question lands on the same node.
- **Provenance.** Every fact keeps the source it came from.

Written down, one entry looks like this:

```text
UseCase
  grain    one thing the product does for a customer, end to end,
           e.g. "export invoices to the customer's ERP"
  id       uc:<use-case-key>
  links    Customer -PAID_FOR-> UseCase     zero or more; carries the
                                            variants bought and the start date
           UseCase -HAS_VARIANT-> Variant   one or more
           Test -PROVES-> Variant           zero or more
  rules    delivered = every variant paid for has a passing test run
           on the customer's production tenant
           prices and terms stay on the order, not on the use case
           order line with no unique use case: keep it, add no link, report it
  source   catalogue and order exports, file name kept on every node
```

This is where the knowledge transfer happens. Rules that used to live in a senior engineer's head ("you can't switch on X without Y", "this is the test that proves that variant", "the default changed after that incident") become classes, links and rules. The build then fills them with facts from your systems. And the model reads the ontology before it asks anything, so it knows what exists and what each link means.

It also prevents a mistake I made myself: the settings bag. What a customer paid for ends up as key-value pairs in a tenant-wide settings blob, like `invoice_export=true`. Which variant did they buy? Since when? Nobody can query that, and the use-case details copied into the blob drift away from the catalogue. Putting the purchase on the PAID_FOR link, at the right grain, fixes both.

## Built, not guessed

Nobody writes the graph by hand, and no model writes it either. A build pipeline reads your systems (orders, catalogue, test suites, configuration exports, run logs) read-only and in a fixed order, compiles them against the ontology, and runs checks before anything loads:

- structure and references: every link points at something that exists
- ID format, so the same thing gets the same ID every time
- no secrets and no personal data (audit fields such as "created by" are not loaded)
- a byte-for-byte comparison with the last approved build, so every change is visible

Same inputs, same graph. When a reference can't be matched, the build keeps the raw value, adds no link and reports a warning. When two sources disagree, for example the catalogue lists a test that the test suite doesn't contain, the build reports drift instead of picking a winner.

That gives you deterministic facts and deterministic paths to them. Querying them is deterministic and cheap too: a query against the graph is a database lookup, with no LLM involved and no tokens spent, and the same question returns the same rows every time.

The model's sentences around those rows are still a model's sentences, so two habits close the gap. For questions that matter, give the model named, tested queries as tools ("delivery status of use case U for customer C") instead of letting it write queries freely; then its only job is to pick the query and explain the result. And return every row with its source, so the reader can check the answer instead of believing it.

## One graph, every role

The same graph answers questions that would normally need a report per team:

| Role | Question | Path through the graph |
|---|---|---|
| Sales | Which use cases are live and tested at two or more customers? | Use case → Variant → Test → passing Run in production → Tenant → Customer |
| Customer success | Which use cases do this customer's peers pay for that it doesn't? | Customer → Use case, compared with peers that paid for the same ones |
| Architect | Which customers depend on use case U, and which decisions shaped it? | Customer → Use case, and Use case → its sources |
| R&D | Which code modules sit under the most use cases, and so carry the most risk when they change? | Module ← Use case, counted |
| Engineering | Which settings does tenant T need for the use cases its customer paid for, and which of them have no API? | Tenant → Customer → Use case → Variant → Setting |
| QA | Which variants have no test? | Variant with no Test pointing at it |
| Support and ops | If we change setting S, which tenants and tests are affected? | Setting ← Variant ← Test, and Setting ← Variant ← Use case ← Customer → Tenant |
| Delivery lead | Which paid-for use cases have no passing run on the customer's tenant yet? | Customer → Use case → Variant → Test → Run on that Tenant |

None of these needs a new report. They are the same graph read from different sides. Write each role's questions down as named queries, test them like code, and they become tools for people and agents alike.

On top, every role can use the graph for onboarding. A new QA engineer asks which tests prove a use case and why; a new support engineer asks what a tenant runs and which known issues apply. They get the answers a senior colleague would have given, with sources, without taking that colleague's afternoon.

## When the detail lives somewhere else

The graph doesn't copy everything. A ticket's discussion, a log stream, a long design document, the live health of a tenant: those stay in the system that owns them. The graph stores a typed reference instead (the ticket key, the log query, the document path, the dashboard for that tenant) and what it is for.

When a question needs the detail, the agent follows the reference through that system's own connector. Ask "why is the retry limit 5 on tenant T?" and the graph returns the setting, its value and the ticket behind the change. The agent then fetches the ticket text from the ticket system and says which part came from where.

The path is deterministic; the payload is fetched live and labelled as live. The graph stays small, nothing goes stale in two places, and the source system's own permissions still apply when the agent fetches.

## Any model can ask

None of the three layers is tied to a vendor:

- **The ontology** is plain text in git, reviewed like code, with a version number and a changelog.
- **The facts** sit in a graph db that the build recreates from your sources. Because it is rebuilt rather than hand-edited, you can rebuild it into a different store.
- **Access** goes through an MCP server with read-only tools: read the schema, run a named query, get a node, follow a reference. MCP is an open protocol. Since December 2025 it has sat with the Agentic AI Foundation under the Linux Foundation, co-founded by Anthropic, Block and OpenAI and supported by Google, Microsoft and AWS among others. Since September 2026 it also has an official Skills extension, so the same server can ship the how-to with the tools: a skill per role that says which named queries answer which questions.

Swap the model and nothing in the graph changes. In my [last post](/2026/open-weights-owned-speed/) I wrote that the model is the replaceable part. This is what makes it replaceable: the knowledge it needs doesn't live inside the model, or inside one vendor's vector store.

## The arithmetic

Two jobs show the difference best: setting up and certifying a new tenant, and handing it over to operations. Rounded, for a mid-size tenant:

| Job | Manual | Supervised, with the ontology | Where the time goes |
|---|---|---|---|
| New tenant: deployment and certification | about 3 weeks | about 1 week | Scope, settings, test selection and the evidence report become queries that a person reviews. The test runs themselves take as long as they take. |
| Handover to ops | about 2 weeks, counting the follow-up questions | about 2 days | The tenant's slice of the graph is the handover. Ops asks the graph first, and the delivery team only for what isn't there. |

Review never reaches zero: "supervised" means a person approves scope, settings and the certificate. And the handover saving doesn't fade when the delivery team moves on, because the answers stay in the graph.

## What it costs, and where it doesn't help

- **A tailored schema takes time.** The ontologies that worked well for me were tailored to the team's domain rather than taken from a generic model, and that is exactly why one takes a while to build. Getting the grain wrong is easy and undoing it is not; the settings-bag fix above was one of mine. The ontology and pipeline pay back across tenants, not on the first one.
- **It only knows what you load.** A wrong use case on an order is a wrong use case in the graph, though with a source that points at the culprit.
- **Free text still needs search.** The graph points at documents; it doesn't replace reading them.
- **Load selectively.** Capture what is repeatable or widely useful. Everything else stays in its source, referenced. Load everything and the graph becomes a graveyard.

## What I'd do

1. Pick one domain and write down the questions three roles ask most. Questions before schema.
2. Write the ontology as text: for every node its grain, ID, links with cardinality, and what must never be stored on it.
3. Build from read-only sources with checks before load. Fail the build on a broken reference; warn, don't guess, on an unmatched one.
4. Keep explanations in documents and payloads in their own systems. Store references.
5. Expose named, tested queries per role through a read-only MCP server. Let the model pick the tool and fill in the parameters.
6. Version the ontology, and date every document that describes it. A description that names the version it describes can be checked; one that doesn't can't.

Don't ask the model what's true. Ask the ontology, and let the model explain the answer. You can trust the result because you built what produces it, and every row tells you where it came from.

## Sources

- Tom R. Gruber, "A translation approach to portable ontology specifications", *Knowledge Acquisition* 5(2), 1993, pp. 199–220.
- Anthropic, [Donating the Model Context Protocol and establishing the Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation), December 2025.
- Model Context Protocol blog, [MCP joins the Agentic AI Foundation](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/), 9 December 2025.
- Model Context Protocol, [Skills extension](https://modelcontextprotocol.io/extensions/skills) (SEP-2640, final since September 2026).

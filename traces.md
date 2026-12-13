# Library Scout | LangSmith analysis
**Working draft** · Project `library-scout` · Baseline, 13 December 2026

The Colab validation retrieved all six run IDs. The dashboard aggregates multiple executions. Its $0.06 total and 78 Tavily searches cannot be attributed to any one review.

## A. Full review of langchain-ai/langgraph
**Test 1** · Public trace pending

The review called both DeepWiki and Tavily. It passed the checks for a first-line verdict, a sources section with links and a maximum of 200 words. The selected tools were DeepWiki’s `ask_wiki_question` and Tavily’s `tavily_search` and `tavily_extract`. The selection alone does not establish which Tavily operations ran.

**Pending trace evidence** — ordered calls, overlapping intervals, slowest individual operation and duration, root token count and cost.

## B. Follow-up about CrewAI
**Test 1B** · Public trace pending

The follow-up asked how “it” compares to CrewAI for a small development team. Tests 1 and 1B use `test-01-full-review`. The checkpoint test confirmed that the original user message naming langchain-ai/langgraph and the assistant’s completed answer remained in the history, with the previous message IDs preserved in order.

The assistant constructs its first request from a dated system message followed by the checkpointed history and the new question. The shared identifier can be checked in the metadata field `thread_id` on each root run. The first model call’s Inputs show which earlier tool calls and results reached the model. The exact message sequence still requires trace verification.

## C. Inaccessible repository
**Test 4** · Public trace pending

The request named `pita-labs-private-example/library-scout-missing-847291`. The final response reported that DeepWiki could not find the repository. It left open the possibility of a private or unindexed repository and withheld the adoption verdict. It did not infer a licence, release date or security status.

The final response does not establish whether the tool returned a normal message describing a missing repository or raised an exception. The tool output, span status and next model action must be checked directly. The single failure on the overall dashboard cannot be assigned to this test.

## D. Prompt improvement
**Proposed change awaiting trace inspection**

The baseline says “Avoid redundant calls.” Inspect search arguments for overlapping queries that repeat a fact already established by an official source. If confirmed, add this instruction and repeat the same case on a fresh thread.

> Before another search, identify the specific unresolved fact. Reuse evidence already present in this conversation. Search again only for a missing, stale or conflicting fact, and target the query to that gap. Preserve the required licence, release and advisory checks.

Record the observed calls and compare the revised run with the baseline before claiming an effect.

## Separate experiment | Context size
For `pallets/markupsafe`, both model calls used the same question and summary instruction. The DeepWiki evidence changed.

| Evidence | Input tokens | Total tokens |
|---|---:|---:|
| ask_wiki_question | 358 | 483 |
| read_wiki_contents | 107,955 | 108,113 |

The focused call used 107,630 fewer total tokens (99.55%) in this experiment. This supports keeping full-wiki retrieval outside the agent’s tool set. It does not measure a change to the agent prompt.

# Beyond RAG: A Human-Inspired Memory System for Local AI

While developing Angelica, a privately hosted local AI assistant, we encountered several problems with conventional AI memory retrieval.

Simply storing conversations and retrieving information based on semantic similarity was not sufficient. The AI sometimes recalled irrelevant information, repeated outdated facts, confused historical statements with current facts, and struggled to recognize corrections.

Our approach was inspired by how human memory functions. We recognized that forgetting something, suppressing something, and simply not thinking about something are fundamentally different processes.

### Our approach

We designed our memory architecture around several principles:

- **Active memory:** Current, relevant facts and recent conversations.
- **Dormant memory:** Older information retained for retrieval when relevant, without continually introducing it into conversations.
- **Suppressed memory:** Incorrect, disputed or outdated information excluded from ordinary factual recall.
- **Historical memory:** Preserved conversations and superseded facts that can be retrieved when discussing the past.
- **Forgetting:** Deliberate removal of information rather than merely reducing its retrieval priority.

We also introduced source verification, correction handling, conversation summaries, separate user and assistant identities, and a combination of semantic and keyword-based retrieval.

### Results

Our accepted memory implementation passed 396 of 408 regression tests, approximately 97.1%. This is a test-suite result, not a claim of universal memory accuracy.

The central lesson is that an effective AI memory system must do more than retrieve information that appears similar to a question. It must consider relevance, validity, attribution, chronology and whether that information should influence the current response.

We are continuing to develop Angelica as a modular, local-first AI assistant with persistent memory, independent reasoning and conversational intelligence.

We hope sharing these observations will help other developers building their own AI memory systems.

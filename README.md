## Development Background and Conceptual Breakthrough

Our original memory system achieved regression results above 90% using a smaller Qwen3.5 9B language model. However, transitioning to the larger Gemma 4 26B-A4B model running through PolyStrata exposed additional memory retrieval and interpretation weaknesses.

During development, we struggled to find a reliable balance between retaining information, retrieving relevant memories, and preventing outdated or incorrect information from influencing responses.

A significant conceptual breakthrough came from examining how humans manage memory. Rather than treating memories as simply remembered or forgotten, we proposed distinguishing active, dormant, suppressed, superseded, and deliberately forgotten information.

This changed our development approach. Instead of relying primarily on semantic similarity and retrieval thresholds, we began treating memory accessibility and factual validity as separate properties.

The resulting architecture incorporates these principles alongside source verification, contextual retrieval, correction handling, and historical preservation.

Our accepted implementation subsequently passed 396 of 408 regression tests (97.1%).

Although further testing is necessary to isolate the contribution of each individual mechanism, this conceptual change was an important turning point in the development of our memory system.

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

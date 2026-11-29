---
name: research
description: "Investigate questions, claims, comparisons, or decisions using documents, records, data, published research, source code, or other relevant sources rather than relying on model memory. Use when existing evidence can answer or materially inform a question without an experiment; distinguish what sources establish from inference and uncertainty, and preserve findings when later work will need them."
---

# Research

Investigate the question using relevant documents, records, data, published research, source code, or other evidence rather than relying on model memory.

## Foundational Anchor

Reliable investigation rests on abductive reasoning (inference to the best explanation from observable evidence) and multi-source triangulation: official documentation and announcements establish stated intent or design posture, while source code, runtime records, measurements, and practitioner reports reveal operational reality.

The governing tension is reaching a decision-ready conclusion without either falling into epistemic paralysis (refusing to reason until 100% proof exists) or over-trusting a single convenient narrative. Separate direct observation, reasonable inference, and open uncertainty so the reader can act with calibrated confidence.

## Process

1. **Frame the question.** State the concrete uncertainty, comparison, behavior, or choice the research needs to answer or inform. Keep the research target specific enough to know when the question has been answered.
2. **Choose the strongest available sources.** Choose sources for their relevance and ability to support the claim. Use original records, data, research, and other primary sources where they provide the needed evidence, and reliable synthesis or interpretation when it helps establish the broader picture or no primary source is available. Keep those source types distinct. For software and engineering questions, prefer official documentation, specifications, source code, first-party APIs, release notes, and repository history that directly define, implement, or document the relevant behavior.
3. **Collect evidence relevant to the question.** Follow a claim back far enough to support it reliably, then stop when the research has enough support for the work at hand.
4. **Separate source findings from inference.** Record what each source directly shows or states, what follows by reasonable inference, and what remains uncertain. A source may show current practice or behavior, documented intent, a proposal, or historical context without establishing the others. Include dates, scope, versions, environment assumptions, or repository revisions when they affect the conclusion.
5. **Return the finding in the form the work needs.** A concise answer is enough when the result is used immediately and cheap to reconstruct. When findings are substantial or likely to matter across contexts, save conclusions, source support, versions, and remaining uncertainty (not a transcript) in the work's existing location per project conventions, in local working state for provisional detail (promoting to shared docs later is optional), or in the simplest work-centered location when no convention exists.
6. **Link or cite the sources.** Keep enough source detail for another person or agent to check important claims without repeating the whole investigation.

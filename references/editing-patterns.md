# Editing patterns

Use these patterns to diagnose problems in context. A single phrase, punctuation mark, or formatting choice can occur in anyone's writing. [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

| Pattern | Useful edit |
| --- | --- |
| Claims that something is significant, groundbreaking, or part of a broader trend | Keep the concrete change or outcome that the draft supports. Remove claims of importance that add no information. |
| Vague attribution such as “experts say” or “widely regarded” | Name the available source or speaker and retain any limits on the claim. Flag a source gap when it matters. |
| Promotional adjectives, stock introductions, or formulaic sections about future challenges | State the relevant facts. Keep discussion of a challenge if the passage identifies it and explains its effect. |
| Repeated three-part lists, predictable sentence openings, or strings of participial phrases | Group related ideas and use a direct verb. Vary sentence length where it helps the reader follow the point. |
| Repeated headings, excessive bolding, and a list where connected prose would be easier to follow | Match the document's existing style and keep formatting that helps the reader navigate. |
| Chatbot phrases, unfinished placeholders, and stray markup | Remove phrases such as “I hope this helps” when they fall outside the intended draft. Flag placeholders for missing information and repair markup where the intended format is clear. |
| Broken references, invented citations, and citations that support a different claim | Check the source if it is available, preserve recoverable reference details, and flag unresolved citations. A broken link by itself leaves the source unverified. |

## Examples

**An unsupported claim of importance**

> In a testament to its commitment to access, the library rolled out an innovative evening schedule. It now closes at 8 p.m. on Tuesdays and Thursdays.

> The library now stays open until 8 p.m. on Tuesdays and Thursdays.

**A claim with a limited scope**

> Experts say the pilot significantly reduced wait times. The internal report estimates an average reduction of 12 minutes at the two clinics in the pilot.

> The internal report estimates that wait times fell by an average of 12 minutes at the two pilot clinics.

## What detector scores can tell you

- Some detectors use word predictability, measured as perplexity. Others train classifiers on examples of AI-generated and human writing. Scores depend on the detector and the text it was trained or calibrated to assess. [Artificial intelligence content detection](https://en.wikipedia.org/wiki/Artificial_intelligence_content_detection)
- Watermarking changes how a generator selects tokens so a matching detector can look for a statistical pattern. The check applies when the generator used that watermark. [A Watermark for Large Language Models](https://arxiv.org/abs/2301.10226)
- Paraphrasing can reduce detection rates in tested settings. Detector scores can change after editing and give weak evidence of authorship by themselves. [Can AI-Generated Text be Reliably Detected?](https://arxiv.org/abs/2303.11156)
- Human writing can be flagged. One study found that several detectors disproportionately flagged essays by non-native English writers. For a disputed flag, notes, drafts, and version history can help a human reviewer trace how the text was written. [GPT detectors are biased against non-native English writers](https://doi.org/10.1016/j.patter.2023.100779)

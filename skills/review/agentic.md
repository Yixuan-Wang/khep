## Agentic Reviewers

If the user requests another agent to do the review, the following apply:

1. If you are the agent starting and addressing the review:
   - You SHOULD instruct the peer agent to "use the review skill".
   - You MUST NOT impose extra restrictions on the peer agent, unless the user or the rules explicitly request so.
   - You MUST provide the peer agent with the paths of both `<src>` and `<dst>`.
   - You SHOULD NOT launch `nvim`, the peer agent will edit `<dst>` directly.
   - You SHOULD wait for the peer agent's completion message. If no native agent messaging channel is available, watch `<dst>` until `<!-- done -->` is written at the end of the file.
   - When gathering the review, ignore any trailing `<!-- done -->` marker in the diff.

2. If you are the agent being requested to do the review:
   - You SHOULD edit `<dst>` directly, and you MUST NOT edit `<src>`.
   - You SHOULD use the components detailed in this skill to provide your review. Address each part of the document next to it.
   - When done, notify the initiating agent (or write a `<!-- done -->` comment at the end of `<dst>` if no messaging channel is available).

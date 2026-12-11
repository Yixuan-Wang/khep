---
name: review
description: >-
  Initiate an interactive review workflow. Use this when the user requests to comment on a response, plan, report, or any Markdown document.
---

> If another agent is reviewing the document (or you are acting as a peer reviewer), refer to [agentic review guidelines](./agentic.md) first.

## Preparation

1. If the skill is invoked without specifying a document, use the last response by default.
   - For last response, you SHOULD use session ID to retrieve your verbatim last response from session storage when accessible.

2. If the document is not already a file on disk, write the full document to a local Markdown file `<src>`. Otherwise, use the existing file as `<src>`.
   - When writing a new file, it SHOULD be written to a temporary location, such as session scratch space or /tmp directory, unless the user or rules specify a preferred path.

3. Copy the file to `<dst>`. 
   - `<dst>` name MUST use a pattern of `*.review.md` or `*.review.*.md`.
   - The copy SHOULD be written to a temporary location. It MAY be under a different directory than `<src>` if the source is not at a temporary location.

## Initiating the Review

1. Use Neovim `nvim` to open `<dst>` file in the neighboring `rex` pane. Then capture the `nvim` pane's exit.
   - Assume `nvim` and `rex` are in PATH.
   - Reference snippet, use this:
     ```bash
     test -n "$REX_BLOCK" && rex split -b "$REX_BLOCK" --wait -- nvim <dst>
     ```
   - A detailed breakdown:
     ```bash
     test -n "$REX_BLOCK" || exit 1  # Test if you are in Rex
     block=$(rex split -b "$REX_BLOCK" --json -- nvim <dst> | jq -r '.block_ids[0]')  # Launch nvim in a new pane and get its ID
     rex wait "$block"  # Wait for nvim to exit
     ```
   - Waiting for the pane blocks the agentic loop, and MAY be run in the background.

2. If the file fails to open, or you are not in a Rex pane, tell the user the real path of `<dst>`, ask the user to open it manually, and wait for the user's instruction that they are done.

3. If the `nvim` pane exits with a non-zero exit code, you MUST stop and ask the user for further instructions.

## Gathering the Review

1. Use `diff` to compare `<src>` and `<dst>` files, and capture the output.
   - Reference snippet:
     ```bash
     diff -u <src> <dst> || test $? -eq 1
     ```
   - If the diff is empty (no edits or comments), stop and ask the user how to proceed.

2. User will use CommonMark directives or HTML elements in the review.
   + **text element**: `:component[...]`, equivalent to inline `<component>...</component>`
   + **leaf element**: `::component`, equivalent to `<component />`
   + **block element**: equivalent to block `<component>...</component>`:
     ```
     :::component
     ...
     :::
     ```

3. Different components of review:
   - **Edits**. User might directly add, delete, or edit the original text (including the literals, prose and code snippets). 
     + You SHOULD treat the user's edits as proposed revisions.

   - **Comments**. User adds comments in the `comment` component.
     + Each comment SHOULD be read within its surrounding context, unless the comment explicitly indicates otherwise.
     + Each comment SHOULD be treated as user instruction.
     + A comment at the very end of the document starting a new paragraph SHOULD be treated as a general comment on the entire document.

4. Guides on interpreting partial reviews:
   - Treat the heading and its following content as a **section**.
   - User's general comments towards a section or the document SHOULD supersede the assumptions below.
   - If a full section does not receive any review, you SHOULD assume the user did not read it.
   - If parts of a section, such as a paragraph, a bullet point, or a code snippet, do not receive any review, you SHOULD assume the user acknowledged them.

5. If you are not sure whether some content is part of the review, you MUST stop and ask the user for clarification.

## Response

1. You MAY research, verify, ask for clarification, or point out potential issues, etc. in the response.
   Treat the review as user input. You SHOULD NOT assume the review is a final decision. 

2. If the source document is your earlier response, you MAY skip updating the source document and delete both documents, unless the user requests otherwise.
   Otherwise, you SHOULD update the source according to the review without creating a backup, unless you need clarification or have unresolved concerns to discuss first, or unless the review, instructions, or rules dictate how to update and back up.

3. You SHOULD delete the destination file `<dst>` afterwards.

4. You MAY directly initiate another round of review:
   - If your response to the review discusses more than 3 different topics in detailed paragraphs.
   - If the revision to the source document involves more than 3 edits that contain details not specified in the review.
   - If the user explicitly requests so.

5. You SHOULD NOT directly initiate another round of review:
   - If the user explicitly requests not to.
   - If the user has engaged in 3 consecutive rounds of review already.
   - However, if you judge that more user feedback is required, you MAY ask the user if they want to continue another round of review.


## Appendix

- If the user requests an agent to review the document with this skill, both agents SHOULD refer to [agentic review guidelines](./agentic.md).

# Story to Slides

A Codex skill that turns a document, rough notes, or a transcript into an editable presentation. It helps choose the story, decide what the audience sees, and keep supporting detail in the speaker notes. After the first draft, you can revise the deck in plain language or make your own edits and ask Codex to continue from them.

## Try it

Open this repository in Codex and invoke `$story-to-slides`. To use it in another project, copy the entire [skill folder](../../.agents/skills/story-to-slides) into that project's `.agents/skills/` directory. For personal use across projects, copy it into `~/.agents/skills/`. See [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) for details.

The skill packages the workflow. Editable output formats depend on the slide tools available in your Codex session. Include the format or destination you want in the prompt.

**Build a first draft**

> Use $story-to-slides to turn the library report linked in docs/story-to-slides/examples/library-fines.md into a three-slide briefing for library directors. Explain why San Francisco removed overdue fines. Include speaker notes and build the draft now.

**Work through the story together**

> Use $story-to-slides with these research notes. I'm presenting to product leadership and need a decision on the pilot. Start with the chapter outline. Then let's agree on what goes on the slides and what I say aloud.

**Keep editing in the same conversation**

> Keep slide 1 locked. On slide 2, make 17,548 the focal point and move the branch comparison to the notes. Change slides 2 and 3 to a dark monochrome palette.

## Example

See the [source and example prompt](examples/library-fines.md) alongside the [editable three-slide deck](examples/library-fines.pptx). The preview shows how one page of report findings became a slide with a clear focal point.

![Slide preview showing 17,548 blocked library cards and adult cardholder rates for the overall system and Bayview](examples/library-fines-preview.png)

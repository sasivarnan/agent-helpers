---
name: product-demo-video
description: Create or revise a software product film, app walkthrough, launch demo, or submission video. Use when the user wants a narrated demo that introduces a product, shows real interactions, and proves an outcome.
---

# Product demo video

Show who the product serves, what it helps them do, and one outcome the viewer can verify. Make the next action easy to understand and try.

## Capture the brief

- Start a [video brief](references/video-brief.md) in the project workspace, or read the existing one when revising. Record the product and build, audience, intended outcome, section order, runtime, destination and access, visual and voice choices, caption format, and source location. Record explicit choices as approved, inferred defaults as working assumptions, and missing decisions as open.
- Mark each approved choice as scoped to this video or approved by the user for reuse across videos. Apply the latest explicit direction, then the project's approved brief, then any user-approved reusable preferences. Fill remaining details from the build, product materials, and reasonable production defaults. Ask only when a missing decision materially affects the outcome or authorization.
- Update the brief when the user changes direction. Carry other approvals into the next cut. Provide the brief's location with the finished video so the user can take it into a new thread. Use authorized storage for private references and review links.

## Verify and storyboard

- Run the intended build with fictional or approved data. Check claims against the product, source, tests, or fixtures. Rehearse the complete sequence and record the starting state, each action, its result, and why that result matters. Choose one scenario that proves the main product outcome.
- Follow the user's requested sequence. A useful default is **product introduction → capabilities → person and situation → walkthrough → optional tech stack → outro**. Start by naming the product, its audience, and the job it helps them do. A cold-open hook is a creative choice to make when it fits the brief.
- For data-driven products, explain what goes in and how it creates the result before the walkthrough asks the viewer to make sense of it. For example, distinguish supplied records, observed activity, and test evidence in a graph-based product. Introduce major sections through both the narration and prominent on-screen headings.
- Set up the person, their goal, and the decision in front of them. Give each action a visible response and show a changed input and new result when that proves the value. If a tech stack helps the audience or is requested, keep it concise and explain what each major component does. End with one next action.
- Use ImageGen when available to make a small reference board before the full edit. Cover the opening, a technical explanation, the densest proof shot, and the outro. Use the approved type hierarchy, palette, and spacing throughout. Carry forward approved art direction on revisions. Keep the screen focused on short labels and readable evidence; give the explanation to the voice-over.

## Capture the right product surface

| Product surface | What to capture |
| --- | --- |
| GUI | A continuous real take showing the relevant typing, pointer actions, and resulting state. Use a deterministic fixture or isolated profile when it helps reproduce the take. |
| CLI | The command, working context, relevant output, and exit status from the selected build. Prefer shipped commands for common operations. Label an edited or reconstructed terminal shot as recorded output and preserve the meaning of the evidence. |
| API | The actual request, response, and resulting state from a test account or fixture. Use safe sample data and keep credentials and private identifiers out of the capture. |

Use the [worked CLI example](references/cli-example.md) for a reference on recording evidence and timing a technical submission. Adapt it to the current product, including any real prerequisites viewers will need.

## Edit and preflight

- Write a plain-language voice-over. Preview a short passage using the actual names and technical terms, then check pronunciation, rhythm, and level before producing the full narration. Use a permitted voice. Align narration, cues, and captions on the same timeline.
- Use simple cuts and give a result time to register. Place highlights close to the control or evidence they explain. Use motion to follow a relationship, reveal a result, or show a state change. Adjust timing to the proof. A measured technical cut can start with roughly 0.3–0.5 seconds between related narration beats and 0.7–1.1 seconds at major chapter changes.
- Preview the opening, the hardest evidence shot, and the smallest connector or label at the intended delivery size before the full render. Check a small-player preview too. Use rounded vector strokes for connectors, align straight edges to the pixel grid, and render graphics at higher resolution before scaling down when edges need smoothing. Keep badges, callouts, and captions clear of essential content.
- Reuse the repository's renderer when available. Retake changed interactions or commands against the updated build, then verify the surrounding narration and timestamps. For a destination that supports selectable captions, a separate timed track plus an SRT is a useful default. Follow the brief for visibility and format.

## Verify and deliver

- Inspect the encoded video from the intended audience's starting knowledge. Check that the opening explains the product, the first action makes sense, the outcome matches the recorded evidence, and the outro gives a usable next step. Use a fresh viewer when available.
- Check readability at the expected viewing sizes. Inspect the encoded proof and moving connectors for text overlap, clipping, jagged edges, or shimmer. Verify streams, audio, caption timing and default visibility, and the encoded duration against the delivery limit. Use ffprobe and a full FFmpeg decode when available.
- Keep the reproducible edit source and instructions in the authorized location. Honor the requested repository or branch arrangement. Store raw footage, generated assets, and the rendered video outside Git by default. Record the build, capture commands, inputs, and rendering tools needed to reproduce the cut.
- Deliver through the authorized destination and verify the intended access. A public submission link should work signed out. Keep private review copies restricted. Give the user the video, caption file if applicable, useful chapter timestamps, and the locations of the brief and editable source.

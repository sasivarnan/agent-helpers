---
name: product-demo-video
description: Create or revise a narrated software product film, GUI walkthrough, CLI demo, API demo, launch video, or submission video that shows a verified product outcome.
---

# Product demo video

Build the film around one decision the viewer can make better after watching. A first cut is the first video shared with the user. Rehearsal and preview renders belong before it.

## Lock the brief

Start or update the [video brief](references/video-brief.md). Record the audience, outcome, required order, runtime, build, delivery access, and choices that change the edit. Apply the latest explicit direction first, then the project's approved choices, then user-approved reusable preferences. Mark inferred choices as assumptions. Preserve other approvals when one choice changes. Ask when a missing decision changes the evidence, deliverable, or authorized access.

## Let the evidence set the story

- Rehearse the current build with fictional or approved data. For each claim you plan to narrate, record the starting state, actual action, observed result, and what the result supports. Use the smallest controlled change that can prove the outcome. If the result is ambiguous or unavailable, narrow the claim or pick a scenario with clearer evidence.
- Follow the requested order. A useful default is **product → capabilities → situation → walkthrough → optional technical explanation → next action**. Name the product, audience, and job in the opening. Explain inputs or internals before the viewer needs them. In the walkthrough, establish who is acting and what they need to decide before showing the action.
- Keep the outcome, evidence, and next action when cutting for time. Trim feature lists, repeated setup, and implementation details first. Put the reason in the voice-over and the evidence on screen. Use a visible cue to connect each narrated result to the moment it appears.

| Surface | Capture |
| --- | --- |
| GUI | Record the real action and resulting state together. Keep the result and relevant controls readable in the crop. |
| CLI | Run a supported product command. Save its working context, output, and exit status. Keep enough surrounding output to interpret an excerpt. Label a reconstructed terminal as recorded output. |
| API | Capture the actual request, response, and resulting state where needed. Show status codes with the fields that prove the claim. Use safe test data and omit credentials or private identifiers. |

See the [self-contained fictional example](references/cli-example.md) for how to turn a capture into a shot.

## Resolve the hardest shot early

- Use an approved visual reference or make a small concept board before the full edit. Use ImageGen when available and useful. Include the densest evidence shot so the layout is tested against real content.
- Preview a short narrated excerpt with the actual names and technical terms. Check the opening and the hardest proof shot at the smallest intended viewing size. If the proof is hard to read, crop the source, shorten the label, or hold the result longer. If connectors shimmer, simplify or thicken the vector strokes, align straight edges to pixels, and render above delivery resolution before downsampling.
- Keep related actions moving; give major chapter changes and important results time to register. Put narration, visual cues, and captions on the same timeline. Use the approved caption format; a selectable track and SRT work well when the destination supports both.

## Verify the encoded cut

- Check that a fresh viewer can identify the product, why the person acted, what proves the outcome, and what to do next. Compare the decisive shot to the capture. Try the closing action using the stated command, link, or sample and include any prerequisite the viewer needs. Check the encoded duration, audio, caption timing and visibility, and readability of moving edges. Play a proof shot with captions enabled at the smallest viewing size. If captions cover the result, reserve space in the layout and recheck the export. Use ffprobe and an FFmpeg decode when available.
- Deliver through the authorized destination and verify access there. Check a public submission signed out; keep private review copies restricted. Record the build, inputs, capture commands, and tools with the editable source in the requested location. Keep raw footage and generated media outside Git by default.
- Return the video, captions, useful timestamps, and brief and source locations. Identify any playback, access, or viewer checks that could not be completed.

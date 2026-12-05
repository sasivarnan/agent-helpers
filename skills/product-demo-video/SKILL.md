---
name: product-demo-video
description: Create or revise a narrated software product film, GUI walkthrough, CLI demo, API demo, launch video, or submission video that shows a verified product outcome.
---

# Product demo video

Build the film around one decision the viewer can make better after watching. A first cut is the first video shared with the user. Rehearsal and preview renders belong before it.

## Lock the brief

Start or update the [video brief](references/video-brief.md). Record the audience, outcome, project build, runtime, target time for the first proof, and choices that change the edit. Apply the latest explicit direction first, then the project's approved choices, then user-approved reusable preferences. Mark inferred choices as assumptions. Preserve other approvals when one choice changes. Ask when a missing decision changes the evidence, deliverable, or authorized access.

Record the destination, intended viewers, and access level for the file handoff or hosted version. Record authorization for a specific publication or hosted replacement separately, along with the version it covers.

## Let the evidence set the story

- Open by showing and naming the product, who it is for, and what kind of tool it is. Then state the problem or decision it helps with. Check both the opening visuals and narration. Follow a different opening order when the user requests one.
- Rehearse the current build with fictional or approved data. For each claim, record the starting state, actual action, observed result, and what the result supports. Use the smallest controlled change that can prove the outcome. If the result is ambiguous or unavailable, narrow the claim or pick a scenario with clearer evidence.
- Explain inputs or internals before the viewer needs them. Establish who is acting and what they need to decide before the decisive action. For a two-minute submission, aim to show the first meaningful result within the first 30–40% of the cut. Adjust the target when the viewer needs more context to understand the result.
- Keep the outcome, evidence, and next action when cutting for time. Trim feature lists, repeated setup, and implementation details first. Put the reason in the voice-over and the evidence on screen. Time the narration against the recorded action and wait for the claimed state to appear before identifying it as the result.

| Surface | Capture |
| --- | --- |
| GUI | Record the decisive interaction and resulting state in a continuous take when practical. Keep the control and result readable in the crop. Disclose a cut, speed change, or seeded state when it affects how the viewer interprets the proof. |
| CLI | Run a supported product command. Save its working context, output, and exit status. Keep enough surrounding output to interpret an excerpt. Label a reconstructed terminal as recorded output. |
| API | Capture the actual request, response, and resulting state where needed. Show status codes with the fields that prove the claim. Use safe test data and omit credentials or private identifiers. |

See the [self-contained fictional example](references/cli-example.md) for how to turn a capture into a shot.

## Show what the technology does

When the audience or judging criteria evaluate a technology, name it at the point where it contributes to the result. Show one representative input or request, the operation that matters, and the returned result or change the viewer sees. If a stack slide helps explain the flow, show the handoffs and animate them in narration order when motion makes the direction clearer. Keep labels large enough to read at the delivery size.

## Preview the voice and the hardest shot

- Use an approved visual reference or make a small concept board before the full edit. Use ImageGen when available and useful. Include the densest evidence shot so the layout is tested against real content.
- Record the preferred narrator or voice model and the delivery for each key beat. Audition the actual opening, a line with real names or technical terms, and the reveal. Check pronunciation, emphasis, and pauses against the footage. Re-record or retime lines whose cues land on the wrong state.
- Check the opening and the hardest proof shot at the smallest intended viewing size. If the proof is hard to read, crop the source, shorten the label, or hold the result longer. If connectors shimmer, simplify or thicken the strokes, align straight edges to pixels, and render above delivery resolution before downsampling.
- Keep related actions moving and give important results time to register. Put narration, visual cues, and captions on the same timeline. Confirm the caption format and whether captions should be selectable, a separate file, or burned in. Test legibility with captions enabled.

## Verify the encoded cut

- Use a cold-viewer check. After one watch, see whether someone unfamiliar with the project can explain what the product is, what changed on screen, what the technology did when relevant, and how to try it. Ask an independent viewer when available. Otherwise review the cut using only the context it provides. Revise the first beat that fails.
- Compare the decisive shot to the capture. Keep the closing card visually consistent with the opening and give the viewer one exact action. Try the stated command, link, or sample from the required starting state and include any prerequisite the viewer needs.
- Check the encoded duration, audio, caption timing, small text, and moving edges at the smallest intended viewing size. Play the proof shot with captions enabled. If they cover evidence, reserve space in the layout and recheck the export. Use ffprobe and an FFmpeg decode when available.
- Deliver through the authorized destination and verify access there. Check a public submission as a signed-out viewer and keep private review copies restricted. Record the build, inputs, capture commands, and tools with the editable source in the requested location. Keep raw footage and generated media outside Git by default.
- Return the video, captions, useful timestamps, and brief and source locations. Identify any playback, access, or viewer checks that could not be completed.

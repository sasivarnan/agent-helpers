---
name: product-demo-video
description: Create or revise a software product film, live app walkthrough, launch demo, or hackathon submission video. Use when the user wants a polished, narrated demo that introduces the product, shows real interactions, and proves a product outcome.
---

# Product demo video

Make the viewer want to try the product. Before the walkthrough begins, they should know who it serves, what it helps them do, and why the person in the demo is about to take their first action.

## Verify the story in the app

- Start from the running build, the actual UI, and a verified sample workspace. Use repository source, tests, and fixtures to check technical claims. Record against the build the viewer will try when it is available.
- Identify the intended audience, viewing destination, runtime limit, and the strongest result they can verify. Choose one main scenario that demonstrates the product's value. Build each demo beat around a real action, its expected result, and why the result matters.
- Rehearse the complete path in an isolated profile using fictional or approved data. Check the starting state, the result of each click, and the final state. Use those observations to write the narration.

## Plan the film

1. **Introduce the product.** Name it, explain who it is for, and give the audience a reason to use it. Describe the broader workflow before narrowing to the scenario shown in the demo.
2. **Show a few features.** Use short, animated cards to establish the product's breadth. One concrete capability or benefit per card is enough.
3. **Set up the person and situation.** Establish the person's goal, the relevant people or organizations, what has already happened, and the decision they face. For an interview demo, introduce the candidate, companies, roles, and feedback before the first click.
4. **Walk through the app.** Show the action, the app response, and the result. For a graph-driven recommendation, open the live graph, follow the relationships that support it, and explain which part the graph computes and which part the application handles. Show a changed input and the resulting decision when the workflow supports it.
5. **Close with one next action.** Put a compact tech stack slide before the close when it helps the audience understand how the product works or the brief calls for it. Describe shipped capabilities in user terms, including any first-run requirement for offline use.

Use ImageGen, when available, to explore the look before editing. Create a concept board or stills with a clear type hierarchy, restrained motion, and the product's visual language. Keep the chosen direction consistent across title cards, graphics, and transitions. Make the application viewport large enough to read at the expected viewing size.

## Record and edit

- Capture a continuous take of the real app for the main walkthrough. Record real pointer movement, clicks, typing, scrolling, and app responses. Use deterministic fixtures and an automation script when they help reproduce the sequence. Keep the full action and its result visible through the edit.
- Place highlights near the relevant control and short overlays where they leave the result readable. Hold meaningful state changes long enough to see them. Use illustrated material for context or art direction and app footage for interactions.
- Write the voice-over in plain English and check the pronunciation of names and technical terms. Use a clear, permitted voice and level it consistently. Time the voice-over and captions to the visible action. Leave enough time for a first-time viewer to read any essential label.
- Reuse the repository's video workflow if it exists. Remotion fits timed title cards, annotations, and captions. FFmpeg and ffprobe fit encoding and media checks. For revisions, carry prior approvals forward and re-record the portions affected by changes to the app or storyline.

## Check and deliver

- Review the opening, the first interaction, the strongest result, and the closing in the exported video. A first-time viewer should be able to say what the product does, why the person acted, and what changed. Use a fresh viewer when available. Otherwise, review the cut from the audience's starting knowledge.
- Check that the video plays, the narration and captions match the footage, the app is readable, the featured results match the current build, and the **encoded** duration meets the destination's cap. Check the exported audio and video streams with ffprobe and decode them with FFmpeg when those tools are available.
- Keep the reproducible Remotion source or equivalent workflow in Git. Store raw footage, generated assets, and the rendered MP4 outside Git unless the user requests a different arrangement. Record the commands and inputs needed to reproduce the edit.
- Share the final video through the authorized destination. Verify playback with the intended access level. For example, test a link intended for public judges in a signed-out session. Give the user the video link, useful timestamps, and the location of the workflow source.

# Worked example for a CLI product film

Downstream Radar helps teams understand how HTTP API and Kafka event changes affect consumers. The main scenario follows an invoice field removal from a blocked check to a successful migration. This example shows how to put real terminal evidence on screen with a minimal visual treatment.

## Story and appearance

| Beat | What the viewer sees |
| --- | --- |
| Product introduction | Product name, audience, and the job of reviewing changes across services. |
| Inputs and capabilities | How contract specifications, optional traces, and consumer tests feed the graph. A few short labels cover mapping, review, and rollout. |
| Situation | Maya maintains Billing and wants to rename a field used by three consumers. She compares the current and proposed contract versions. |
| Walkthrough | The check blocks the trial. The built-in explanation connects Ledger’s failing test to the observed path. After the consumers are updated, the check passes and the migration can proceed. |
| Tech stack and close | A short explanation of the implementation, followed by the walkthrough command. |

The reference board used a light ivory and blue palette, a clear type hierarchy, and one evidence panel. The voice-over explained the results while the screen showed short labels and relevant output. Smooth vector connectors and small highlights made the dependency path readable. The cut held the evidence long enough to read it and left a short pause at major chapter changes. These choices belong to the example brief. Apply any of them to a different product when they fit that brief.

## Evidence to record

Run the [current walkthrough](https://github.com/sasivarnan/downstream-radar/blob/main/demo/README.md#track-a-field-migration) against the build selected for the film. Record the inputs, commands, output, and expected exit status for the blocked and passing comparisons.

For the proof shot, the shipped `explain` command reads consumer findings, observed paths, and test results from a saved comparison. From the walkthrough output directory:

```sh
downstream-radar explain history.rl --report trial.json
```

Use the build's supported filters to focus on Ledger and the removed field when available. The proof is the actual Checkout → Billing → Ledger path and the recorded test result, which passed on the baseline and failed on the proposal. An edited terminal can show the relevant excerpt under a **Recorded CLI output** label. Keep the surrounding context in the capture so the result can be checked.

## Rendering and delivery

The example drew the connectors as vector paths with rounded ends, rasterized the graphics at 3840 × 2160, and downsampled to a 1920 × 1080 delivery file. Check encoded frames at normal and small viewing sizes. Use whichever renderer supports this check in the current project.

Verify the failed and passing states, chapter timing, final command, encoded duration, and caption track. A selectable English track and separate SRT fit the private review copy in this example. Take the destination and access level from the active brief.

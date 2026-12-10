# lohitha0607/rlm-evals

Four tasks (plus one variant) where a command prints a **huge output** (around 40,000 lines) and the agent has to find one answer in it. The answer sits in a different place in each task:

| Task | Where the answer is | What the agent writes to `/app/answer.txt` |
|---|---|---|
| `rlm-first-error` | near the **start** (line ~120) | the first error code in a build output |
| `rlm-failing-test` | in the **middle** (line ~20,500) | the one failing test id |
| `rlm-final-deploy` | at the **end** | the deployment that is live at the end |
| `rlm-count-500s` | **scattered** | how many HTTP 500s happened between 14:00 and 14:59 |
| `rlm-first-error-visible` | line **5** (the misleading error is 5 lines from the end), inside a short head + tail preview | the first error code; a variant of `rlm-first-error` |

The data is generated when the Docker image is built, so the answer is never in the task files. Each task was checked with Harbor's oracle (score 1) and no-op agent (score 0).

They come from **rlm-evals**, a study of how agents should handle huge tool outputs: keep only the tail, keep the head and the tail, or keep the output in a variable and explore it with code (RLM-style). Across 120 trials, all three answered correctly, but the tail-only and head+tail modes used about 20× more input tokens than RLM-style handling.

Code and results: https://github.com/Lohitha0607/rlm-evals

```
harbor run -d lohitha0607/rlm-evals -a <agent> -m <model>
```

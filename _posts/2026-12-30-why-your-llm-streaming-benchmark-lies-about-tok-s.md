---
layout: post
title: "Why your LLM streaming benchmark lies about tok/s"
date: 2026-12-30
categories: [ai, benchmarking]
tags: [llm, observability, groq, streaming]
---

My first run of a 60-line benchmark script claimed `gpt-oss-20b` on Groq was streaming at
15,435 tokens per second. I knew immediately something was broken — that's not a real number
for a 20B model on any hardware I know of. The script was fine. My timer wasn't measuring
what I thought it was measuring.

## The setup

The benchmark was simple: open a streaming chat completion, start a timer, and divide the
token count by the elapsed time once the stream finished. Five prompts, from a one-word
"tiny" reply up to a multi-part "xl" prompt asking for a short syllabus. Run it against a
few OpenAI-compatible endpoints — Groq, Gemini, OpenRouter — and compare.

```python
t0 = time.perf_counter()
for event in stream:
    if event.choices and event.choices[0].delta.content:
        now = time.perf_counter() - t0
        # ...
```

That `delta.content` check is where the bug lived. I was timing from the request start to
the first chunk that had visible `content` — and that felt like timing to first token. It
isn't, for a reasoning model.

## Where the 15,435 came from

`gpt-oss-20b` on Groq emits hidden "thinking" tokens before any visible answer text. My
original code didn't start the clock until it saw `delta.content`, but Groq's
`usage.completion_tokens` counts every token the model generated, thinking included. For the
"tiny" prompt — "Reply with one word: hello." — the model generated 67 tokens of hidden
reasoning before answering, and two of those thinking tokens landed four milliseconds apart
in my measurement window. 67 tokens divided by a tiny decode window, most of which was spent
thinking rather than answering, produced a tok/s figure with no connection to what a user
actually experiences.

The worse problem wasn't the obviously-broken 15,435. It was the rows that looked
believable: 1,230 to 3,916 tok/s on the medium, long and short prompts. Those numbers were
plausible enough that I'd have reported them without a second look — and they were still 1.3
to 4x too high, for the same reason, just with a less extreme ratio of thinking-to-decode
time.

<figure>
  <img src="/assets/images/groq-benchmark-before-after.png" alt="Before and after: the same five prompts, before tracking showed a fake 15,435 tok/s spike, after showed a consistent ~950 tok/s">
  <figcaption>Same provider, same prompts. Left: raw <code>delta.content</code> timing. Right: after splitting TTFT from TTFA and guarding tiny windows.</figcaption>
</figure>

## The fix: two timestamps, not one

The fix was to stop pretending there's one meaningful "time to first token" and track two:

- **TTFT** — time to the first token of any kind, thinking or visible answer.
- **TTFA** — time to the first *visible answer* token, the one a user's screen actually
  shows.

And to guard the throughput calculation itself, since a four-millisecond decode window
can turn a handful of tokens into a five-digit tok/s number through nothing but
rounding:

```python
decode_time = total - ttft
decode_tps = (
    max(tokens - 1, 0) / decode_time
    if (decode_time >= MIN_DECODE_SECS and tokens >= MIN_DECODE_TOKENS)
    else None
)
```

`MIN_DECODE_SECS = 0.05` and `MIN_DECODE_TOKENS = 10`. Below either threshold, the script
prints `N/A` instead of a number. A fast, short answer is not a throughput measurement; it's
noise, and reporting it as a rate just moves the lie from "what happened" to "how it's
labeled."

<figure>
  <img src="/assets/images/groq-terminal-before-after.png" alt="Terminal before/after: 15435.1 tok/s circled on the left, N/A and ~950-970 tok/s circled on the right">
  <figcaption>The same run, before and after. The fixed version flags the <code>tiny</code> prompt as <code>N/A</code> rather than reporting a number nobody should trust.</figcaption>
</figure>

## The real numbers

With TTFT/TTFA split and the guard in place, `gpt-oss-20b` on Groq settled into a
consistent ~950 tok/s decode rate across the medium, long, and xl prompts (913–970 tok/s),
with the `tiny` prompt correctly flagged `N/A`. The `long` prompt's TTFA was 1.996s against a
TTFT of 0.329s — the model spent 1.67 seconds "thinking" before it started visibly
answering, time that a naive timer would have folded into throughput and made look faster
than it was.

That gap between TTFT and TTFA is the actual story. It's not a benchmarking footnote; it's
the latency a user experiences before anything appears on their screen, and no amount of
decode-token-per-second ever recovers that.

## What I couldn't separate from outside

Running the same script against Gemini's OpenAI-compatible endpoint surfaced a different
problem. TTFT and TTFA were identical on every single prompt — 5.5 to 15.2 seconds, with one
run returning only two tokens after a nine-second wait. Either there's hidden reasoning that
never surfaces as a separate timing signal through this API shape, or there's free-tier
queueing delay before the request is even processed — and from outside the API, with only
the fields this client library exposes, I can't tell which. That's a real limit of black-box
benchmarking: you can measure what the endpoint gives you to measure, and no more.

## What I'd check next time, before trusting any tok/s number

- Does the provider's streaming response distinguish reasoning/thinking tokens from visible
  content at all? If it doesn't, your TTFT and TTFA will always collapse into the same
  number, and you've lost the signal before you started.
- What does the provider's `completion_tokens` actually count — visible tokens only, or
  everything the model generated? Groq counts everything; that's exactly what made the
  15,435 figure possible.
- Is the decode window long enough, and the token count high enough, that rounding error
  can't produce a number that looks precise but isn't? If not, print `N/A`. A missing number
  is more honest than a wrong one.

The whole fix was about sixty lines of Python and an hour of confusion. The number that
forced me to look twice wasn't a subtle 10% discrepancy — it was 15,435 tok/s, loud enough
that I couldn't talk myself into believing it. The quieter, more believable wrong numbers
were the ones that would have shipped if I hadn't gone looking for the one that was too
obviously broken to ignore.

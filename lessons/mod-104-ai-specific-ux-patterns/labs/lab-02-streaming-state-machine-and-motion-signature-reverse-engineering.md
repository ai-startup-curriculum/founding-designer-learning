# lab-02: Streaming State Machine and Motion-Signature Reverse-Engineering

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end).

## Objective

Reverse-engineer the **streaming state machine**, **skeleton / placeholder pattern**, **cancel semantics**, and **motion signature** of **four live AI products** against the six-state template from [chapter 04](../04-streaming-cancel-and-motion-signature.md). Produce a comparison matrix that doubles as a reference you re-open the next time a cofounder asks "should our 'thinking' animation be more like ChatGPT or more like Apple Intelligence?"

The muscle this lab exercises is *decoding* streaming UX from real products, not *designing* it. Exercise-04 of this module is the design exercise; the state-machine fluency this lab builds is upstream of it. If you walk exercise-04 without this fluency, your state-machine design will default to "roughly what ChatGPT does" without you noticing — because you will not yet have seen enough shapes to pick deliberately.

## Prerequisites

- Read [chapter 04 — Streaming, Cancel, and Motion Signature](../04-streaming-cancel-and-motion-signature.md) in full.
- Skim [NN/g — Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/) for the baseline three thresholds chapter 04 extends.
- Access to four live AI products with free-tier streaming (list in step 2). A desktop browser is sufficient; a screen-recording tool helps for the motion-signature capture.
- A plaintext editor. The deliverable is a single Markdown file plus optional screen-recordings.

## What you will produce

One file: `streaming-and-motion-signature-matrix.md`, roughly 2–3 pages, with:

- A six-state decoding grid for each of the four products.
- A motion-signature profile for each.
- A one-page "which product do I steal what from" synthesis.

Optional: four ~10-second screen-recordings of each product's *waiting → streaming* transition. Not required for the baseline deliverable but strongly recommended for the motion-signature profile.

---

## Steps

### Step 1 — Scaffold the matrix (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-104-labs/lab-02 && cd ~/mod-104-labs/lab-02
touch streaming-and-motion-signature-matrix.md
```

Paste in the scaffold:

```markdown
# Streaming-and-motion-signature matrix

Chapter reference: `04-streaming-cancel-and-motion-signature.md` (the six-state template + latency bands + motion signatures).
Secondary references: NN/g response-time limits; Apple HIG — Machine Intelligence / Motion.
Products audited: <P1>, <P2>, <P3>, <P4> (fill after step 2).

## Per-product state decoding

For each product, walk the six states — idle, waiting, streaming, done, cancelled, failed — and record what you observed.

### Product 1 — <name> (<surface, e.g., "chat", "search → answer", "inline code completion">)

- **idle:**
  - What the compose surface looks like:
  - Submit affordance (shape, position, label):
- **waiting (post-submit, pre-first-token):**
  - Measured TTFT (s) across three generations (rough estimate is fine):
  - Latency band (chapter 04): ≤1s / 1–3s / 3–10s / >10s:
  - Placeholder pattern: skeleton blocks / shimmer sweep / named-step progress / none / other:
  - Specific feedback text if any (e.g., "Searching 4 sources…"):
  - Where the submit affordance went (did the send button become a stop button?):
- **streaming:**
  - How Markdown mid-stream renders (any flicker on unterminated bold / list / code block?):
  - Scroll-anchoring policy (auto-follow / user-takeover on scroll / jump-to-latest affordance):
  - Code-block mid-stream treatment (if applicable):
  - Non-text artefact mid-stream treatment (image / tool-result placeholder, if any):
- **done:**
  - Post-output action bar (copy, regenerate, edit, undo — which are present and in what visual order):
  - Any citation / provenance affordance at done (bleeds into chapter 03):
- **cancelled:**
  - Can you cancel? How (button, keystroke, nowhere)?
  - What happens to the partial output on cancel (kept / discarded)?
  - How instant does the cancel feel (chapter 04's "cancel has to feel instant" test):
  - Post-cancel microcopy (verbatim):
  - Distinction (if any) between user-cancel and network-failure:
- **failed:**
  - What triggers the failed state that you could observe (network drop, content filter, rate limit — try to force one):
  - Error microcopy (verbatim):
  - Recovery affordances (retry, edit-and-resubmit):
- **Overall latency-band vs. feedback-shape fit (chapter 04 rule):**
  - Does the surface's feedback shape match its measured latency band? If TTFT is 4–6s, does the feedback name what is happening (chapter 04's rule for the 3–10s band)?

[repeat for Product 2, Product 3, Product 4]

## Motion-signature profile per product

For each product, in one or two lines:

- **Product 1 — <name>:**
  - Motion shape (gradient sweep / breathing dot / pulse / named-step progress / blinking caret / other):
  - Library signature (looks like Lottie / Rive / Motion One / CSS-only / unclear — this is a guess from the behaviour):
  - Duration / loop (rough):
  - Reduced-motion behaviour (test by enabling prefers-reduced-motion in OS or DevTools):
  - Brand character the motion signals (minimalist utility / high-end thoughtful / data-centred transparent / other):
- [repeat for Product 2–4]

## Synthesis — one-page decision log

- The product whose streaming state machine is closest to what I would design for my current surface, and the one deliberate divergence I would make:
- The product whose motion signature is closest to the brand I want, and the one deliberate divergence I would make:
- The one state (idle / waiting / streaming / done / cancelled / failed) most-often broken across the four products I audited:
- The one latency-band mismatch I observed (a product in the 3–10s band with 1–3s band feedback, or vice versa):
- The one partial-output readability failure I observed (chapter 04's Markdown-mid-stream, scroll-anchoring, or code-block rule):
- The three decisions this lab is forcing on my own exercise-04 design (one line each):
```

**Expected output:** `streaming-and-motion-signature-matrix.md` scaffolded; every section has empty prompts.

### Step 2 — Pick four products (5 min)

Chapter 04 names several reference products. Pick **four** with free-tier streaming you can access in the next 60 minutes. Cover at least two distinct *shapes* of streaming surface:

- **Chat surfaces** — [ChatGPT](https://chat.openai.com/), [Claude.ai](https://claude.ai/), [Gemini](https://gemini.google.com/).
- **Search → answer surfaces** — [Perplexity](https://www.perplexity.ai/), [Bing Copilot](https://www.bing.com/chat), [You.com](https://you.com/).
- **Inline-code-completion surfaces** — [GitHub Copilot in VS Code](https://github.com/features/copilot), [Cursor](https://cursor.sh/).
- **Long-form document-generation surfaces** — [NotebookLM](https://notebooklm.google/) (audio and long summary), [Claude Projects](https://www.anthropic.com/news/projects). <!-- needs-research: confirm Claude Projects feature name current at authoring time -->

Chapter 04's four reference motion signatures — Apple Intelligence's pulsing-rainbow-gradient border, ChatGPT's blinking caret and small circle, Claude's thinking pill, Perplexity's named-step progress — are good coverage choices but pick for what you can actually access.

Write the four product names into the scaffold at the `Products audited:` line.

**Expected output:** Four products chosen; the first product's "name + surface" header filled in.

### Step 3 — Decode Product 1's state machine (15 min)

Open the product's streaming surface. You are going to drive it through all six states and write down what you see — do not assume from memory.

**idle → waiting → streaming → done.** Submit a short prompt that will produce a 10–30s response (e.g., "Explain the EU AI Act Article 50 in two paragraphs"). Stopwatch the TTFT if you can — iPhone stopwatch, browser DevTools performance trace, or counting. Repeat two more times and take the median. Chapter 04's latency bands are ≤1s, 1–3s, 3–10s, >10s; place the measured TTFT.

While the stream is running, record:

- How the submit affordance transformed (did "Send" become "Stop"? did the position move? — chapter 04's "where the submit button was" test).
- How Markdown mid-stream renders. Submit a prompt that will produce a list or a table ("Give me a bulleted list of the five PAIR patterns" or "Make a 3-column markdown table of the four AI-UX references and their altitudes"). Watch for flicker on unterminated list items or table rows — chapter 04 is explicit that unterminated Markdown is a common partial-output failure.
- Scroll anchoring. While the stream is going, scroll up. Does the surface yank you back to the bottom? Does it stop auto-following? Is there a "jump to latest" affordance when you stop scrolling? Chapter 04's rule: *scroll anchoring belongs to the reader.*
- Code blocks. If your prompt produces a fenced code block, does the content render as syntax-highlighted code mid-stream or as plain monospace until the fence closes?

**done.** Once the stream finishes, record the post-output action bar in visual order (left-to-right or top-to-bottom). Note if any citation / provenance affordance is present (that bleeds into chapter 03 but is worth capturing).

**cancelled.** Submit another prompt and cancel mid-stream. Record:

- The cancel affordance (button position, keystroke if any).
- What happens to the partial output.
- How instant the cancel feels (count the beat between click and token-flow stopping).
- The post-cancel microcopy, verbatim.
- Whether the surface distinguishes user-cancel from network-failure (this may not be easy to test without dropping the network; note what you can).

**failed.** Try to force a failure. Options: disable your network mid-stream, submit a prompt that will likely trigger content moderation (chapter 05 refusal is distinct, but some products treat moderation as an error), or submit many prompts in quick succession to hit rate-limit. Record what you can.

**Latency-band vs. feedback-shape fit.** Chapter 04's test: at the measured TTFT, is the feedback shape what the chapter prescribes for that band? A product with 5s TTFT and a generic spinner is failing the 3–10s rule; a product with 5s TTFT and a "Searching 4 sources…" line is honouring it.

**Expected output:** Product 1's full state decoding filled in. Target ~250 words.

### Step 4 — Decode Product 2, 3, 4 (30 min, ~10 min each)

Repeat step 3 for the remaining three products. Resist the urge to re-use observations from Product 1 — the point of the matrix is *what differs*, not *what is the same*.

Specific comparison questions to keep in mind as you go:

- **Does the stop-button occupy the submit button's position?** Chapter 04's convention; most but not all products follow it.
- **What is the placeholder pattern?** Skeleton / shimmer / named-step / nothing. Chapter 04 is explicit that a *misleading* skeleton (1-line skeleton for a 20-line response) is worse than no skeleton.
- **Where does the cancel conversation break?** The common failure modes across products are: cancel button hidden until stream ends; cancel that keeps rendering for 3s after click; post-cancel state that doesn't say what was saved.
- **What is the failed-state treatment?** Most products are weakest here. A single generic "Something went wrong" is the chapter's canonical anti-pattern; a specific error-class treatment (network / model / content-filter / rate-limit) is the chapter's prescription.

**Expected output:** Products 2, 3, 4 state decodings filled in.

### Step 5 — Profile each product's motion signature (10 min)

Return to each product's *waiting* state (the moment post-submit before the first token). Observe the motion signature — the small animation that marks *the model is thinking.* Chapter 04's reference signatures:

- **Apple Intelligence's pulsing-rainbow-gradient border** — thoughtful, high-end.
- **ChatGPT's blinking caret and the small circle** — minimalist utility.
- **Claude's thinking pill** (during extended-thinking mode) — specific-behaviour signal.
- **Perplexity's "Searching X sources…"** — information-as-animation.

For each product, record:

- **Motion shape** — one of the above family, or a novel shape. Describe in one line.
- **Library signature** — a guess based on behaviour. Hints: Lottie-rendered loops are usually silky and complex; Motion One / CSS-only animations are usually simple and in-code; Rive animations usually respond to state. You will often not be sure — note the guess and your reason.
- **Duration / loop** — rough. "Pulses every ~1.5s" is specific enough.
- **Reduced-motion behaviour** — enable `prefers-reduced-motion` in your OS or DevTools (Chrome DevTools → Rendering → Emulate CSS media feature `prefers-reduced-motion: reduce`) and reload. Record whether the motion signature changes. Chapter 04's rule: *a reduced-motion variant is not optional. It is a WCAG obligation.*
- **Brand character** — what the motion signals about the product. "Minimalist utility" vs. "high-end thoughtful" vs. "data-centred transparent." One line per product.

**Expected output:** Motion-signature profile for each of four products filled in. Target ~60 words per product.

### Step 6 — Synthesise (10 min)

Fill in the synthesis section at the bottom of the matrix. Rules:

- **Closest state machine + one divergence.** Name the product whose streaming state machine is closest to what you would design for *your current surface* or a canonical starter (chat, search → answer, inline code, long-form). Name *one* specific divergence you would make and why. "Closest to Claude's state machine, but I would move the cancel confirmation microcopy from inline to a toast so the composer area stays clean" is the shape.
- **Closest motion signature + one divergence.** Same rule, for the motion signature. "Closest to Apple Intelligence's pulsing-gradient for brand character, but I would reduce the rainbow to a single brand-palette hue so it reads as *ours* not *Apple's*" is the shape.
- **One state most-often broken.** Which of the six states did the audit find was weakest across the products? For most audits this is *cancelled* or *failed* (chapter 04 says most products do these badly); verify against your own observations.
- **One latency-band mismatch.** Name a specific product and specific observation. "Product X has TTFT ~5s but a generic spinner — fails the 3–10s rule" is the shape.
- **One partial-output readability failure.** Specific observation. "Product Y's code blocks re-highlight on every token, causing visible repaint" or "Product Z yanks scroll to bottom on every token even when I've scrolled up."
- **Three decisions this lab is forcing on my own exercise-04 design.** The "making the lab change your week" prompt. Specific decisions, not vague rules. "I will place my cancel button in the submit-button position *and* bind ⌘. to cancel, after watching Product Z's cancel require two clicks" is the shape.

**Expected output:** Synthesis section filled in with five specific findings and three forced decisions.

### Step 7 — Checkpoint (5 min)

Re-read the whole matrix end-to-end. Verify:

- [ ] All four products have all six states filled in, not just the easy ones (idle, waiting, streaming, done). Cancelled and failed are where the audit teeth are.
- [ ] Every "verbatim microcopy" line is *verbatim*. Not paraphrased.
- [ ] Every TTFT measurement is backed by at least three samples (even if estimated).
- [ ] The latency-band vs. feedback-shape fit is answered yes/no for each product.
- [ ] The reduced-motion behaviour is tested, not assumed. (Easy to skip; worth verifying.)
- [ ] The synthesis's three forced decisions are *specific*, not "I will design a good cancel."

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Record each product's waiting → streaming transition.** 10-second screen-captures, named `product-N-transition.mp4`. Watching them side-by-side in a single video grid is a different analysis than reading the matrix; it reveals motion-token differences (duration, easing) that text does not.
- **Measure real TTFT with DevTools.** Browser DevTools' network tab can show the time-to-first-byte of the streaming response, which maps closely to TTFT for text-first surfaces. More accurate than stopwatch.
- **Audit a fifth surface in a different modality.** A text-to-image generation surface (DALL-E, Midjourney web, Firefly) has a very different streaming shape — the "stream" is a progressive refinement of the image, not a token stream. The state machine still applies but the visual language is completely different.
- **Pair with a learner from a different track.** Chapter 04 touches engineering concerns (SSE, chunked transfer) that an engineer can decode from DevTools in a way a designer cannot. A pair audit produces a richer matrix.
- **Build a "my chapter-04 state machine" diagram** off the back of the synthesis. Using the ASCII state machine in chapter 04 as the base, draw your own with the three forced decisions marked as annotated edges or state notes. This is the artefact that goes into exercise-04 if you run it next.
- **Author a public write-up.** Audit four public products, anonymise appropriately or name them with permission, and publish a short "streaming UX teardown" piece. Portfolio-quality artefact — the matrix compresses nicely to a one-page spread.

## What this lab is not

- It is not exercise-04. Exercise-04 produces a *designed* state machine and motion signature for your own surface. This lab produces the *decoded* comparison that feeds into it.
- It is not a judgement of which product is "best." Streaming UX is contextual to the product's purpose (minimalist-utility is correct for a code tool; thoughtful-high-end is correct for a flagship assistant). The matrix is to find patterns, not winners.
- It is not an engineering-depth audit. Chapter 04 is explicit that *the engineering of the stream itself* (SSE, WebSockets, backend streaming) belongs to [`mod-108`](../../mod-108-prototyping-with-ai-and-code-handoff/) and the engineering tracks. This lab decodes what the designer sees; the engineer's view is a separate decode.
- It is not accessibility-complete. The reduced-motion check is a load-bearing one but chapter 04 also calls out WCAG 2.2 SC 2.2.2 (Pause, Stop, Hide) broadly; the full accessibility decode lives in [`mod-109`](../../mod-109-accessibility-and-inclusive-design/). The one check in this lab is the *minimum*, not the complete audit.

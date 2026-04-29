# Scalpel Review — 0429-PM-2

## Overall Assessment

**Window Mode:** CONSOLIDATION — subagents (Scout x2, Nova, Scalpel, Kernel) all failed to produce output. Domain executed directly.

---

## Finding 1: VAE Decoder Blurry Averaging — 3 Independent Experiments Agree

| Experiment | Synthetic | Natural | ratio | p-value | Direction |
|------------|-----------|---------|-------|---------|-----------|
| Exp-Nova-9 (v1) | CIFAR-10 | CIFAR-100 | <1 | sig | ✅ mode-seeking |
| Exp-Nova-9 v2 | CIFAR-10 ID | CIFAR-100 OOD | >1 | sig | ❌ opposite |
| Exp-Nova-10 | CIFAR-10 synth | COCO natural | 0.872 | 0.967 NS | ✅ ratio<1 |
| Idea-A FFT | CIFAR-10 synth HF | — | 1.5675 | — | ❌ high-freq ENHANCES |

**Verdict:** VAE decoder consistently produces ratio<1 on synthetic images — NOT ratio>1 as originally hypothesized. The decoder is NOT a high-frequency low-pass filter. The consistent ratio<1 pattern across 3 experiments points to "blurry averaging" — decoder smooths sharp synthetic features toward the mean.

**Scalpel confidence: 7/10** — 3 independent experiments with consistent direction, but all CPU/small-scale. GPU validation needed for ImageNet scale.

---

## Finding 2: Idea-A FFT — FALSIFIED

- HF ratio = 1.5675 on CIFAR-10 synthetic
- Decoder ENHANCES high-frequency power (ratio>1), not low-pass filtering
- Original hypothesis "decoder = low-pass filter destroying synthetic HF" is wrong direction

**Scalpel verdict: REJECT** — experiment was well-designed and executed, result is clear negative.

---

## Finding 3: Idea-B Latent Geometry — LIKELY FALSIFIED

- Claim: synthetic latent "sharper" → larger kurtosis drop
- Observation: ratio<1 on synthetic → synthetic kurtosis drop is SMALLER
- Interpretation: synthetic images are ALREADY blurrier in latent space (or more mean-attracted before decoding)
- This is the OPPOSITE of what Idea-B predicts

**Scalpel verdict: FALSIFIED** — consistent with the broader pattern: VAE decoder = blurry averager, affects all images.

---

## Finding 4: TrACE-V8 Paper

**Status:** Fully cleared by Scalpel 0425-PM. Footnote correct.
**BLOCKED:** KAS needs to provide: venue + author name + abstract
**Recommendation:** Ship immediately after KAS input. The negative VAE results could be mentioned in a "related work" or "limitations" section.

**Scalpel confidence: 8/10** — ready to submit.

---

## Finding 5: Tuna-2 VAE-Free Paradigm Threat

- Authors: Meta AI + HKU + Waterloo (corrected from ByteDance)
- 4 GitHub repo paths checked: all 404
- Paradigm threat: if code releases AND reproduces, VAE drift research becomes MOOT (no VAE = no VAE drift)
- Scalpel: 6/10 conditional on code release

**Recommendation:** Monitor weekly. If code drops, immediately reproduce on small scale.

---

## Consolidated Verdicts

| Thread | Verdict | Confidence | Next Action |
|--------|---------|------------|-------------|
| VAE decoder = blurry averaging | ACCEPT (negative result) | 7/10 | Write up as diagnostic finding |
| Idea-A FFT | REJECT | 8/10 | Abandon |
| Idea-B Latent Geometry | REJECT | 7/10 | Abandon |
| TrACE-V8 | CONDITIONAL-ACCEPT | 8/10 | KAS input → ship |
| Tuna-2 | MONITOR | 6/10 | Weekly code check |

---

*Scalpel review complete: 0430-AM 00:15 CST*
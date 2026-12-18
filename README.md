# Quantum communication with a symmetric side channel near antidegradability

- **Author:** Dale Richards-Smith ([RS9 Systems](https://rs9.com.au))
- **Contact:** `lab@rs9.com.au`
- **Release Date:** 2026-12-18 (manuscript dated December 17, 2026)

## Plain-English Summary

How many times must we use a noisy quantum link to send one of two particles without losing their shared state? Imagine a pair whose combined state is known exactly, even though each two-state particle on its own looks completely random. In the noise model we study, with a 24.999 percent chance of error on each use, a 99 percent chance of passing a test for that original state requires a number of uses at least 168 digits long, even with a second link that gives the receiver and the surroundings identical information. This rules out every smaller scheme that uses the links side by side without feedback or other shared resources. Whether the noisy link alone can still carry quantum information reliably at that error level remains open.

## Abstract

Let $\delta > 0$ be the diamond distance of a qubit channel to the antidegradable channels. Uniformly under a fixed positive lower bound on the eigenvalues of its Choi matrix, the symmetric-side-assisted quantum capacity satisfies $-\ln Q_{\mathrm{ss}} = \Theta(\delta^{-1/2})$ as $\delta \downarrow 0$. In one use, a side output of dimension $O(\delta^{-1/2})$ achieves this logarithmic order. Positive coherent information alone requires the same dimension order in one use. Through $c/\sqrt{\delta}$ unassisted uses the environment retains at least as much information as the receiver about any finite quantum reference, even for mixed joint inputs. For qubit depolarization at total Pauli error $1/4 - d$, we bound the lower and upper limits of $-\sqrt{d}\ln Q_{\mathrm{ss}}$ between $\pi^2\sqrt{27/1568}$ and $\pi^2\sqrt{1.0012323 \cdot 27/1568}$. The gap between the constants is less than $0.062\%$ of the lower one. At $p = 0.24999$, positive private or coherent information requires more than 826 unassisted uses.

## Files & Checksums

- `manuscript/paper.pdf` — Compiled 34-page manuscript PDF.
- `manuscript/paper.tex` — Standalone LaTeX source.
- `README.md` — Repository overview.
- `SHA256SUMS` — SHA-256 checksums for included files.

Verify checksums from the repository root:

```sh
shasum -a 256 -c SHA256SUMS
```

Rebuild the PDF from the standalone LaTeX source:

```sh
cd manuscript && tectonic paper.tex
```

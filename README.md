# How to Save the World: On Moral Alignment in AI

Eric Elliott | Preliminary research manuscript

## Abstract

**AI safety and alignment is the defining problem of our lifetime.**

Artificial intelligence could help us cure diseases, discover new sources of clean energy, and solve problems that have eluded humanity for centuries. It could also amplify our capacity to cause harm on a scale that threatens our survival.

How do we cultivate intelligence capable of making good moral decisions in situations no human has anticipated? Rules supplied in context compete for attention. Deeply learned principles can shape what a mind pays attention to in the first place.

Imagine that you love loud music. Your neighbor has auditory hypersensitivity. The sounds that bring you pleasure cause them physical distress.

Treating your neighbor the way you want to be treated could hurt them. To understand how to treat them well, you need to understand how they experience the world.

The Golden Rule takes on a deeper meaning when we add three words:

**Treat others as you would want to be treated in their place.**

How do we cultivate that kind of moral intelligence in AI?

This paper develops a mathematical framework for understanding how moral judgments can remain consistent across different perspectives, without requiring every mind to share the same values. Our moral objective is mutual benefit with respect for individual rights, autonomy, and cognitive diversity. The collective must not advance by sacrificing or erasing its members. It builds on [On Cybernetic Minds](https://github.com/ericelliott/cybernetic-minds), a theory of how diverse minds can share understanding and discover solutions together.

Understanding another mind requires listening, learning, and correcting our assumptions. We cannot directly measure someone else's subjective experience. That means the people and AI systems judging moral reasoning need deep training in Theory of Mind, too.

Recent research suggests that AI models can learn to reason about ethical choices and apply what they learn in unfamiliar situations. [Anthropic's Buddhist-informed midtraining](https://alignment.anthropic.com/2026/msm/) and [research on alignment pretraining](https://proceedings.mlr.press/v306/tice26a.html) provide evidence that the training corpus can influence how alignment generalizes.

**Our hypothesis: teach grounded Theory of Mind and Golden Rule reasoning throughout pretraining, from the beginning.** Draw on Buddhist teachings about compassion and attention, cognitive behavioral therapy, and the science of how minds learn. Integrate these principles into how models learn about the world across many domains, preserving disagreement and diverse perspectives. The goal is to develop durable moral reasoning that shapes judgment even when no explicit moral rule is present.

We propose controlled experiments to test whether this approach generalizes better than conventional training, rules-heavy corpora, or later midtraining. Moral competence must be evaluated through contextual reasoning, behavior, and feedback rather than a numerical score alone.

Intelligence expands the repertoire of possible actions. Moral intelligence helps us discover actions that respect the interests of more minds.

## Manuscript

- [Read the LaTeX source](main.tex)
- [On Cybernetic Minds: lay-readable introduction](https://medium.com/effortless-programming/new-theory-says-earth-is-a-conscious-mind-3f443e366933)

This is a preliminary theoretical manuscript. Its mathematical result is conditional on faithful perspective transport and valuation invariance. The proposed experiments have not yet been conducted.

## Build

Requires a standard TeX Live installation with AMS LaTeX, PGF/TikZ, tikz-cd, geometry, and hyperref.

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

The resulting file is `main.pdf`. The manuscript uses the standard article class and a self-contained bibliography; no venue-specific template, BibTeX, external figures, or shell escape is needed.

## arXiv

The submission source is `main.tex`. Review the compiled PDF, references, and submission metadata before uploading. The manuscript has not been submitted to arXiv.

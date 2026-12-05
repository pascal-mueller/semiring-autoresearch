# semiring-autoresearch

> **Status: planning stage.** This repo describes the plan; implementation starts over the next days.

An autoresearch project on **semiring backpropagation**. It builds on the [master thesis](https://github.com/pascal-mueller/master_thesis) on max-product semiring backpropagation by [Pascal Müller](https://github.com/pascal-mueller) (ETH Zürich), and heavily on [Andrej Karpathy](https://github.com/karpathy)'s [autoresearch](https://github.com/karpathy/autoresearch): an agent edits a small training setup, runs short fixed-budget experiments, keeps what improves the metric and discards the rest.

## Idea

Standard backprop computes a derivative by summing products of local derivatives over all paths through the computation graph. You can swap that (+, ×) pair for another semiring and get a different answer from the same backward pass. Max-product, for example, gives the single highest-weighted gradient path ([Du et al., 2023](https://arxiv.org/abs/2307.03056)).

Beyond max-product, this space is barely explored. The project has two goals:

1. **Learn and study semiring backprop itself:** how different semirings behave on real training setups, what they actually measure, and where they break.
2. **Explore applications that haven't been researched yet,** using autoresearch-style loops to run many experiments cheaply.

## Directions

- **Why-questions.** Use top-path and related semirings to ask *why* a change made a model better, not just *whether* it did.
- **Other semirings.** Implement semirings such as top-k and entropy/expectation semirings, so we get a *distribution* over gradient paths and weights instead of a single path, and measure how "dense" or concentrated the gradient flow is.
- **Semiring quantities as training signals.** Try using such measures (e.g. gradient-flow concentration) as a loss or regularizer during training.
- **Autoresearch integration.** Give the agent these diagnostics alongside the validation metric, so it can reason about its experiments instead of only keeping or discarding them.

## Plan

1. Set up the autoresearch baseline (small GPT, fixed time budget, val_bpb).
2. Port and generalize the semiring backprop implementation from my master thesis to the ops that model uses.
3. Add further semirings behind a generic interface.
4. Run first experiments and log the findings here.

## Prior work and links

- [karpathy/autoresearch](https://github.com/karpathy/autoresearch): the autonomous experiment loop this project builds on
- [karpathy/nanochat](https://github.com/karpathy/nanochat): the training code autoresearch is based on
- Du et al. (2023), [Generalizing Backpropagation for Gradient-Based Interpretability](https://arxiv.org/abs/2307.03056) ([ACL 2023](https://aclanthology.org/2023.acl-long.669/))
- My master thesis, [Max-Product Semiring Backpropagation for Top Gradient Path Analysis in XOR Networks](https://github.com/pascal-mueller/master_thesis) (ETH Zürich)
- [Term paper](https://github.com/pascal-mueller/term_paper)

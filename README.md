# baby-vit

A Vision Transformer (ViT) written from scratch in PyTorch, as a learning project.

The model follows Dosovitskiy et al., *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale*
(2020, [arXiv:2010.11929](https://arxiv.org/abs/2010.11929)). Attention, patch embedding and the transformer blocks
are written by hand: no `nn.MultiheadAttention`, `nn.Transformer` or ready-made ViT models. PyTorch's autograd and
basic layers (`nn.Linear`, `nn.LayerNorm`) are used.

## Plan

1. Train on MNIST, to check that the pipeline works end to end.
2. Train on CIFAR-10, the usual benchmark for small ViTs trained from scratch.

## Setup

Needs Python 3.12 and [uv](https://docs.astral.sh/uv/).

```
uv sync
```

## Status

Work in progress. Nothing trains yet.

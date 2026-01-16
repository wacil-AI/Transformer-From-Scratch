# Transformer-From-Scratch
A pedagogical implementation of the Transformer architecture (Attention Is All You Need) from scratch using PyTorch.

### Features Included

Sinusoidal Positional Encoding: Injecting sequence order without using RNNs.

Multi-Head Attention: Capturing multiple relationships between tokens simultaneously.

Residual Connections & LayerNorm: "Add & Norm" blocks to keep gradients stable.

Causal Masking: Ensuring the decoder cannot "cheat" by looking at future words.

Cross-Attention: Linking the encoder's output with the decoder's generation process.

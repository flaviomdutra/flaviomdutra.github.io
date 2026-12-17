---
layout: ../../../layouts/Layout.astro
title: Essential Artificial Intelligence Concepts - Flávio Dutra
description: An introduction to foundation models, tokens, language models, and multimodal AI.
listingTitle: Essential artificial intelligence concepts
summary: An introduction to foundation models, tokenization, training objectives, and multimodal models.
category: ai
pubDate: 2026-12-16
tags:
  - artificial-intelligence
  - language-models
  - machine-learning
---

<div class="wrap page prose">

# Essential Artificial Intelligence Concepts

Foundation models are trained on large amounts of data and can be adapted to a
range of tasks. Language models are a type of model that processes or generates
text. These categories overlap: a language model can be a foundation model, but
not every foundation model is a language model.

## Tokens and text

Language models process text in units called **tokens**. A token may represent a
word, part of a word, punctuation, or another piece of text. The exact
tokenization depends on the model's tokenizer, so the same word may be
represented by different numbers of tokens in different models. As a rough
guide, 100 tokens correspond to about 75 words in English. This ratio varies by
language and text.

## How models learn to predict text

Two common training objectives are autoregressive and masked language modeling.
An autoregressive model learns to predict the next token from the tokens that
come before it, and can generate text by repeating this process. A masked model
learns to predict hidden tokens from the surrounding context, which may include
text both before and after the hidden section. BERT is a well-known example of a
model trained with this objective.

During training, a model's parameters — adjustable values that influence its
predictions — are updated to reduce errors on a learning objective. In many
language models, the text itself provides the training signal: the model learns
to predict tokens from other tokens in the text. This process is called
**self-supervised learning**. A larger parameter count alone does not determine
how much training is needed; model size, data, and available compute must be
considered together.

## Multimodal models

Multimodal models work with more than one type of data, such as text, images,
audio, or video. Depending on the model, they may accept these data types as
input, generate outputs in different formats, or do both. Their training
methods vary: they can combine self-supervised and supervised techniques,
depending on the modalities and capabilities involved.

</div>

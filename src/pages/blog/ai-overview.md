---
layout: ../../layouts/Layout.astro
title: Conceitos essenciais de inteligência artificial - Flávio Dutra
description: Uma introdução a modelos de fundação, tokens, modelos de linguagem e IA multimodal.
listingTitle: Conceitos essenciais de inteligência artificial
summary: Uma introdução a modelos de fundação, tokenização, objetivos de treinamento e modelos multimodais.
category: ai
pubDate: 2026-12-16
tags:
  - artificial-intelligence
  - language-models
  - machine-learning
---

<div class="wrap page prose">

# Conceitos essenciais de inteligência artificial

Modelos de fundação são modelos treinados com grandes volumes de dados e que
podem ser adaptados para diferentes tarefas. Modelos de linguagem são um tipo de
modelo que processa ou gera texto. As categorias se sobrepõem: um modelo de
linguagem pode ser um modelo de fundação, mas nem todo modelo de fundação é um
modelo de linguagem.

## Tokens e texto

Modelos de linguagem processam texto em unidades chamadas **tokens**. Um token
pode representar uma palavra, parte de uma palavra, pontuação ou outro trecho de
texto. A divisão depende do tokenizador usado pelo modelo; por isso, a mesma
palavra pode ser representada por quantidades diferentes de tokens em modelos
distintos. Como referência aproximada, em inglês, 100 tokens correspondem a
cerca de 75 palavras. Essa proporção varia conforme o idioma e o texto.

## Como os modelos aprendem a prever texto

Dois objetivos comuns de treinamento são o autoregressivo e o mascarado. Um
modelo autoregressivo aprende a prever o próximo token a partir dos tokens
anteriores e pode gerar texto repetindo esse processo. Um modelo mascarado
aprende a prever tokens ocultos usando o contexto ao redor, que pode incluir
texto antes e depois do trecho oculto. BERT é um exemplo conhecido de modelo
treinado com esse objetivo.

Durante o treinamento, os parâmetros do modelo — os valores ajustáveis que
influenciam suas previsões — são atualizados para reduzir os erros em uma tarefa
de aprendizado. Em muitos modelos de linguagem, o próprio texto fornece o sinal
de treinamento: o modelo tenta prever tokens a partir de outros tokens do texto.
Esse processo é chamado de **auto-supervisionado**. Um número maior de
parâmetros, por si só, não determina quanto treinamento é necessário; tamanho do
modelo, quantidade de dados e computação disponível precisam ser considerados
em conjunto.

## Modelos multimodais

Modelos multimodais trabalham com mais de um tipo de dado, como texto, imagens,
áudio ou vídeo. Dependendo do modelo, eles podem receber esses dados como entrada,
gerar saídas em diferentes formatos ou fazer ambos. Seus métodos de treinamento
variam: podem combinar técnicas auto-supervisionadas e supervisionadas, conforme
as modalidades e as capacidades desejadas.

</div>

# O que é o Yii

O Yii é um framework PHP de alto desempenho, baseado em pacotes, para
desenvolver aplicações modernas.  O nome Yii (pronuncia-se `Yee` ou `[ji:]`)
significa "simples e evolutivo" em chinês.  Você também pode pensar nele
como um acrônimo de **Yes It Is**!

## Para que o Yii é mais indicado

O Yii é um framework genérico de programação web.  Você pode usá-lo para
desenvolver todo tipo de aplicação web com PHP.  Por causa da sua
arquitetura e do suporte sofisticado a cache, ele é especialmente indicado
para aplicações de grande porte, como portais, sistemas de gerenciamento de
conteúdo, e-commerce, APIs REST etc.

## Como o Yii se compara a outros frameworks?

Se você já conhece outro framework, talvez queira saber como o Yii se
compara a ele:

- O Yii segue a [filosofia de ser prático e
  útil](../../internals/001-yii-values.md), buscando:
  - Desempenho tanto no desenvolvimento quanto na execução.
  - Padrões convenientes e personalizáveis.
  - Foco na prática.
  - Simplicidade.
  - Ser explícito.
  - Consistência.
  
  Yii will never try to over-design things mainly to follow some design patterns.
- Yii extensively uses PSR interfaces with the ability to reuse what PHP community created and even
  replace core implementations if needed.
- Yii is both a set of libraries and a full-stack framework. Its proven, ready-to-use features
  include caching, logging, template engine, data abstraction, development tools, code generation, and more.
- Yii is extensible. You can customize or replace every piece of the core's code. You can also
  take advantage of Yii's solid architecture to use or develop redistributable packages.
- High performance is always a primary goal of Yii.

A [strong core developer team](https://www.yiiframework.com/team/) supports
Yii with funding from the [OpenCollective
foundation](https://opencollective.com/yiisoft). A large community of
professionals also contributes to Yii's ongoing development. The team
follows web development trends and studies the best practices and features
of other frameworks and projects. It incorporates the most relevant ones
into the core framework and makes them available through simple, elegant
interfaces.


## Versões do Yii

Atualmente o Yii tem três versões principais disponíveis: 1.1, 2.0 e 3.0.

- A versão 1.1 é a geração antiga e está congelada, recebendo apenas
  correções de bugs.
- A versão 2.0 é a versão estável atual e está congelada, recebendo apenas
  correções de bugs.
- A versão 3.0 é a versão atual em desenvolvimento. Este guia trata
  principalmente da versão 3.


## Requisitos e pré-requisitos

O Yii3 exige PHP 8.2 ou superior, mas alguns pacotes funcionam com versões
mais antigas, como o PHP 7.4.

Usar o Yii exige conhecimento básico de programação orientada a objetos
(POO), já que o Yii é um framework totalmente orientado a objetos.  O Yii3
também usa recursos recentes do PHP, como declarações de tipo e
generators. Entender esses conceitos vai ajudar você a aprender o Yii3 mais
rápido.


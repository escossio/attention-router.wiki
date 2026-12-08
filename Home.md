# Andy / Attention Router — Engineering Wiki

**Documentação técnica da Andy e da infraestrutura de coordenação Attention Router.**

A Andy é concebida como inteligência contextual persistente governada pelo proprietário. O Attention Router coordena contexto, identidade, evidências, política e execução; o aplicativo Android é concebido como seu computador de bordo. Essa [declaração fundadora](https://github.com/escossio/attention-router/blob/e42c2ce33d06eb1569c804351e704088bd65f1b1/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md) define a direção do projeto, não certifica que todos os cenários estejam implementados ou em operação.

Esta Wiki organiza explicações e caminhos para as fontes. Os capítulos técnicos têm versões públicas em português e inglês, com contratos, código, testes e limites de evidência vinculados a revisões específicas. [English technical knowledge](https://escossio.github.io/attention-router/).

## Comece pela pergunta

| O que você quer compreender? | Onde consultar |
| --- | --- |
| O que são Andy e Attention Router? | [Visão geral da Andy](https://github.com/escossio/attention-router/wiki/Andy-Vis%C3%A3o-geral) · [Responsabilidades da arquitetura](https://escossio.github.io/attention-router/pt-br/execution-environments/#logical-responsibilities) |
| Quem pode autorizar uma ação? | [Fronteiras de autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#authority-boundaries) · [Aprovação por efeito](https://escossio.github.io/attention-router/pt-br/governance-authority/#execution-approval) |
| Quais fronteiras protegem identidades e informações? | [Modelo de confiança](https://github.com/escossio/attention-router/wiki/Seguran%C3%A7a-Modelo-de-confian%C3%A7a) · [Isolamento de tenants](https://github.com/escossio/attention-router/wiki/Seguran%C3%A7a-Isolamento-de-tenants) · [Políticas de divulgação](https://github.com/escossio/attention-router/wiki/Seguran%C3%A7a-Pol%C3%ADticas-de-divulga%C3%A7%C3%A3o) |
| O que persiste além da conversa? | [Modelos de contexto](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#context-models) · [Revalidação da evidência](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#revocation-and-delivery) |
| Como os componentes trocam dados? | [Fronteiras de comunicação](https://escossio.github.io/attention-router/pt-br/engine-communication/#communication-boundaries) |
| Como estado e recuperação são tratados? | [Recuperação e custódia](https://escossio.github.io/attention-router/pt-br/persistence-state/#recovery-and-custody) |
| Que evidência sustenta uma afirmação? | [Fontes de observação](https://escossio.github.io/attention-router/pt-br/observability-traceability/#evidence-sources) · [Contratos reproduzíveis](https://escossio.github.io/attention-router/pt-br/observability-traceability/#reproducible-contracts) |
| O que foi testado e quais limites permanecem? | [Evidências datadas de contexto](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#dated-evidence) · [Gates abertos](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#evidence-and-open-gates) · [Limites de autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#limits) |

## Como passar da arquitetura às evidências?

Os roteiros abaixo relacionam responsabilidades, contratos e testes nas revisões citadas. Eles oferecem caminhos de estudo e consulta para aprofundar as perguntas da seção anterior.

1. **Compreender a arquitetura:** [[Arquitetura geral|Attention-Router-Arquitetura-geral]] · [[Catálogo por responsabilidades|Attention-Router-Catálogo-de-motores]] · [[Fluxos e pipelines|Attention-Router-Fluxos-e-pipelines]].
2. **Acompanhar uma operação:** [[ExecutionIntent, Outbox e evidência de entrega|Attention-Router-ExecutionIntent-e-Outbox]].
3. **Conferir as provas:** [[CI distribuído|Infraestrutura-CI-distribuído]] · [[Matrizes de testes e seus limites|Engenharia-Matrizes-de-testes]].
4. **Verificar fronteiras de segurança:** [[Modelo de confiança|Segurança-Modelo-de-confiança]] · [[Isolamento de tenants|Segurança-Isolamento-de-tenants]] · [[Políticas de divulgação|Segurança-Políticas-de-divulgação]].

## Base técnica revisada

Cada domínio tem uma projeção em português nesta Wiki e um par de artigos públicos. Alterações técnicas são feitas na fonte editorial do repositório e passam por revisão antes de atualizar as projeções.

- 01. [[Redes e comunicação|Infraestrutura-Redes-e-comunicação]]: [Português](https://escossio.github.io/attention-router/pt-br/network/) · [English](https://escossio.github.io/attention-router/network/).
- 02. [[Arquitetura lógica e ambientes de execução|Infraestrutura-Arquitetura-lógica]]: [Português](https://escossio.github.io/attention-router/pt-br/execution-environments/) · [English](https://escossio.github.io/attention-router/execution-environments/).
- 03. [[Containerização e isolamento de componentes|Infraestrutura-Containers-e-ambientes]]: [Português](https://escossio.github.io/attention-router/pt-br/container-isolation/) · [English](https://escossio.github.io/attention-router/container-isolation/).
- 04. [[Comunicação entre motores e contratos|Attention-Router-Contratos-e-APIs]]: [Português](https://escossio.github.io/attention-router/pt-br/engine-communication/) · [English](https://escossio.github.io/attention-router/engine-communication/).
- 05. [[Persistência e gestão de estado|Infraestrutura-PostgreSQL]]: [Português](https://escossio.github.io/attention-router/pt-br/persistence-state/) · [English](https://escossio.github.io/attention-router/persistence-state/).
- 06. [[Observabilidade e rastreabilidade|Infraestrutura-OpenTelemetry]]: [Português](https://escossio.github.io/attention-router/pt-br/observability-traceability/) · [English](https://escossio.github.io/attention-router/observability-traceability/).
- 07. [[Governança e autoridade|Governança-Autoridade-e-controle]]: [Português](https://escossio.github.io/attention-router/pt-br/governance-authority/) · [English](https://escossio.github.io/attention-router/governance-authority/).
- 08. [[Inteligência contextual|Contexto-Inteligência-e-memória]]: [Português](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/) · [English](https://escossio.github.io/attention-router/contextual-intelligence/).

[Sitemap](https://escossio.github.io/attention-router/sitemap.xml) · [Fontes editoriais](https://github.com/escossio/attention-router/tree/main/docs/public/knowledge).

## Fontes e leitura das evidências

A [metodologia de evidências e reprodução independente](https://github.com/escossio/attention-router/blob/e42c2ce33d06eb1569c804351e704088bd65f1b1/docs/public/knowledge/README.md) distingue o que foi documentado, implementado, testado, integrado, demonstrado e validado operacionalmente. Os capítulos registram evidências em revisões e datas específicas; não são um painel do ambiente privado em tempo real. A publicação técnica não equivale a certificação independente ou autorização de operação.

- [Repositório Attention Router](https://github.com/escossio/attention-router) · [Documentação versionada](https://github.com/escossio/attention-router/tree/main/docs) · [ADRs](https://github.com/escossio/attention-router/tree/main/docs/adr).
- [Registros de estado do projeto](https://github.com/escossio/attention-router/blob/main/STATUS.md): conferir a data e o escopo de cada registro.
- [[Engenharia e evidências|Engenharia-e-evidências]]: metodologia e séries históricas.
- [[Matriz de capacidades — snapshot de 18/10/2026|Matriz-de-capacidades]]: registro histórico, não inventário atual.

> **Escopo público:** preservar dados de interlocutores, credenciais, topologias privadas e evidências operacionais brutas fora desta documentação. Propostas, índices iniciais e limitações devem permanecer identificados.

## Áreas da Wiki

- [[Andy|Andy]]
- [[Attention Router|Attention-Router]] · [[Arquitetura|Arquitetura]]
- [[MAESTRO|MAESTRO]]
- [[Infraestrutura|Infraestrutura]]
- [[Segurança|Segurança]]
- [[Engenharia|Engenharia]]
- [[Laboratório|Laboratório]]

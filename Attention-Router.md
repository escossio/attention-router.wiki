# Attention Router

O Attention Router fornece a infraestrutura de coordenação da Andy: contexto e propostas são separados de política, autorização, execução e comprovação de resultados. Consulte a [declaração fundadora](https://github.com/escossio/attention-router/blob/e42c2ce33d06eb1569c804351e704088bd65f1b1/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md) e as [responsabilidades lógicas](https://escossio.github.io/attention-router/pt-br/execution-environments/#logical-responsibilities).

**Escopo:** navegação temática; maturidade técnica depende das evidências de cada capacidade.

## Conteúdo

- [[Arquitetura geral|Attention-Router-Arquitetura-geral]]
- [[Catálogo de motores|Attention-Router-Catálogo-de-motores]]
- [[Fluxos e pipelines|Attention-Router-Fluxos-e-pipelines]]
- [[Governança e autoridade|Governança-Autoridade-e-controle]]
- [[Identidade e autoridade|Attention-Router-Identidade-e-autoridade]]
- [[Policy e autonomia|Attention-Router-Policy-e-autonomia]]
- [[ExecutionIntent e Outbox|Attention-Router-ExecutionIntent-e-Outbox]]
- [[Integrações|Attention-Router-Integrações]]
- [[Contratos e APIs|Attention-Router-Contratos-e-APIs]]

## Fontes canônicas

- [Documento oficial](https://github.com/escossio/attention-router/blob/main/docs/architecture.md)
- [Documentação oficial](https://github.com/escossio/attention-router/tree/main/docs/adr)

## Seção publicada: comunicação entre motores e contratos

[[Comunicação entre motores e contratos|Attention-Router-Contratos-e-APIs]] contém a projeção do quarto artigo aprovado. Versões públicas: [Português](https://escossio.github.io/attention-router/pt-br/engine-communication/) · [English](https://escossio.github.io/attention-router/engine-communication/). A comunicação por contrato, a movimentação de dados e a autoridade para produzir efeitos são fronteiras distintas. A validação offline não comprova comunicação integral em produção.

## Seção publicada: governança e autoridade

[[Governança e autoridade|Governança-Autoridade-e-controle]] contém a projeção do sétimo artigo aprovado. Versões públicas: [Português](https://escossio.github.io/attention-router/pt-br/governance-authority/) · [English](https://escossio.github.io/attention-router/governance-authority/). As fronteiras de identidade, consentimento, aprovação e execução mantêm seus próprios escopos; testes selecionados não certificam todas as operações ou instalações.

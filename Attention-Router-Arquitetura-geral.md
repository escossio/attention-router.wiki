# Arquitetura geral

**Área:** [[Attention Router|Attention-Router]]
**Estado:** referência de consulta baseada nas fontes; revisão documental de 08/12/2026.
**Base de consulta:** repositório na revisão `8405d43f2eb3d1590f33e0a17723a983e40a40c7` e capítulos públicos aprovados, que preservam suas próprias revisões de evidência.

## Qual é o papel do Attention Router na Andy?

A Andy tem como direção de produto ampliar a compreensão e a atuação contextual do proprietário. O Attention Router fornece a coordenação entre informação, identidade, contexto, autoridade e execução. O aplicativo Android é concebido como superfície de controle do proprietário; canais de mensagens são interfaces possíveis. Essa definição vem do [propósito fundador](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md), que distingue expressamente visão de produto de funcionalidade demonstrada.

Esta página orienta a leitura dos contratos existentes. Os agrupamentos abaixo descrevem responsabilidades lógicas; não contam processos, containers ou máquinas. Essa distinção é desenvolvida no capítulo de [arquitetura lógica](https://escossio.github.io/attention-router/pt-br/execution-environments/#logical-responsibilities).

## Por onde consultar cada responsabilidade?

| Pergunta | Contrato ou explicação de entrada | Evidência e limite a conferir |
| --- | --- | --- |
| Como um evento é recebido com identidade verificável? | [Admissão autenticada](https://escossio.github.io/attention-router/pt-br/engine-communication/#authenticated-admission) | Vínculo da integração, validação, bytes persistidos e recibo de admissão; o recibo não comprova entrega externa. |
| O que a Andy pode considerar como contexto? | [Histórico, arquivo, memória e projeções](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#context-models) | Origem, identidade, elegibilidade e validade; persistência não transforma hipótese em fato. |
| Quem pode autorizar uma consequência? | [Fronteiras de autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#authority-boundaries) | Identidade, grants, consentimento e aprovação têm contratos próprios; a proposta do modelo não os substitui. |
| Como trabalho pendente e efeitos são registrados? | [Consistência transacional](https://escossio.github.io/attention-router/pt-br/persistence-state/#transactional-consistency) | Estado durável, transações e recuperação; confirmação do banco não é confirmação do provedor. |
| Onde ficam as fronteiras de execução? | [Ambientes](https://escossio.github.io/attention-router/pt-br/execution-environments/#execution-environments) e [isolamento de containers](https://escossio.github.io/attention-router/pt-br/container-isolation/#process-privileges) | Separação de processos e privilégios documentados; não equivalem a inventário produtivo atual. |
| Como investigar um resultado? | [Fontes de evidência](https://escossio.github.io/attention-router/pt-br/observability-traceability/#evidence-sources) | Correlacionar decisão, execução e observação externa sem confundir trace com prova de entrega. |

## Como essas responsabilidades se comunicam?

Há chamadas Python dentro do processo, registros duráveis consumidos por workers e fronteiras HTTP específicas. A [composição do worker](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/infrastructure/worker.py) mostra funções de decisão, contexto, integração e execução no mesmo componente de coordenação. Consultar uma função nesse arquivo não demonstra que o respectivo caminho esteja habilitado; o capítulo de [comunicação entre motores](https://escossio.github.io/attention-router/pt-br/engine-communication/#communication-boundaries) explica essa separação.

Para posicionamento de rede, comece pelo [capítulo de rede](https://escossio.github.io/attention-router/pt-br/network/) e pelo [contrato de comunicação e posicionamento](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture/container-communication-network-placement-v1.md). A conectividade deriva de quem precisa comunicar-se com quem; um novo componente não exige automaticamente endereço dedicado. Alcançabilidade e autorização de aplicação são controles distintos.

## Como evitar confundir arquitetura, implementação e operação?

Para avaliar uma capacidade, siga contrato, código, teste e evidência de ambiente, registrando o alcance de cada fonte. Essas dimensões são independentes na [metodologia pública](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/README.md). Uma suíte sintética ou registro operacional datado não certifica a instalação atual. No caso de efeitos, consulte especificamente [aprovação e admissão de execução](https://escossio.github.io/attention-router/pt-br/governance-authority/#execution-approval): preparar, congelar ou aprovar um intent não dispara o provedor por si só.

Continue pelo [[Catálogo de motores|Attention-Router-Catálogo-de-motores]] para localizar contratos e arquivos de teste, ou por [[Fluxos e pipelines|Attention-Router-Fluxos-e-pipelines]] para distinguir os percursos. A [arquitetura histórica](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture.md), referência do índice anterior, permanece acessível para rastreio da evolução; suas descrições de fases devem ser lidas junto das fontes específicas posteriores.

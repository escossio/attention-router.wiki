# Catálogo de motores

**Área:** [[Attention Router|Attention-Router]]
**Estado:** referência de consulta baseada nas fontes; revisão documental de 08/12/2026.
**Base de consulta:** repositório na revisão `8405d43f2eb3d1590f33e0a17723a983e40a40c7`.

## O que significa “motor” neste catálogo?

Motor é uma responsabilidade lógica. Não significa necessariamente serviço de rede, container ou processo independente. O catálogo seleciona fronteiras úteis para consulta e não pretende enumerar todos os módulos. A [explicação aprovada de comunicação](https://escossio.github.io/attention-router/pt-br/engine-communication/#communication-boundaries) e a [composição versionada do worker](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/infrastructure/worker.py) mostram por que agrupar funções não equivale a descrever uma implantação.

## Onde encontro responsabilidade, contrato e evidência?

Os arquivos de teste abaixo são pontos de inspeção do comportamento delimitado. A tabela não declara uma nova execução dessas suítes nem aprovação operacional. Procedimentos e resultados reproduzidos permanecem nos capítulos públicos, associados às revisões ali informadas, conforme a [metodologia de evidências](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/README.md).

| Responsabilidade consultada | Contrato ou implementação | Evidência selecionada e seu recorte |
| --- | --- | --- |
| Admitir eventos de integração e encaminhar trabalho canônico | [Transporte neutro](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-transport-v0.md) | [Teste do gate de dispatch](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_integration_dispatch_runtime.py): caminho desabilitado e encaminhamento de lote delimitado com dispatcher substituído. |
| Delimitar a informação fornecida ao agente | [AllowedAgentContext](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/agents/context.py) | [Testes do contexto](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_agent_context.py): campos de capacidade, divulgação e exclusão de identificadores brutos específicos do payload. |
| Selecionar memória e contexto do proprietário | [Modelos contextuais e proveniência](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#context-models) | [Testes de Personal Context](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_personal_context.py): aliases, escopo de tenant, claims secretos ou expirados e identidade ambígua. |
| Separar proposta e decisão de autoridade | [Política fora do modelo](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0012-policy-outside-model-authority.md) e [capabilities e grants](https://escossio.github.io/attention-router/pt-br/governance-authority/#capabilities-policy) | [Reprodução de autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#evidence-reproduction): contratos selecionados de sessão, autorização e binding, com limites explícitos. |
| Vincular aprovação ao intent congelado | [Autorização humana de domínio](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/domain/human_execution_authorization.py) | [Testes de autorização](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_execution_intent_authorization.py): intent, fingerprint, aprovador, expiração e decisão terminal. |
| Admitir trabalho elegível na outbox conversacional | [Execução e outbox](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/execution.py) | [Testes de execução](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_execution.py): liberação por intent, gate global, enfileiramento único e bloqueio sem orçamento reservado. |
| Correlacionar etapas sem substituir evidências | [Observabilidade e fontes](https://escossio.github.io/attention-router/pt-br/observability-traceability/#evidence-sources) | [Testes de tracing](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_tracing.py): instrumentação exercitada com exportador em memória, não comprovação de entrega por um provedor. |

## Como escolher a fonte correta para uma dúvida?

Para formatos de mensagens, comece por [contrato neutro e validação](https://escossio.github.io/attention-router/pt-br/engine-communication/#neutral-message-contract). Para histórico, claims e grafo, use [inteligência contextual](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#context-models). Para uma ação recusada ou pendente, investigue a fronteira aplicável em [governança](https://escossio.github.io/attention-router/pt-br/governance-authority/#authority-boundaries), preservando a diferença entre conhecer, consultar, divulgar e executar.

A existência de um contrato de capability, de uma função no worker ou de um teste não demonstra ativação. Em particular, o [transporte neutro](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-transport-v0.md) documenta receptor e dispatch com gates separados e padrão desabilitado; suas famílias de mensagens não são operações de rede universalmente disponíveis.

## Onde estão o percurso e o histórico dessas responsabilidades?

[[Fluxos e pipelines|Attention-Router-Fluxos-e-pipelines]] organiza os caminhos por entrada, estado persistido e consequência. [[Arquitetura geral|Attention-Router-Arquitetura-geral]] oferece a visão transversal. A referência do índice inicial à [arquitetura histórica](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture.md) é preservada para acompanhar decisões de fases anteriores; não substitui os contratos específicos deste catálogo.

# Fluxos e pipelines

**Área:** [[Attention Router|Attention-Router]]
**Estado:** referência de consulta baseada nas fontes; revisão documental de 08/12/2026.
**Base de consulta:** repositório na revisão `8405d43f2eb3d1590f33e0a17723a983e40a40c7` e capítulos públicos aprovados.

## Qual percurso corresponde à pergunta que estou investigando?

Receber um evento, atualizar contexto, aprovar um efeito e confirmar uma entrega respondem a perguntas diferentes. Os contratos de [comunicação](https://escossio.github.io/attention-router/pt-br/engine-communication/#communication-boundaries) e [autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#authority-boundaries) descrevem fronteiras relacionadas, sem estabelecer uma única máquina de estados para toda a arquitetura. Os percursos abaixo são roteiros de leitura, não alegações de que todos estejam ativos no ambiente atual.

## Como um evento neutro chega ao plano canônico?

No ingresso neutro, o conector apresenta um `inbound_event`; o servidor verifica formato e vínculo autenticado de integração/tenant. A admissão persiste bytes e trabalho recuperável antes de devolver o recibo. Um dispatcher com gate separado pode projetar esse trabalho em evento canônico e timeline, revalidando autoridade e integridade. Essa projeção não chama modelo, decisão, outbox ou provedor. Veja [admissão autenticada](https://escossio.github.io/attention-router/pt-br/engine-communication/#authenticated-admission) e [dispatch canônico](https://escossio.github.io/attention-router/pt-br/engine-communication/#canonical-dispatch).

O [contrato de transporte](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-transport-v0.md) mantém receptor e dispatcher desabilitados por padrão. Ele distingue esse ingresso do legado e não implementa transporte genérico de todas as famílias de wire. “Admitido” significa trabalho durável nessa fronteira, não resposta produzida ou efeito externo concluído.

## Como uma interação pode chegar a uma resposta externa?

No caminho conversacional descrito pela [visão arquitetural](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture/overview.md), a interação tem identidade de tenant/contato e fornece contexto delimitado à Andy. A saída estruturada propõe trabalho. A [política permanece fora da autoridade do modelo](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0012-policy-outside-model-authority.md); texto ou confiança da proposta não concedem autorização.

Para o caminho de intent canônico e aprovação, preparação e congelamento são inertes. A aprovação persistida vincula-se ao escopo exato; sua ponte de produção ainda cria projeção `BLOCKED`/`HELD`. A execução conversacional aplica controles próprios antes da outbox, e enfileirar não confirma entrega. O capítulo de [aprovação e execução](https://escossio.github.io/attention-router/pt-br/governance-authority/#execution-approval) delimita essas representações, inclusive a diferença para invocação de provedores internos de capability. Continue em [[ExecutionIntent e Outbox|Attention-Router-ExecutionIntent-e-Outbox]].

## Como contexto se atualiza sem transformar captura em ação?

A [arquitetura de memória](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/memory/architecture.md) separa arquivo pesquisável de claims promovidos. Sua importação histórica não entra no ingresso ao vivo nem cria decisões, intents ou outbox. O [contrato das duas trilhas](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture/channel-context-dual-track-v1.md) exige considerar continuidade de eventos novos e aceleração por histórico disponível, com proveniência e progresso próprios; não afirma que toda fonte já ofereça ambos.

Para acompanhar seleção, identidade, hipóteses e revisão das fontes, consulte [modelos contextuais](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#context-models). Para entender quando um resultado precisa ser revalidado antes de divulgação, consulte [revogação e entrega contextual](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#revocation-and-delivery). Capturar, recuperar e divulgar são fronteiras distintas.

## O que muda quando há voz?

A entrada de voz precisa de transcrição pronta para fornecer texto efetivo ao caminho de decisão. Na saída, a derivação TTS e a normalização de mídia antecedem o transporte. Transcrição pronta, áudio gerado e item enfileirado não comprovam envio. A [visão arquitetural](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture/overview.md) distingue essas etapas e a [ADR de evidência de entrega](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0013-delivery-evidence.md) exige registrar proposta, execução e resultado externo separadamente.

## Que evidência acompanha cada fronteira?

| Fronteira investigada | Fonte para interpretar o resultado |
| --- | --- |
| Admissão durável, replay ou conflito | [Prova de admissão transacional](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-admission-proof-v0.md) |
| Trabalho persistido e processamento posterior | [Outbox e estado de entrega](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0019-transactional-outbox-and-delivery.md) |
| Correlação entre registros e observações | [Fontes de evidência e seus limites](https://escossio.github.io/attention-router/pt-br/observability-traceability/#evidence-sources) |

Para localizar implementações e testes, use o [[Catálogo de motores|Attention-Router-Catálogo-de-motores]]. A [arquitetura histórica](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture.md), antes indicada neste índice, permanece como registro da evolução; seus fluxos resumidos não devem fundir os caminhos específicos acima.

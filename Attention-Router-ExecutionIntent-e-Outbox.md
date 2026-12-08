# ExecutionIntent e Outbox

**Área:** [[Attention Router|Attention-Router]]

**Escopo:** roteiro de consulta técnica; fontes conferidas na revisão `8405d43f2eb3d1590f33e0a17723a983e40a40c7`, em 08/12/2026.

## O que distingue intenção, autorização, efeito e entrega?

Uma intenção descreve o efeito pretendido. A autorização permite um escopo específico; o enfileiramento registra trabalho durável; a chamada externa tenta produzir o efeito; a evidência retornada permite afirmar somente o resultado correspondente. A [ADR 0013](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0013-delivery-evidence.md) separa proposta, autorização, execução e evidência de entrega. A [ADR 0019](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0019-transactional-outbox-and-delivery.md) separa persistência transacional e chamadas ao provedor.

Há representações distintas: o `ExecutionIntent` canônico, sua projeção operacional e a outbox conversacional. Não formam uma máquina de estados universal para toda operação da Andy. O capítulo aprovado de [governança e execução](https://escossio.github.io/attention-router/pt-br/governance-authority/#execution-approval) delimita essa relação.

## O que cada estado permite concluir?

| Registro ou fronteira | Fato estabelecido pelo contrato | Limite da conclusão |
| --- | --- | --- |
| Intent canônico `PREPARED` / `FROZEN` | Escopo preparado; congelamento calcula fingerprint determinístico. | Preparar e congelar são inertes. |
| Autorização humana `APPROVED` | Decisão vinculada ao intent exato, sujeita às validações de autoridade. | Aprovação não envia uma mensagem. |
| Pai `MATERIALIZED`; projeção `BLOCKED` / `HELD` | A ponte criou a projeção operacional correspondente. | Continua exigindo admissão e liberação posteriores. |
| Outbox `PENDING` / `PROCESSING` | Trabalho registrado ou selecionado pelo worker. | Não comprova efeito externo. |
| Outbox `DONE` após despacho pelo adaptador wwebjs | O adaptador aceitou retorno `sent` ou `already_sent` e a finalização local ocorreu. | Não comprova leitura nem entrega física final ao destinatário. |
| `AMBIGUOUS` / `RECONCILIATION_REQUIRED` | Resultado externo incerto ou confirmação externa com finalização local incompleta. | Não autoriza replay automático. |

Fontes da tabela: [domínio canônico](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/domain/execution_intent.py), [ponte de produção](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/platform/production_bridge.py), [processamento da outbox](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/services.py) e [adaptador wwebjs](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/adapters/wwebjs_outbound.py).

## O que ainda precisa ser validado depois de congelar ou aprovar?

O fingerprint identifica o escopo semântico congelado; não é uma autorização. O método de atualização do domínio recusa alterações e orienta criar outro intent. A ponte de produção revalida fingerprint, expiração, dependências de autoridade, destinatário e resposta, recusando divergência semântica. A [decisão de aprovação](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/platform/human_approval_decision.py) verifica o vínculo com o pai, estado, prazo e tenant; os caminhos de canal verificam aprovador e contexto. Repetição não deve trocar a decisão terminal nem ampliar o escopo.

A [execução conversacional](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/execution.py) verifica habilitação, liberação por intent, autonomia ou review aprovado, destinatário, elegibilidade externa e transporte pronto. A admissão de efeitos controlados acrescenta reservas e vínculos de segurança. Passar por uma fronteira não dispensa as seguintes; a materialização de produção, isoladamente, não cria outbox nem chama transporte.

## O que o commit protege, e onde essa garantia termina?

No fluxo de núcleo documentado, decisão e trabalho de outbox fazem commit juntos; rollback anterior ao commit remove ambos. No processamento, o worker confirma os claims e libera seus locks antes das chamadas de rede. Portanto, existe uma fronteira entre o estado durável local e o efeito no provedor: o banco não desfaz uma mensagem já enviada. Consulte [consistência transacional](https://escossio.github.io/attention-router/pt-br/persistence-state/#transactional-consistency) e `process_outbox` na fonte acima.

O enfileiramento conversacional usa `execution:{intent.id}` como chave de idempotência e procura trabalho existente. Isso sustenta deduplicação nesse caminho; não oferece garantia universal de efeitos externos exatamente uma vez.

## Quando repetir, e quando reconciliar?

O worker distingue falha anterior à tentativa externa de resultado incerto. Falhas elegíveis sem tentativa externa podem produzir `RETRY`, com limite de tentativas. No caminho wwebjs, timeout ou erro de transporte ambíguo interrompe a repetição: a linha fica `AMBIGUOUS`. Claims externos vencidos e linhas externas legadas em `RETRY` também são isolados da seleção automática.

Se o provedor confirmou e o commit de finalização local falhou, o estado é `RECONCILIATION_REQUIRED`. A investigação precisa correlacionar outbox, intent e evidência do transporte antes de decidir qualquer ação adicional. Esses comportamentos estão implementados em `claim_outbox` e `process_outbox`; os [testes de transporte](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_wwebjs_outbound.py) simulam timeout, HTTP 503, claim vencido e falha de commit após confirmação, verificando ausência de novo envio.

## Quais testes consultar, e o que foi efetivamente demonstrado?

| Pergunta | Teste versionado e alcance |
| --- | --- |
| Congelar executa alguma coisa? | [Domínio ExecutionIntent](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_execution_intent.py): fingerprint, mudanças materiais selecionadas, congelamento e aposentadoria inertes. |
| Aprovar já libera efeitos? | [Integração PostgreSQL de aprovação](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/integration/test_postgres_human_approval_execution_intent_integration.py): vínculo exato, recusa de aprovador/contexto incorretos, expiração, replay e parada após aprovação. |
| Qual fronteira é transacional? | [Núcleo PostgreSQL](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/integration/test_postgres_core.py): rollback de decisão/outbox, concorrência, seleção com locks e retry delimitado. |
| Enfileirar significa enviar? | [Execução conversacional](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_execution.py): controles independentes, enfileiramento único e recusa sem orçamento reservado. |

Esses arquivos descrevem cobertura verificável; não são recibos de uma execução realizada nesta revisão editorial. O [registro publicado de 07/12/2026](https://escossio.github.io/attention-router/pt-br/persistence-state/#reproducible-contracts) informa 41 testes aprovados, incluindo nove do domínio ExecutionIntent, na revisão `74881bef3b50557074f7f36362c757ddc577aafd`. Usou dados sintéticos, arquivos temporários e SQLite; não demonstrou concorrência PostgreSQL, provedor real ou recuperação produtiva. Nenhuma nova suíte foi executada para este roteiro.

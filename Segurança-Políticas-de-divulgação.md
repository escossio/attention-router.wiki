# Políticas de divulgação

**Área:** [[Segurança|Segurança]]

**Escopo:** roteiro de consulta; fontes examinadas na revisão `8405d43f2eb3d1590f33e0a17723a983e40a40c7`, em 08/12/2026.

## Conhecer uma informação permite divulgá-la?

O [propósito fundador](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md) distingue conhecer, consultar, divulgar, solicitar aprovação, executar e registrar o resultado. Uma informação disponível no contexto não concede permissão para compartilhá-la com qualquer destinatário. Autorizar uma divulgação também não autoriza outro efeito sobre o recurso.

O exemplo fundador de permitir compartilhar uma chave Pix sem permitir consultar saldo ilustra essa separação; não comprova integração financeira implementada. Para a arquitetura existente, é preciso identificar **qual dado, qual audiência, qual finalidade e qual fronteira** foram autorizados. O capítulo de [governança](https://escossio.github.io/attention-router/pt-br/governance-authority/#authority-boundaries) organiza essas dimensões.

## Onde as fronteiras de informação se separam?

| Fronteira | O que conferir | Limite |
| --- | --- | --- |
| Recebimento e armazenamento | Identidade, origem e registro durável. | Ter bytes armazenados não estabelece permissão de divulgação. |
| Uso contextual da fonte | Consentimento, finalidade, sensibilidade, versões e retenção. | Uma fonte elegível não libera todo o acervo. |
| Contexto fornecido ao modelo | Projeção de campos e política aplicável à audiência. | O formato do prompt não substitui controles nos chamadores. |
| Entrega do resultado | Autoridade atual e dependências da evidência na fronteira efetiva. | Autoridade de leitura não concede execução nem entrega a terceiros. |

As fronteiras concretas estão no [consentimento de fonte](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/context_consent.py), no [contexto do agente](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/agents/context.py) e na [leitura com entrega revalidada](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/staged_read.py). São contratos relacionados, com escopos próprios.

## Qual política de divulgação está implementada para presença?

O avaliador [evaluate_disclosure_authority](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/platform/disclosure.py) trata um caso restrito: presença/disponibilidade. Exige uma diretiva `DISCLOSE_CURRENT_PRESENCE`, permissão `availability_hint` e estado de presença com audiência `all` ou `everyone`. A ausência de qualquer requisito produz recusa.

A projeção `project_private_state_for_agent` filtra novamente: aceita somente `presence/effective`, audiência permitida e status pertencente ao conjunto definido. Projeta apenas `status` e `audience_scope` dentro do valor. O [pipeline de decisão](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/decision_pipeline.py) resolve diretivas efetivas e política antes dessa projeção; no caminho padrão de visitante, esvazia o estado privado.

Essa integração controla a parcela de presença fornecida ao agente. Não é um classificador universal de informação sensível nem um filtro de todos os envios. `AllowedAgentContext.prompt_payload` retira os campos superiores `actor_id` e `binding_id`; isso não constitui anonimização automática dos demais campos ou do texto recebido. A inspeção deve acompanhar o preenchimento do contexto e o caminho de saída correspondente.

## O consentimento contextual permite compartilhar qualquer fonte?

`SourceConsent` identifica tenant, proprietário, conta, conversa, mensagem, recibo, finalidade e prazos. Seu predicado está limitado a fontes `wwebjs`, sensibilidade `NORMAL` e finalidade `prospective_context`, com retenção por camada. A identidade de proprietário ou a existência de uma conversa, isoladamente, não satisfazem esse contrato.

O [consentimento PostgreSQL](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/context_pg_consent.py) acrescenta revisão do escopo, versões e digest de mensagem/recibo, retirada e elegibilidade atual. A permissão fica vinculada à transação; não pode ser reutilizada depois de seu encerramento. O [adaptador ClientSession](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/client_context_staged.py) reautentica o proprietário do escopo. Esse percurso de consulta do proprietário não implementa uma autorização geral para divulgar resultados a interlocutores externos.

## O que acontece se a autorização mudar durante a consulta?

`StagedRead` separa captura autorizada, cálculo desacoplado e entrega sob nova verificação. O adaptador final confere autoridade, escopo, pergunta, consentimento, época contextual e dependências da evidência. O callback deve envolver a divulgação efetiva dos bytes; apenas construir uma resposta HTTP não satisfaz o contrato. A chamada retorna um recibo com digest e tamanho, sem devolver um corpo protegido reutilizável fora dessa fronteira.

A ordenação importa: retirada anterior à revalidação bloqueia a entrega; uma revogação que aguarda uma entrega já autorizada passa a bloquear usos posteriores. A garantia depende dos caminhos cooperantes e da disciplina de locks, conforme [revogação e entrega contextual](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#revocation-and-delivery). Não recolhe bytes já divulgados. Retenção declarada e retirada de suporte contextual também não comprovam exclusão física de todos os backups. Consulte [consentimento e revogação](https://escossio.github.io/attention-router/pt-br/governance-authority/#consent-revocation) para esses limites.

## Quais verificações sustentam essas distinções?

| Pergunta | Testes versionados e alcance inspecionado |
| --- | --- |
| A presença é recusada sem seus requisitos? | [Divulgação](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_disclosure.py): ausência de diretiva, política ou presença. |
| O payload retira os dois identificadores superiores? | [Contexto do agente](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_agent_context.py): ausência desses campos e presença dos campos estruturados esperados. |
| Uma fonte alterada continua elegível? | [Predicado de consentimento](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_pg_source_consent.py): recusas por identidade, conteúdo, revisão, sensibilidade, retirada e prazo. São verificações offline, sem prova de concorrência PostgreSQL. |
| A retirada pode impedir o corpo HTTP? | [Leitura em fases](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/integration/test_postgres_staged_context.py): fixtures controladas verificam corpo vazio após retirada/expiração e ordenação entre envio e revogação. |

O teste HTTP combina ClientSession e PostgreSQL com consentimento de laboratório (`LabConsent`) em SQLite. Esse recorte não estabelece a mesma prova de concorrência para o leitor de consentimento PostgreSQL.

Nenhuma suíte foi executada para esta consolidação. Os arquivos indicam contratos e assertions disponíveis, sem certificar ausência universal de vazamento ou ativação operacional. Continue em [[Modelo de confiança|Segurança-Modelo-de-confiança]], [[Isolamento de tenants|Segurança-Isolamento-de-tenants]] e [[ExecutionIntent e Outbox|Attention-Router-ExecutionIntent-e-Outbox]].

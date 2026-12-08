# Isolamento de tenants

**Área:** [[Segurança|Segurança]]

**Escopo:** roteiro de consulta; contratos, implementação e testes inspecionados na revisão `8405d43f2eb3d1590f33e0a17723a983e40a40c7`, em 08/12/2026.

## Que identidades precisam permanecer distintas?

O tenant delimita o espaço ao qual dados e operações pertencem. Identidade humana, vínculo de participação (`membership`), dispositivo, sessão e ator de canal cumprem funções diferentes. Um login identifica uma pessoa; o vínculo ativo e seu papel delimitam sua participação; a sessão associa identidade, dispositivo e tenant. Ser remetente de uma mensagem não estabelece condição de proprietário. O capítulo de [identidade e autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#identity-tenancy) relaciona essas fronteiras e suas fontes.

A separação precisa sobreviver ao ingresso, à persistência, à resolução de referências e à seleção contextual. Os contratos abaixo mostram controles específicos desses percursos, preservando o princípio fundador de [considerar identidade, evidência e autorização](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md).

## Quem determina o tenant de um evento recebido?

No [ingresso interno legado](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/explicit-tenant-runtime-v0.md), o corpo assinado por HMAC deve trazer `tenant_id` explícito, existente e ativo. A assinatura cobre essa afirmação, mas o segredo compartilhado não está vinculado a um único tenant ou instalação. A fronteira confia no principal interno autenticado para afirmá-lo. Os defaults preservados para chamadas internas e testes não são aceitos como omissão no HTTP autenticado.

O [ingresso neutro](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-transport-v0.md) estabelece outra relação: a credencial opaca resolve um binding mantido pelo servidor, com audiência, tenant, tipo/nome da integração, instância e conta opcional. O corpo precisa corresponder exatamente a esse vínculo. Ausência de conta significa vínculo sem conta, nunca curinga. Cabeçalhos ou campos do cliente não criam autoridade para escolher outro tenant.

O [avaliador de binding](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/integrations/tenant_binding.py) verifica ciclo de vida, escopos e estado do tenant. `BOUND` é uma decisão de namespace: não substitui validação completa, recibo durável, identidade humana ou autorização de execução. A [ADR 0020](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0020-neutral-ingress-and-authenticated-tenant-binding.md) preserva explicitamente a distinção do legado; criar a nova fronteira não migra automaticamente o WhatsApp existente.

## Como sessão, dispositivo e condição de proprietário são conferidos?

O [serviço de sessão](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/client_session.py) exige dispositivo ativo com papel `CLIENT` e assinatura válida do desafio. O tenant solicitado precisa corresponder ao vínculo ativo; vários vínculos sem seleção exigem escolha explícita, e ausência de vínculo não produz tenant padrão. O bootstrap autenticado revalida sessão, dispositivo, vínculo, identidade correspondente e tenant ativo atuais.

O [resolvedor contextual do proprietário](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/context_owner_scope.py) acrescenta gates próprios, papel `OWNER`, binding canônico, finalidade e escopo persistido correspondente. Seu identificador de escopo é um localizador; conhecê-lo não concede acesso. Inscrever um escopo também não autoriza automaticamente suas fontes.

## O que evita misturar recibos, atores e histórico?

Na admissão neutra, idempotência e identidade do evento pertencem ao namespace de tenant e binding. A [prova de persistência](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-admission-proof-v0.md) documenta chaves estrangeiras compostas contra combinações incompatíveis de inbox, tenant, binding e credencial. Rotacionar credenciais preserva esse namespace.

O [contrato de transporte atualizado](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-transport-v0.md) já descreve receptor e dispatch canônico com gates separados, desabilitados por padrão. Portanto, as limitações históricas das provas isoladas não significam ausência atual desses componentes. Dispatch revalida tenant e binding; um ator de outro namespace não é adotado como identidade do evento. Projetar um evento canônico não autoriza efeito externo.

No histórico conversacional, [`_recent_agent_turns`](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/application/decision_pipeline.py) verifica a interação atual e filtra registros pelo mesmo tenant, contato e corte temporal. Esse controle tem alcance específico: os demais modelos de memória e suas permissões devem ser examinados nos [contratos contextuais](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/#context-models).

## Quais recusas podem ser conferidas nos testes?

| Fronteira | Evidência versionada | Asserção inspecionada |
| --- | --- | --- |
| HTTP interno | [Testes de ingresso](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_internal_ingress.py) | Omissão de tenant retorna 422; tenant desconhecido ou inativo retorna 403. |
| Binding neutro | [Matriz de binding](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_integration_tenant_binding.py) | Combinações incompatíveis não retornam contexto nem consultam tenant alheio; registry indisponível não produz sucesso. |
| Sessão | [Núcleo de sessão](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/client/test_client_session_core.py) e [integração PostgreSQL](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/integration/test_postgres_client_session.py) | Seleção indevida é recusada; revogar dispositivo ou membership bloqueia bootstrap com bearer ainda não expirado. |
| Admissão e dispatch | [Integração PostgreSQL](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/integration/test_postgres_integration_admission.py) | Tenants distintos recebem recibos distintos; FK rejeita inbox cruzada; tenant/binding desabilitado bloqueia projeção; ator de outro binding permanece não resolvido. |
| Histórico recente | [Testes de histórico](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_agent_conversation_history.py) | Conteúdo de outro contato ou tenant não aparece na seleção exercitada. |

## Até onde essa evidência permite concluir?

São arquivos e assertions inspecionados, sem execução nova nesta revisão documental. Resultados datados e procedimentos estão em [reprodução de autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#evidence-reproduction) e [[Matrizes de testes|Engenharia-Matrizes-de-testes]]. Fixtures e testes PostgreSQL delimitados não certificam todos os canais ou a instalação atual.

O contrato de tenant explícito mantém compatibilidade interna e não introduz segurança por linha no banco (RLS). Os controles selecionados não demonstram isolamento físico por cliente nem ausência universal de vazamentos. Para separar identificação, autorização e divulgação, continue em [[Modelo de confiança|Segurança-Modelo-de-confiança]] e [[Políticas de divulgação|Segurança-Políticas-de-divulgação]].

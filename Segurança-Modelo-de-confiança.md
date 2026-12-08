# Modelo de confiança

**Área:** [[Segurança|Segurança]]

**Escopo:** roteiro de consulta às fronteiras de segurança; revisão documental de 08/12/2026, baseada em `8405d43f2eb3d1590f33e0a17723a983e40a40c7`.

## O que significa confiar em uma solicitação?

Significa estabelecer qual evidência permite atravessar uma fronteira específica: quem solicita, em qual tenant, sobre qual recurso, para qual destinatário e enquanto qual permissão permanece válida. O [propósito fundador](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md) separa conhecer, consultar, divulgar, solicitar aprovação, executar e registrar resultados. Conhecimento, inferência e capacidade técnica não concedem autoridade.

O modelo pode propor trabalho estruturado. A [ADR 0012](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0012-policy-outside-model-authority.md) coloca a autorização fora dessa saída. Identidade, grants, consentimento e execução conservam verificações próprias, conforme [governança e autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/#authority-boundaries). Falhar de forma fechada é recusar a transição protegida quando sua evidência exigida falta ou diverge; não significa que toda falha possível foi eliminada.

## Quais ativos, entradas e adversários estão no modelo?

O [modelo público de ameaças](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/security/threat-model.md) considera eventos e identidades, isolamento de contatos e tenants, contexto persistente, políticas, aprovações, credenciais, outbox e evidências de entrega. Código, workflows, imagens e atestações também integram o escopo.

As entradas incluem webhooks, rotas administrativas, filas, navegação do navegador, callbacks de provedores e mudanças de dependências ou CI. Os adversários considerados incluem conteúdo hostil, contatos ou provedores comprometidos, dependências maliciosas, ambiente de build comprometido e operadores com permissões excessivas ou sujeitos a erro. Isso orienta perguntas de avaliação; não comprova a configuração de uma instalação específica.

## Que controles podem ser examinados diretamente?

| Cenário | Fronteira e controle | Evidência consultável | Limite da evidência |
| --- | --- | --- | --- |
| Conteúdo ou proposta tentando autorizar uma ação | O [avaliador de autoridade](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/attention_router/core/authority.py) separa disponibilidade, política e grant da decisão de exigir aprovação. | [Testes do demo](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_public_authority_demo.py) verificam sete decisões esperadas com entradas sintéticas. | Não testam resistência geral a prompt injection nem aprovação persistida real. |
| Uma integração declarar outro tenant ou conta | No ingresso neutro, a credencial identifica um binding mantido pelo servidor. | [Testes de binding](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_integration_tenant_binding.py) cruzam credenciais e identidades de integração e recusam divergências, revogação e expiração. | O registry desses testes é em memória; a decisão isolada não comprova TLS, admissão durável ou propriedade de uma conta real. |
| Uma página parecida assumir o lugar do WhatsApp | O [transporte](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/whatsapp-transport-local/src/transport.js) compara a origem produzida pelo parser URL com a origem confiável exata. | [Testes de página](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/whatsapp-transport-local/test/browser-page.test.js) recusam variantes adversariais de host, parâmetro, userinfo e protocolo. | Não estabelecem segurança da própria origem confiável nem de uma sessão real. |
| Repetir um envio cujo resultado ficou incerto | O caminho wwebjs separa ambiguidade e reconciliação da seleção automática para envio. | [Testes de outbox](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_wwebjs_outbound.py) simulam timeout, HTTP 503 e falha de commit após confirmação, verificando ausência de nova tentativa. | Provedor e falhas são simulados; não demonstram entrega física nem efeitos externos exatamente uma vez. |

As regras de origem estão registradas na [ADR 0018](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr/0018-origin-based-browser-trust.md). Os arquivos acima são cobertura inspecionável, não recibos de testes executados nesta revisão documental.

## Autenticar o ingresso já autoriza processamento ou efeitos?

Cada superfície tem contrato próprio. O [ingresso interno legado](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/explicit-tenant-runtime-v0.md) autentica o corpo por HMAC e exige tenant explícito e ativo, mas confia no principal interno para afirmá-lo. Esse segredo compartilhado não está vinculado individualmente a um tenant pelo contrato descrito.

O [ingresso neutro](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/integration-transport-v0.md) acrescenta binding entre credencial, ambiente, tenant, integração e conta. Sua admissão durável e seu dispatcher canônico possuem gates separados, desabilitados por padrão. Projetar evento e timeline não chama modelo, decisão, outbox ou provedor. Esse caminho não migra automaticamente o ingresso legado nem autoriza todas as famílias de mensagens do contrato.

Da mesma forma, alcançar um serviço pela rede não concede autoridade de aplicação: essa separação é explícita no [contrato de comunicação e posicionamento](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/architecture/container-communication-network-placement-v1.md). Consulte [[Isolamento de tenants|Segurança-Isolamento-de-tenants]] para acompanhar os escopos.

## Como contexto e aprovação se relacionam com a confiança?

Informação armazenada continua dependendo de identidade, proveniência, elegibilidade e autoridade atual. Captura e consulta não concedem permissão de divulgar; fontes corrigidas, expiradas ou revogadas exigem a revalidação aplicável. O capítulo de [consentimento e revogação](https://escossio.github.io/attention-router/pt-br/governance-authority/#consent-revocation) delimita esses controles, inclusive os limites transacionais e a impossibilidade de retirar bytes já divulgados. Continue em [[Políticas de divulgação|Segurança-Políticas-de-divulgação]].

Para efeitos, congelar um intent é inerte, aprovação vincula um escopo e a projeção documentada pode permanecer `BLOCKED`/`HELD`. Enfileiramento e confirmação externa são evidências diferentes. O capítulo de [aprovação e execução](https://escossio.github.io/attention-router/pt-br/governance-authority/#execution-approval) e [[ExecutionIntent e Outbox|Attention-Router-ExecutionIntent-e-Outbox]] explicam essas fronteiras sem pressupor uma autorização universal.

## O que permanece fora desta garantia?

O modelo público conserva riscos de erro de política, comprometimento de provedor ou credencial, entradas persistentes incorretas e novos adaptadores inseguros. Não estabelece certificação empresarial, detecção abrangente de abuso, identidade criptográfica de provedores ou correção garantida das respostas do modelo. A segurança de uma instalação depende também de sua configuração e operação observáveis.

Para avaliar uma afirmação, identifique contrato, revisão, teste selecionado, ambiente, resultado e limitação conforme a [metodologia de evidências](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/README.md). [[CI distribuído|Infraestrutura-CI-distribuído]] ajuda a interpretar checks e procedência dos resultados; sucesso de CI não concede autoridade funcional à Andy.

# Segurança

**Escopo:** navegação por fronteiras de confiança, identidade e informação; revisão documental de 08/12/2026.
**Base de consulta:** fontes versionadas em `8405d43f2eb3d1590f33e0a17723a983e40a40c7` e capítulos públicos aprovados.

Esta área organiza a investigação de quem pode fornecer uma informação, em qual contexto ela pode ser usada e qual consequência pode ser autorizada. A [declaração fundadora da Andy](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md) distingue conhecer, consultar, divulgar e executar. Os roteiros abaixo mostram onde verificar os contratos específicos dessas fronteiras.

## Comece pela pergunta

- **Que ameaças e dependências de confiança precisam ser consideradas?** [[Modelo de confiança|Segurança-Modelo-de-confiança]] relaciona fronteiras, controles existentes, evidências e riscos residuais.
- **Como uma identidade fica limitada ao tenant e ao recurso corretos?** [[Isolamento de tenants|Segurança-Isolamento-de-tenants]] distingue ingresso, credenciais de integração, sessões e seleção contextual.
- **Quando uma informação pode ser disponibilizada?** [[Políticas de divulgação|Segurança-Políticas-de-divulgação]] separa projeção para o agente, consentimento de fonte, divulgação e revogação.

## Como interpretar uma garantia de segurança?

Comece pela fronteira e pelo efeito que ela controla. Confira o contrato, a implementação, as verificações efetivas dos testes e o ambiente em que o resultado foi obtido. A [metodologia pública](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/README.md#evidence-and-independent-reproducibility) diferencia essas evidências de validação operacional e certificação independente. Os guias são referências de consulta; não constituem auditoria da instalação privada atual.

Para acompanhar efeitos e resultados, continue em [[ExecutionIntent e Outbox|Attention-Router-ExecutionIntent-e-Outbox]]. Para identificar o alcance dos testes, use [[Matrizes de testes|Engenharia-Matrizes-de-testes]].

## Outras páginas desta área

Os três destinos seguintes permanecem índices documentais iniciais, com consolidação técnica própria pendente:

- [[Identidade e consentimento|Segurança-Identidade-e-consentimento]]
- [[Guardrails|Segurança-Guardrails]]
- [[Auditoria|Segurança-Auditoria]]

## Fontes canônicas

- [Modelo público de ameaças](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/security/threat-model.md).
- [Governança e autoridade](https://escossio.github.io/attention-router/pt-br/governance-authority/) · [Inteligência contextual](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/).
- [Decisões arquiteturais na revisão de referência](https://github.com/escossio/attention-router/tree/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/adr).

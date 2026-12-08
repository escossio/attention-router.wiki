# Matriz de capacidades — snapshot de 18/10/2026

> **Registro histórico de 18/10/2026.** As linhas abaixo preservam o estado documental daquela consolidação. Não descrevem o estado atual do código ou da instalação e não constituem declaração de prontidão produtiva.

Para a síntese técnica revisada, consulte [[Inteligência contextual|Contexto-Inteligência-e-memória]], [[Governança e autoridade|Governança-Autoridade-e-controle]] e [[Observabilidade e rastreabilidade|Infraestrutura-OpenTelemetry]]. Esses capítulos identificam revisões, testes e limites de cada evidência. Os [registros de estado do projeto](https://github.com/escossio/attention-router/blob/main/STATUS.md) também devem ser lidos por data e escopo.

| Capacidade | Situação documentada | Limite da evidência | Fonte pública |
| --- | --- | --- | --- |
| Atendimento conversacional da Andy | Runtime de visitante direto recuperado, segundo auditoria operacional | Não comprova First Contact V1 ou áudio inaugural | [Arquitetura](https://github.com/escossio/attention-router/blob/main/docs/architecture.md) |
| First Contact V1 | Implementação textual candidata e testes sintéticos concluídos | **NO-GO de produção**; ainda sem certificação de entrega real | [Documentação de voz](https://github.com/escossio/attention-router/blob/main/docs/guides/voice.md) |
| Bootstrap WhatsApp | Contrato e implementação existentes | Ticket histórico não consumido; sem BootstrapRun confirmada no escopo auditado | [Contrato V2B](https://github.com/escossio/attention-router/blob/main/docs/architecture/personal-context-v2b-semantic-bootstrap.md) |
| Memória persistente | Componentes de armazenamento e extração identificados | Nenhuma promoção da seleção auditada foi comprovada | [ADR 0014](https://github.com/escossio/attention-router/blob/main/docs/adr/0014-recent-history-vs-persistent-memory.md) |
| Context Compiler | Implementação e testes isolados identificados | Valores/evidências persistentes não chegam ao Agent SDK produtivo no caminho auditado | [Visão cognitiva](https://github.com/escossio/attention-router/blob/main/docs/architecture/andy-cognitive-architecture-vision.md) |
| Identidade e personalidade | Instruções estáticas e comportamento existentes | Continuidade semântica de longo prazo no SDK não comprovada | [Visão cognitiva](https://github.com/escossio/attention-router/blob/main/docs/architecture/andy-cognitive-architecture-vision.md) |
| TTS | Serviço de síntese e pipeline de mídia existentes | Healthcheck não prova áudio inaugural entregue; visitante text-only-v1 | [Contrato de voz](https://github.com/escossio/attention-router/blob/main/docs/guides/voice.md) |
| MAESTRO | Runtime separado observado ativo na auditoria | Esta matriz não certifica todas as capacidades de orquestração | [Repositório](https://github.com/escossio/attention-router) |
| Observabilidade | Componentes de monitoramento e painéis existentes | Métrica interna de outbox não equivale a confirmação humana de entrega | [Documentação](https://github.com/escossio/attention-router/tree/main/docs) |

## Regras de leitura

1. **Concebido** não significa codificado; **codificado** não significa implantado; **implantado** não significa comprovado ponta a ponta.
2. As auditorias completas são evidências operacionais privadas, não documentos a serem copiados integralmente para uma Wiki pública.
3. Mudanças de versão, flags e contratos exigem nova verificação antes de promover uma capacidade a comprovada.
4. A documentação não concede autorização, consentimento ou privilégios de execução.

## Evolução registrada em 18/10/2026

- First Contact V1: implementação candidata isolada, certificação pré-produção em andamento na data da consolidação.
- Arquitetura cognitiva: auditorias de bootstrap, memória, proveniência e SDK concluídas documentalmente; implementação corretiva não iniciada nesta frente.

[Voltar à Home](Home)

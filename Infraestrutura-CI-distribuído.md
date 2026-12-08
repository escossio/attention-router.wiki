# CI distribuído

**Área:** [[Infraestrutura|Infraestrutura]] · **Referência técnica:** `8405d43f2eb3d1590f33e0a17723a983e40a40c7`.

Este roteiro explica onde localizar a autoridade dos checks, a seleção de testes e os resultados de uma revisão. Os resultados abaixo são registros datados consultados; esta consolidação documental não executou novamente as suítes. CI fornece evidência de engenharia delimitada. Não concede autoridade funcional à Andy nem demonstra entrega externa ou ativação operacional, conforme o [documento fundador](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md).

## Quem coordena e quem executa os testes?

O plano de controle recebe um SHA Git publicado e explícito, coordena seleção, despacho e recibos. A política reserva a ele inspeção, lint e diagnósticos curtos; regressões pesadas seguem para workers. Cada worker busca e verifica a revisão exata antes de criar um worktree descartável. O PostgreSQL do laboratório usa dados sintéticos e instância descartável. Ausência de capacidade não equivale a aprovação e não provoca execução pesada local silenciosa.

O [contrato do laboratório](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/ops/provisioning/distributed-ci-lab/README.md) descreve essas fronteiras. Inventário, endereçamento, disponibilidade e capacidade privada precisam de evidência operacional própria; não são estabelecidos por esta página.

## Quais checks têm qual responsabilidade?

| Check ou família | Responsabilidade documentada |
| --- | --- |
| `distributed-python` | Suíte Python completa do perfil padrão, que exclui a marca `postgres`; publicada pela App oficial de controle. |
| `distributed-postgres` | Suíte selecionada pela marca `postgres`, em PostgreSQL descartável e no SHA solicitado; publicada pela mesma App. |
| `python-tests` | Preflight público: lint, compilação, contratos gerados e validação do SDK Python. Não executa o pytest completo. |
| `transport-tests`, `docker-build`, `secret-scan` e CodeQL | Gates nativos independentes, com responsabilidades definidas nos workflows. |
| `distributed-transport` e `distributed-docker` | Checks paralelos de avaliação, ainda não substitutos dos gates nativos correspondentes. |

As fontes são o [workflow Public CI](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/.github/workflows/ci.yml), a [configuração do pytest](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/pyproject.toml), o [provisionamento da App](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/ops/provisioning/github-app-control-plane/README.md) e a [síntese de engenharia](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/engineering-evidence.md). A regra ativa do repositório vincula nomes e Apps autorizadas. Quantidade de workflows, nomes semelhantes ou vários indicadores verdes não substituem essa identidade.

## Quando um check bem-sucedido não significa teste aprovado?

A [política `ci-impact-v2`](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/ops/provisioning/github-app-control-plane/ci_impact_policy.py) classifica o diff exato com código confiável. Documentação não executável pode ficar fora de suítes; scripts sob `docs/` continuam sujeitos a execução. Alterações de CI, provisionamento ou política exigem todas as suítes. `README.md` exige Docker porque integra a imagem. Caminho desconhecido, metadados inválidos ou diff incompleto levam à seleção completa.

`NOT_APPLICABLE` registra uma decisão de não executar aquela suíte para aquele delta. Pode ter conclusão GitHub bem-sucedida, mas não é `PASS` de testes. Coleção PostgreSQL bem-sucedida também não prova execução: o protocolo exige recibo do SHA, seleção de node IDs correspondente, resultados para os itens selecionados e pelo menos um teste aprovado. Perfil incompatível bloqueia ou exige novo perfil; não reduz cobertura silenciosamente.

## O resultado do candidato vale automaticamente para o merge?

Não. O candidato e o commit integrado são objetos distintos. O [mecanismo `merged-main`](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/ops/provisioning/github-app-control-plane/README.md#certifying-the-main-merge-commit-for-promotion) verifica vínculo autenticado entre PR e merge, árvore certificada, ancestralidade, regras, Apps e checks do candidato antes de publicar recibos sobre o commit integrado.

A descrição pública da [PR 514, de 08/12/2026](https://github.com/escossio/attention-router/pull/514), registra um exemplo concreto:

| Alvo | Evidência registrada |
| --- | --- |
| Candidato `dceb95c5ae9b5b00434412b46c782d33d57a7148` | Python e PostgreSQL distribuídos: `NOT_APPLICABLE`, sem testes executados; Docker executado e aprovado. |
| Merge `8405d43f2eb3d1590f33e0a17723a983e40a40c7` | PostgreSQL: **843/843 PASS**, 92 arquivos, check [147797264923](https://github.com/escossio/attention-router/runs/147797264923). Python: **PASS**, check [147803427721](https://github.com/escossio/attention-router/runs/147803427721). |

O mesmo registro informa oito checks obrigatórios bem-sucedidos no merge, vinculados às Apps `15368` e `4982054`. Esses dados são evidência histórica atribuída à PR; não são nova execução, inventário atual ou garantia para commits posteriores.

## O benchmark demonstra a velocidade e a alocação atuais?

O [benchmark de 19/09/2026](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/ops/provisioning/distributed-ci-lab/README.md#measured-benchmark), no commit `733386337cdad9a92e5950c39df3c75d0f487463`, usou **403 testes em 41 arquivos e três workers heterogêneos**. Comparou 286 segundos iniciais com 99 segundos de execução distribuída nos workers e aproximadamente 103 segundos de ponta a ponta. A redução de aproximadamente 64% usa o tempo de ponta a ponta.

Esse desenho histórico não descreve a seleção PostgreSQL do contrato de referência: ela fixa um único worker designado, com espera limitada e bloqueio se indisponível, sem fallback silencioso. O benchmark não estabelece desempenho da suíte de 843 testes nem capacidade disponível hoje.

## Como auditar uma alegação de aprovação?

Identifique SHA, PR, seleção, nome e App do check; leia a conclusão e o recibo, distinguindo execução de dispensa explícita. Compare candidato e merge, ambiente, contagem, falhas e limites. Para transformar isso em perguntas por domínio, use [[Matrizes de testes|Engenharia-Matrizes-de-testes]]. O capítulo publicado de [observabilidade e rastreabilidade](https://escossio.github.io/attention-router/pt-br/observability-traceability/) explica por que logs, traces, decisões e provas de efeito têm significados diferentes.

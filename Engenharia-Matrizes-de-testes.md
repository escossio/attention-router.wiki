# Matrizes de testes

**Área:** [[Engenharia|Engenharia]] · **Referência de consulta:** `8405d43f2eb3d1590f33e0a17723a983e40a40c7`.

Esta matriz conecta perguntas aos testes, procedimentos e limites que permitem avaliar uma alegação sobre a Andy. As contagens históricas preservam as revisões registradas em suas fontes; não foram reexecutadas nesta consolidação. A [metodologia editorial](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/README.md) trata documentação, implementação, teste, integração, demonstração e validação operacional como dimensões distintas. Uma coluna aprovada não preenche automaticamente as demais.

## Qual evidência responde à minha pergunta?

| Pergunta | Teste ou procedimento | Escopo | Resultado registrado e limite |
| --- | --- | --- | --- |
| O avaliador distingue indisponibilidade, recusa, aprovação e permissão? | [Demo público e comandos](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/authority-demo.md); [testes do demo](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_public_authority_demo.py). | Avaliador real com entradas sintéticas; sete cenários. | Contrato contém decisões esperadas e assertions; não reexecutado nesta página. Não consulta grants persistidos nem entrega efeitos. |
| Identidade, tenant e autoridade de domínio têm recusas verificáveis? | Seleção e ambiente em [governança e autoridade](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/governance-authority/pt-BR.md). | Cinco arquivos: demo, sessão, autorização de intent, autoridade de produção e binding neutro. | **139 PASS em 08/12/2026**, fonte `906e29a…`; entradas sintéticas e registry em memória. Não prova aprovação autenticada real ou autorização PostgreSQL persistida. |
| Fingerprint e congelamento de um intent autorizam execução? | [Testes de ExecutionIntent](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/test_execution_intent.py). | Determinismo, mudanças materiais, congelamento e aposentadoria inertes. | Assertions disponíveis; sem nova execução nesta consolidação. Nenhum desses estados constitui prova de entrega ou concessão de autoridade. |
| Rollback, disputa de locks e recuperação de claims são testáveis? | [Núcleo PostgreSQL](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/integration/test_postgres_core.py) e [transações contextuais](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/tests/integration/test_postgres_context_transactions.py), pelo harness descartável. | Concorrência e transações reais no banco de teste, incluindo rollback e recuperação. | Procedimentos versionados; não reexecutados nesta revisão documental. SQLite não reproduz essas propriedades PostgreSQL; a matriz não atribui um resultado isolado novo a esses arquivos. |
| Contexto preserva distinções entre evidência, hipótese e prontidão? | Seleção em [inteligência contextual](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/contextual-intelligence/pt-BR.md). | Seis arquivos de contratos determinísticos com fixtures sintéticas. | **55 PASS em 08/12/2026**, fonte `906e29a…`. Não mede compreensão geral, qualidade de recuperação em produção ou conclusão dos gates operacionais. |
| Instrumentação preserva identidades e limites de observação? | Seleção em [observabilidade e rastreabilidade](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/public/knowledge/observability-traceability/pt-BR.md). | Seis arquivos de tracing, desempenho contextual e projeções de grafo. | **172 PASS em 08/12/2026**, fonte `906e29a…`. Exercita contratos delimitados, sem estabelecer conectividade ou topologia em operação. |
| As suítes distribuídas executaram sobre o merge de referência? | [Registro público da PR 514](https://github.com/escossio/attention-router/pull/514). | Commit integrado `8405d43…`, com recibos separados de Python e PostgreSQL. | **843/843 PostgreSQL PASS**, 92 arquivos, check [147797264923](https://github.com/escossio/attention-router/runs/147797264923); **Python PASS**, check [147803427721](https://github.com/escossio/attention-router/runs/147803427721), em 08/12/2026. Evidência agregada, sem certificação de cada capacidade operacional. |

Nas três seleções editoriais acima, `906e29a…` significa `906e29a3453af821652b512ac10e518cfa25d8f9`. Os links de consulta apontam para documentos preservados em `8405d43…`; isso não muda a revisão em que seus resultados foram medidos. Os capítulos publicados de [governança](https://escossio.github.io/attention-router/pt-br/governance-authority/), [contexto](https://escossio.github.io/attention-router/pt-br/contextual-intelligence/), [observabilidade](https://escossio.github.io/attention-router/pt-br/observability-traceability/) e [persistência](https://escossio.github.io/attention-router/pt-br/persistence-state/) oferecem os respectivos procedimentos e aprofundamentos.

## Qual demonstração pequena permite começar pela autoridade?

Após preparar o ambiente local descrito no [README](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/README.md), o procedimento público é:

```sh
python -m examples.public_authority_demo
python -m pytest -q tests/test_public_authority_demo.py
```

São comandos documentados, não executados nesta rodada. Os sete cenários esperados cobrem capacidade declarada ainda indisponível, rejeição por política, grant ausente, escrita externa exigindo aprovação, leitura sujeita a revisão, leitura permitida e capacidade revogada. Eles chamam `evaluate_effective_authority` de verdade, mas fornecem contexto e flags de política/grant sintéticos. Não usam agente, LLM, provedor, banco ou canal real. `ALLOW` é uma decisão do avaliador, não um token executável. O [demo ilustrado](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/demo.md) tem finalidade narrativa diferente.

## Como escolher o ambiente e interpretar um resultado?

O [perfil padrão de pytest](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/pyproject.toml) exclui `postgres`. Para propriedades específicas desse banco, consulte o [harness PostgreSQL](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/scripts/postgres_test_harness.sh) e a política de [[CI distribuído|Infraestrutura-CI-distribuído]]: regressões pesadas exigem revisão exata e ambiente descartável autorizado. Não se obtém prova equivalente trocando o banco ou alterando silenciosamente a seleção.

Ao registrar uma reprodução, preserve SHA completo, data, ambiente e dependências, arquivos e seleção, fixtures, comando, critério de aceite, resultados e limitações. Registre falhas, dispensas e recusas esperadas. Uma coleta bem-sucedida não é execução; `NOT_APPLICABLE` não é teste aprovado. Resultado agregado também não demonstra que um cenário específico foi selecionado sem o respectivo manifesto ou recibo.

## O que continua exigindo evidência própria?

Entrega externa, autorização persistida, recuperação de desastre, consentimento vigente, efeitos de revogação e qualidade contextual em uso real precisam dos contratos e recibos adequados a cada fronteira. A [declaração fundadora](https://github.com/escossio/attention-router/blob/8405d43f2eb3d1590f33e0a17723a983e40a40c7/docs/vision/ANDY-PROPOSITO-E-PRINCIPIOS.md) define a finalidade semântica da Andy; contagens de testes não comprovam essa finalidade inteira. Esta matriz facilita encontrar evidências e lacunas sem promover visão, simulação ou sucesso de CI a garantia operacional universal.

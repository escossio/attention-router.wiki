# Infraestrutura

**Escopo:** navegação temática; maturidade técnica depende das evidências de cada capacidade.

## Conteúdo

- [[Arquitetura lógica|Infraestrutura-Arquitetura-lógica]]
- [[Containers e ambientes|Infraestrutura-Containers-e-ambientes]]
- [[CI distribuído|Infraestrutura-CI-distribuído]]
- [[Persistência e gestão de estado|Infraestrutura-PostgreSQL]]
- [[Redes e comunicação|Infraestrutura-Redes-e-comunicação]]
- [[OpenTelemetry|Infraestrutura-OpenTelemetry]]
- [[Monitoramento ROC|Infraestrutura-Monitoramento-ROC]]

## Fontes canônicas

- [Documentação oficial](https://github.com/escossio/attention-router/tree/main/docs)

## Seção publicada: redes e comunicação

[[Redes e comunicação|Infraestrutura-Redes-e-comunicação]] contém a projeção rastreável do artigo aprovado. Versões públicas: [Português](https://escossio.github.io/attention-router/pt-br/network/) · [English](https://escossio.github.io/attention-router/network/) · [Sitemap](https://escossio.github.io/attention-router/sitemap.xml). Os demais domínios conservam seus próprios estados de maturidade.

## Seção publicada: arquitetura lógica e ambientes de execução

[[Arquitetura lógica e ambientes de execução|Infraestrutura-Arquitetura-lógica]] contém a projeção do segundo artigo aprovado. Versões públicas: [Português](https://escossio.github.io/attention-router/pt-br/execution-environments/) · [English](https://escossio.github.io/attention-router/execution-environments/). O levantamento físico e de capacidade computacional permanece pendente; a publicação não certifica segregação completa de ambientes produtivos.

## Seção publicada: containerização e isolamento de componentes

[[Containerização e isolamento de componentes|Infraestrutura-Containers-e-ambientes]] contém a projeção do terceiro artigo aprovado. Versões públicas: [Português](https://escossio.github.io/attention-router/pt-br/container-isolation/) · [English](https://escossio.github.io/attention-router/container-isolation/). Os contratos selecionados e os ensaios datados não comprovam isolamento integral da infraestrutura produtiva. O [gate global de containerização #320](https://github.com/escossio/attention-router/issues/320) permanece distinto da publicação editorial.

## Seção publicada: persistência e gestão de estado

[[Persistência e gestão de estado|Infraestrutura-PostgreSQL]] contém a projeção do quinto artigo aprovado. Versões públicas: [Português](https://escossio.github.io/attention-router/pt-br/persistence-state/) · [English](https://escossio.github.io/attention-router/persistence-state/). A evidência de persistência não equivale a recuperação operacional completa; o gate integrado permanece NO_GO.

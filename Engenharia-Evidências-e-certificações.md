# Evidências e certificações

**Área:** [[Engenharia|Engenharia]]
**Estado:** metodologia editorial publicada; cinco domínios técnicos disponíveis. A consolidação das evidências dos demais domínios permanece em andamento.

Esta página organiza referências e não certifica, por si só, implantação ou funcionamento de capacidades.

## Referências iniciais

- [Fonte versionada](https://github.com/escossio/attention-router/tree/main/docs/adr)
- [Fonte versionada](https://github.com/escossio/attention-router/tree/main/docs)

## Evolução

Decisões, contratos e evidências verificáveis serão incorporados após revisão.

## Metodologia versionada

A [política editorial de evidências e reprodução independente](https://github.com/escossio/attention-router/blob/0bfd54cdaaa2ed2db90175ec8ec2c3c54ad98028/docs/public/knowledge/README.md) define a classificação por capacidade, a rastreabilidade e os limites de divulgação. O primeiro domínio aplicado é [[Redes e comunicação|Infraestrutura-Redes-e-comunicação]], disponível em [Português](https://escossio.github.io/attention-router/pt-br/network/) · [English](https://escossio.github.io/attention-router/network/) · [Sitemap](https://escossio.github.io/attention-router/sitemap.xml).

A validação operacional controlada e os ensaios executáveis são evidências de primeira parte. Avaliação independente e certificação acreditada são etapas distintas e não são alegadas pela publicação.

O segundo domínio, [[Arquitetura lógica e ambientes de execução|Infraestrutura-Arquitetura-lógica]] ([Português](https://escossio.github.io/attention-router/pt-br/execution-environments/) · [English](https://escossio.github.io/attention-router/execution-environments/)), registra 28 testes de contratos arquiteturais executados em checkout limpo. Essa evidência é distinta de uma prova de segregação completa da stack em produção. Consulte o artigo e os testes versionados para reproduzir o ensaio.

O terceiro domínio, [[Containerização e isolamento de componentes|Infraestrutura-Containers-e-ambientes]] ([Português](https://escossio.github.io/attention-router/pt-br/container-isolation/) · [English](https://escossio.github.io/attention-router/container-isolation/)), registra 12 testes adicionais de contratos de isolamento em checkout limpo. São verificações de manifestos, fontes, recursos estáticos e predicado de rotas do Dozzle, sem iniciar containers produtivos. Não constituem prova de isolamento integral imposto pelo kernel nem certificação externa.

O quarto domínio, [[Comunicação entre motores e contratos|Attention-Router-Contratos-e-APIs]] ([Português](https://escossio.github.io/attention-router/pt-br/engine-communication/) · [English](https://escossio.github.io/attention-router/engine-communication/)), registra 151 testes Python e 64 testes JavaScript, com corpus compartilhado de 63 mensagens sintéticas. Os ensaios verificam normalização, conformidade, adaptadores e autorização humana. Não representam 215 cenários independentes de ponta a ponta, nem prova de entrega externa ou ativação operacional.

O quinto domínio, [[Persistência e gestão de estado|Infraestrutura-PostgreSQL]] ([Português](https://escossio.github.io/attention-router/pt-br/persistence-state/) · [English](https://escossio.github.io/attention-router/persistence-state/)), registra 41 testes dirigidos de armazenamento, época durável, hipóteses e ExecutionIntent em checkout limpo e fixtures sintéticas. Distingue esses ensaios da evidência PostgreSQL de SHA exato e dos recibos históricos parciais de backup/restauração. Não comprova durabilidade sob perda de energia, recuperação integrada ou certificação independente.

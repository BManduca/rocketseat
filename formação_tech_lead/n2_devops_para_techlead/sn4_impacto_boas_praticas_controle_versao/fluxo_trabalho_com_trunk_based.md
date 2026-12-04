# Fluxo de trabalho com Trunk Based

## O que é Trunk Based Development (TBD)?

- Modelo onde todos trabalham com foco em integração contínua.
- O desenvolvimento gira em torno da branch principal (main ou trunk).
- Feature branches são permitidas, mas devem ser curtas e de vida útil mínima.
- Evita branches longas, isoladas e fora de sincronia.

## Como funciona na prática?

- Devs criam branches de apoio para features ou correções rápidas.
- Branches são integradas à main no mesmo dia ou em poucos dias.
- Uso de feature toggles para controlar visibilidade em produção.
- Revisão de código rápida via Pull Request ou pair programming.
- O código nunca fica "longe demais" da branch principal.

## Benefícios do Trunk Based

- Reduz conflitos de merge e retrabalho.
- Integração e feedback contínuos.
- Permite entregas frequentes e seguras.
- Facilita rollback e controle de versões.
- Estimula colaboração e ownership compartilhado.
  - Todo mundo será dono e será responsável por tudo.

## Requisitos para adotar o modelo

- Pipeline CI robusto, com testes, build e validações automáticas.
- Alto grau de automação no processo de entrega.
- Cultura de commits pequenos e frequentes.
- Boa cobertura de testes para confiar nas integrações constantes.
- Comunicação fluida enre devs, QA, DevOps e liderança técnica.

## O papel do DevOps no Trunk Based

- Criar uma esteira que valide cada push ou PR de forma rápida.
- Automatizar deploys frequentes com segurança.
- Ajudar o time a aplicar feature toggles com controle.
- Monitorar tempo de vida das branches e puxar alertas quando necessário.
- Propor melhorias constantes no fluxo de integração.

## O papel do Tech Lead no Trunk Based

- Garantir que o time esteja comprometido com integração contínua.
- Refornçar a disciplina em PRs pequenos, objetivos e com revisão rápida.
- Evitar acúmulo de código em branches longas.
- Promover entregas incrementais com foco em valor contínuo.
- Ser exemplo no uso enxuto das branches e comunicação com o time.

## Quando usar o Trunk Based

- Times com boa automação e maturidade em CI/CD.
- Projetos com foco em releases rápidos e frequentes.
- Ambientes com squads múltiplos e necessidade de sincronia constante.
- Quando a priorização é agilidade com segurança.

## Resumo

- Trunk Based é o fluxo mais alinhado ao DevOps moderno.
- Na prática, permite branches curtas, mas com integração diária.
- Reduz atritos e acelera entregas com qualidade.
- Próxima aula: Pull Request e revisão de código como parte da cultura e excelência.

## O Diagrama da Trunk Based

![Trunk Based Diagram](./assets/trunk-based-model.png)

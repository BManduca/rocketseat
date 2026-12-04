# Fluxo de trabalho com Git Flow

## O que é o Git Flow?

- Modelo de branching criado para organizar o desenvolvimento de software.
- Popularizado por Vincent Driessen em 2010.
- Traz uma estrutura clara e separada para cada etapa do ciclo de vida do software.
- Bastante usado em times com ciclos de release mais longos e controle mais rígido.

## Principais branches do GIt Flow

- main: Representa o código em produção.
- develop: Branch de desenvolvimento principal.
- feature/\*: usada para novas funcionalidades
- release/\*: preparação para lançamento.
- hotfix/\*: correções rápidas em produção.

## Vantagens do Git Flow

- Estrutura clara e oganizada para times iniciantes.
- Permite desenvolvimento paralelo com mais controle.
- Facilita auditoria e rastreabilidade em ambientes regulados.
- Ideal para projetos com poucos deploys e muitas validações manuais.

## Limitações e desafios do Git Flow

- Branches longas aumentam o risco de conflitos.
- Integração atrasada leva a bugs difíceis de rastrear.
- Dificulta a aplicação de CI/CD contínua e fluída.
- Overhead desnecessário em times maduros ou projetos ágeis.
- Exige sincronização constante entre branches para evitar divergência.
  - Um ponto importante, controlar essa sincronização é um cenário difícil.

## O papel do DevOps no Git Flow

- Automatizar merges e deploys entre as branches com CI/CD.
- Garantir que testes sejam executados em todas as etapas do fluxo.
- Apoiar na padronização de nomes, ciclos e PRs.
- Monitorar se o modelo está ajudando ou travando a entrega.
- Propor mudanças quando o fluxo não estiver mais atendendo.

## O papel do Tech Lead

- Definir quando o Git Flow é apropriado para o time.
- Evitar acúmulo de branches ou code freeze desnecessário.
- Promover boas práticas de commit, rebase e merge.
- Conduzir o time para modelos mais simples **quando possível**.

## Quando evitar o Git Flow

- Times pequenos com entrega contínua.
- Projetos com deploys frequentes ou automáticos.
- Ambientes com alta automação e foco em agilidade.
- Quando o ciclo de feedback precisa ser rápido.

## Resumo

- Git Flow trouxe organização e controle no passado.
- Ainda útil em contextos específicos, mas não é a melhor opção para todos.
- DevOps e Tech Leads devem revisar esse modelo com frequência.

## O diagrama do Git Flow

![Git Flow Diagram](./assets/git-flow-model.png)

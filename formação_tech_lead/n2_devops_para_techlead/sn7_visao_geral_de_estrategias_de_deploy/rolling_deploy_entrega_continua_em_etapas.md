# Rolling Deploy: Entrega Contínua em Etapas

## O que é o Rolling Deploy?

- Substitui instâncias da aplicação de forma gradual.
- Atualiza uma parte do sistema por vez, mantendo o serviço ativo.
- Exemplo: 1 pod por vez no Kubernetes é atualizado.
- Permite deploy sem downtime perceptível.
  - Porque em vez de eu "matar" tudo, o que eu faço?
  - Eu aguardo, primeiro eu garantir que está tudo ok.
- É muito usado em clusters e containers.

  ![Rolling Deploy](./assets/fluxo_rolling_deploy.png)

## Vantagens e quando usar

- Reduz risco ao espalhar o impacto da mudança.
- Funcionam bem com aplicações stateless e replicáveis.
  - Funções que no caso, podem ter mais de uma réplica.
- Permite monitorar métricas durante o processo.
- Combina bem com automações de CI/CD.
- Ideal para serviços internos ou APIs escaláveis.

## Cuidados e limitações

- Se a nova versão quebrar algo, metade do sistema já foi afetada.
- Rollback pode ser demorado se não for automatizado.
  - Existem estratégias para fazer esse rollback automatizado.
  - Próprio kubernetes consegue fazer isso, como por exemplo voltar o deploy para uma determinada revision(versão do replicaset).
- Pode gerar inconsistência se há dependências entre versões.
- Sessões e estados precisam ser bem tratados.
  - Sessões não fiquem diretamente na aplicação, é preciso que elas fiquem em um DB ou Redis, algo nesse sentido.
- Exige atenção a compatibilidade entre versões.

## Resumo

- Rolling é uma boa opção para entrega contínua controlada.
- Reduz o risco sem exigir estrutura complexa.
- Deve ser usado com monitoramento atento.
- Nem sempre é ideal para sistemas com mudanças radicais.
- Um bom plano de rollback é essencial.

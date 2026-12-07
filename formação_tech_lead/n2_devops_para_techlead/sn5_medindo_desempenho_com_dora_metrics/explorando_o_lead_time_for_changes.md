# Explorando o Lead Time for Changes

- Uma das métricas mais difíceis de estar mensurando ou medindo.
- Por que é muito díficil você ter um padrão, pois, cada empresa trabalha com um formato de branch diferente, trabalha com uma estrutura de branch diferente, trabalha com uma maneira de mapear as suas releases diferente.

## O que é o Lead Time for Changes?

- Mede o tempo entre o commit de uma mudança e sua entrada em produção.
- Mostra o quão rápido uma ideia sai do código e chega ao usuário.
- Reflete a eficiência do fluxo de desenvolvimento até o deploy.

## Como calcular?

- Lead Time = Data do Deploy - data do primeiro commit da release.
- Exemplo:
  - Commit feito em 10/03.
  - Deploy em produção em 15/03.
  - Lead Time = 5 dias.
- Obs.:
  - Após obter o lead time de cada release
  - Faça a média com base em todos os deploys realizados em um determinado período.

## Níveis de performance segundo o DORA

| Nível de perfomance | Lead time for changes (média) |
| :------------------ | :---------------------------- |
| Elite               | Menos de 1 dia                |
| Alta                | Entre 1 dia e 1 semana        |
| Média               | Entre 1 semana e 1 mês        |
| Baixa               | Mais de 1 mês                 |

## Benefícios de medir essa métrica

- Avalia a velocidade de entrega de valor.
- Ajuda a identificar gargalos no ciclo de desenvolvimento.
- Facilita a visualização de melhorias no fluxo de trabalho.
- Apois decisões sobre automatizações e processos.

## Dicas para melhorar

- Reduzir o tempo de PR (pull request) e revisão de código.
- Automatize testes e integrações.
- Implemente CI/CD de ponta a ponta.
- Trabalhe as funcionalidades em entregas menores.
- Elimine as etapas manuais desnecessárias no pipeline.

## Conclusão

- Lead Time for Changes mostra a agilidade do time em transformar código em valor.
- É uma das métricas mais importantes para time que querem escalar entregas.
- Melhorias nessa métrica significa mais eficiência, menos espera e feedback mais rápido.

# Fluxo Métrica - Lead Time for Changes

![Lead Time for Changes](./assets/fluxo_metrica_lead_time_for_changes.png)

# Explorando o Change Failure Rate

## O que é o Change Failure Rate (CFR)

- Mede a porcentagem de deploys que causam falhas em produção.
- Indica a qualidade das mudanças entregues e a estabilidade pós-deploy.
- Quanto menor o valor, maior a confiabilidade do processo de entrega.

## Qual status de deploys deve ser considerado?

- Geralmente quando rodamos um pipeline de CD temos 3 status:
  - **sucesso**
  - **falha**
  - **cancelado**
- Deploys que foram cancelados não entram na soma de total de deploys.
- Então entende-se:
  - Total de deploys com falhas: Total de deploys que o status final é **falha**.
  - Total de deploys = Total de deploys com sucesso + Total de deploys com falha.

## Como calcular?

- Change Failure Rate (%) = (Qtd de deploy com falha / (Total de deploy = sucesso + falha)) \* 100
- Exemplo:
  - 30 deploys no mês
  - 6 causaram falha
  - CFR = (6/30) \* 100 = 20%

## O que é considerada uma falha além do status

- Bugs em produção.
- Rollbacks.
- Hotfixes de urgência.
- Incidentes causados diretamente após o deploy.

## Nível de performance segundo o DORA

| Nível de performance | Change Failure Rate (%) |
| :------------------- | :---------------------- |
| Elite                | 0% a 15%                |
| Alta                 | 0% a 15%                |
| Média                | 16% a 30%               |
| Baixa                | Acima de 30%            |

## Benefícios de medir essa métrica

- Identifica riscos na qualidade das entregas.
- Promove a cultura de entrega com segurança.
- Ajuda a equilibrar agilidade com estabilidade.
- Melhora a confiança no processo de deploy.

## Dicas para melhorar

- Invista em testes automatizados (unitários, integração e e2e).
- Faça revisões de código consistentes (code review).
- Implemente deploys pequenos e frequentes.
- Monitore produção ativamente (observabilidade).
- Use feature flags e estratégias de rollback rápido.
  - Para que consiga reestabelecer esse sistema, quando algum incidente é causado.
  - Isso ajuda na métrica do MTTR.

## Conclusão

- Change Failure Rate mede a estabilidade das mudanças.
- Alta taxa sinaliza falhas no processo de desenvolvimento ou testes.
- Métrica essencial para times que querem entregar rápido com segurança.
-

# Explorando o Deployment Frequency

## O que é o Deployment Frequency?

- Ele mede como que frequência o time entrega código em produção (ou ambientes equivalentes).
- Reflete a cadência de entrega de valor ao usuário final.

## O que é considerado um deploy?

- Todo deploy em produção que inclui:
  - Releases de código.
  - Novas funcionalidades.
  - Correção de bugs.
- Geralmente os deploys tem relação a versão da imagem Docker ou versão do Artefato.
- Qualquer deploy que utilize uma **VERSÃO** que já foi deployada antes **NÃO SERÁ CONSIDERADO**.
  - Geralmente esses deploys tem apenas mudanças de infraestrutura como variável de ambiente, apontamento de secrets e outros.
- Não precisa ser um deploy grande ou complexo.

## Exemplo Fluxo Deployment Frequency

![Fluxo Deployment Frequency](./assets/fluxo_deployment_frequency.png)

## Exemplo Fluxo Engine Dora Metrics

![Fluxo tabela DORA Metrics](./assets/fluxo_deploys_dora_metrics.png)

## Como calcular o Deployment Frequency?

- Fórmula simples: Números de deploys em produção / Período de tempo
- A medição pode ser diária, semanal ou mensal, dependendo do contexto do time.

## Benefícios de medir essa métrica

- Avalia a agilidade do time.
- Ajuda a detectar gargalos no pipeline de entrega.
- Incentiva práticas como:
  - Entregar pequenas e frequentes.
  - Interação contínua.
  - Automação de deploy.

## Níveis de performance segundo o DORA

| Nível de performance | Frequência de Deploy             | Resultado   |
| :------------------- | :------------------------------- | :---------- |
| **Elite**            | Várias vezes ao dia              | > 1.0       |
| **Alta**             | Entre 1x por dia e 1x por semana | 0.14 a 1.0  |
| **Média**            | Entre 1x por semana e 1x por mês | 0.03 a 0.14 |
| **Baixa**            | Menos de 1x por mês              | < 0.03      |

## Exemplo ilustrativo de cálculo

Considerando um cenário com **9 deploys** realizados em um período de **150 dias**:

| Variável                   | Valor   | Fórmula / Descrição                                                                           |
| :------------------------- | :------ | :-------------------------------------------------------------------------------------------- |
| `total_deploy`             | `9`     | Quantidade total de deploys válidos em produção no período                                    |
| `periodo`                  | `150`   | Período analisado (em dias)                                                                   |
| `deploy_frequency`         | `0,06`  | `total_deploy / periodo` (`9 / 150` = 0,06 deploys por dia)                                   |
| `media_aproximada_por_dia` | `16,67` | `periodo / total_deploy` ou `1 / deploy_frequency` (`150 / 9` ≈ 1 novo deploy a cada 17 dias) |

- **Interpretação:** Com `deploy_frequency` de **0,06**, o time realiza em média **1 deploy a cada ~17 dias**, enquadrando-se no nível **Média** (`0.03 a 0.14`) da tabela DORA acima.

## Dicas práticas para melhorar

- Automatizar seus pipelines (CI/CD).
- Reduz o tamanho das mudanças.
- Implemente feature toogle para liberar código com segurança.
- Estimule entregas incrementais.

## Conclusão

- Deployment Frequency mostra o ritmo de entrega do seu time.
- Frequência alta com qualidade é sinal de maturidade DevOps.
- Métrica simples, mas poderosa para impulsionar melhoria contínua.

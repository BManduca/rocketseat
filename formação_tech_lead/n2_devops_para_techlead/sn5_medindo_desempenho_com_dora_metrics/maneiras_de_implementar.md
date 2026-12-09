# Maneiras de implementar

## Rastreamentos

- As métricas são calculadas com base em 2 tipos de eventos mais conhecidos:
  - Rastreamento de deploys
  - Rastreamento de incidentes.
  - Rastreamento de commits(desenvolvido pelo professor durante um projeto)

## Rastreamento de deploys

- Contribui para três principais métricas do DORA:
  - Deployment Frequency.
  - Change Failure Rate.
  - Lead Time for Changes.

## Estratégias de rastreamento de Deploy

- PR (Pull Request)/MR (Merge Request) Merge.
- Workflow/Job.
- CI/CD Pipelines.
- Releases/Tags.
- Custom API.

## PR/MR Merge

- Quando o fluxo de deploy não possui suporte nativo a algum mecanismo de rastreamento, podemos utilizar PR/MR Merge para criar integração personalizadas. Esse método permite rastrear implantações de qualquer sistema que possa fazer chamadas de API.

  ![PR/MR Merge](./assets/fluxo_pr_mr_merge.png)

## Worflow/Job

- Rastreia os deploys monitorando a execução dos Workflow/Job no pipeline. Permite capturar todas as execuções de Workflows. O status do deploy é definido com base na conclusão do Deploy.
- Tem como premissa, mapear e entender qual a estrutura de branch utilizada e também o padrão de nomenclatura dos Workflows.
- Utiliza **regex para filtrar apenas os Workflow relacionados a Deploy**, por esse motivo a importância de se ter um padrão de nomenclatura de Workflows.
- O ambiente de deploy pode ser determinado com base na branch e/ou no nome do workflow.
- Se a branch main for apenas produção, sabemos que é um deploy de produção.
- Se as branchs utilizam padrão de Branch for Release a nomeclatura do Workflow é essencial para definir qual ambiente está sendo efetuado o deploy.
- Essa abordagem pode ser utilizada em qualquer ferramenta de pipeline CI/CD que permite buscar a execução dos jobs de Deploy.
  - Vantagem é que podemos buscar/puxar dados históricos.
  - O cálculo não começa acontecer no momento em que ativo o processo e sim, apartir do momento que eu começo a puxar as informações.
  - No caso do GitHub é importante identificar o uso do Deployment no contexto do GitHub, em diversas organizações isso não é utilizado.
  - [REST API endpoints for deployments](https://docs.github.com/en/rest/deployments/deployments?apiVersion=2022-11-28)

  ![Worflow/Job](./assets/fluxo_workflow_job.png)

## CI/CD Pipelines

- Pipelines CI/CD fornecem uma maneira simples de rastrear informações.
- Após o processo de CI ou CD basta enviar um evento para alguma ferramenta externa.
  - Webhook.
  - Serviço de armazenamento (Ex.: S3)
  - Insert em um banco de daddos.

  ![Fluxo CI/CD Pipelines](./assets/fluxo_ci_cd_pipelines.jpeg)

## Releases/Tags

- Podemos rastrear os deploys através do mapeamento de releases e tags de repositórios.
- Basta consultar a API do seu serviço de repositórios remoto do Git.
  - GitHub, GitLab CI, Azure DevOps e etc.

## Custom API

- Se a ferramenta que você utiliza para CI/CD não tem suporte nativo a integrações.
- Utilize chamadas a API (Webhooks) durante o seu fluxo de trabalho.
- Desta forma qualquer sistema/ferramenta consegue rastrear os eventos.

  ![Fluxo Custom API](./assets/fluxo_custom_api.jpeg)

## Rastreamento de incidentes.

- Contribui para duas principais métricas do Dora:
  - Change Failure Rate.
  - Lead Time for Changes.

## Estratégia de reastreamento de incidentes

- Integração entre o seu sistema de incidentes e o seu sistema do Dora Metrics.
- Importante ter uma maneira de relacionar o incidente com uma aplicação e a release que causou o incidente.

## Materiais de Referência

- Google Cloud
- [Datadog](https://docs.datadoghq.com/dora_metrics)
- [Dynatrace](https://github.com/dynatrace-perfclinics/dynatrace-getting-started/blob/main/how-to-diagnostics/how-to-analyze-dora.md)
- [port.io](https://docs.port.io/guides/all/setup-dora-metrics/)
- [GitLab](https://docs.gitlab.com/user/analytics/dora_metrics/)

## Tracking Commits com base em releases

- É a técnica de usar versões publicadas (representadas por tags no Git, como **v1.0.0** e **v1.1.0**) como pontos de corte para identificar, agrupar e analisar todos os commits que entraram em produção entre uma entrega e outra.
- Em vez de monitorar cada commit isoladamente no momento do **push**, o fluxo olha para o intervalo fechado entre a release anterior e a release atual. Isso garante que apenar o código efetiamente empacotado e publicado seja contabilizado no histórico de entregas e nos indicadores de engenharia.
- Como funciona a mecânica por trás do processo
  - 1. Criação de marcos imutáveis (Tags / Releases):
    - Toda vez que uma nova versão vai para produção, o repositório recebe uma **Tag** apontando para o commit daquele deploy - geralmente seguindo o padrão _Semantic Versioning_ (MAJOR.MINOR.PATCH, ex.: **v.2.3.0**)
      - **MAJOR:** Um número inteiro que aumenta quando há uma mudança drástica que quebra a compatibilidade com versões anteriores.
      - **MINOR:** Um número inteiro que aumenta quando é adicionada uma nova funcionalidade que não quebra a compatibilidade com versões anteriores.
      - **PATCH:** Um número inteiro que aumenta quando é feita uma correção de bug.
  - 2. Definição de intervalo de comparação (Commit Range)
    - Para saber o que mudou na versão, o sistema consulta o histórico do Git usando a sintaxe de intervalo **tag_anterior..tag_atual** (ex.: **v2.2.0..v2.3.0**). Esse comando retorna exclusivamente os commits que existem em v2.3.0 e ainda não existiam em v2.2.0.
  - 3. Extração de metadados em cada commit
    - Para cada commit encontrado no intervalo, a automação coleta o _hash_ (SHA), o autor, a data/hora de criação (author timestamp), a mensagem (para identificar tipos como **feat:**, **fix:**, **BREAKING CHANGE** ou IDs de tarefas) e o Pull Request associado.
  - 4. Cruzamento com o momento do deploy
    - Com a lista de commits em mãos e o horário em que a release atual foi publicada, o sistema calcula quanto tempo cada alteração levou desde a escrita até a entrega final.

### O que esse rastreamento viabiliza na prática

<!-- prettier-ignore -->
| Aplicação | Como o intervalo entre releases resolve |
| :--- | :--- |
| **Métricas DORA** | Calcula o **Lead Time for Changes** medindo a diferença entre o timestamp de cada commit do intervalo e o timestamp da release atual. Também alimenta a **Deployment Frequency** (contagem de releases) e facilita o rastreio de **Change Failure Rate** quando uma versão exige rollback. |
| **Release Notes e Changelog** | Agrupa automaticamente as mensagens de commit entre `v1.0.0` e `v1.1.0` por categoria (novas funcionalidades, correções, quebras de compatibilidade) para publicar notas de versão sem trabalho manual. |
| **Auditoria e Rastreabilidade** | Permite provar exatamente quais demandas (_User Stories / Issues_) e quais desenvolvedores participaram de cada pacote entregue em produção. |
| **Diagnóstico de Incidentes** | Se um bug crítico surge após o deploy da `v1.1.0`, a equipe isola a investigação apenas ao conjunto finito de commits daquele intervalo, acelerando o _hotfix_ ou o _rollback_. |

### Exemplos de implementação (CLI e Automação)

Via terminal (Git CLI):

```bash
# Lista resumida apenas dos commits que entraram na v1.2.0 desde a v1.1.0
git log v1.1.0..v1.2.0 --oneline

# Extrai hash, data ISO e mensagem estruturada para consumo em scripts/APIs
git log v1.1.0..v1.2.0 --pretty=format:"%H|%aI|%s"
```

### Fluxo Tracking Commits

![Tracking Commits](./assets/tracking_commits.png)

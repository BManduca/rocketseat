# Qual estratégia escolher e quando?

## Tabela comparativa

<!-- prettier-ignore-start -->

| Critério | Rolling Deploy | Blue-Green Deploy | Canary Release |
| :--- | :--- | :--- | :--- |
| **Risco de downtime** | Baixo, mas depende de automação | Muito baixo | Muito baixo (se bem monitorado) |
| **Rollback** | Gradual, pode demorar | Imediato (swap de tráfego) | Parcial ou total, depende da automação |
| **Complexidade técnica** | Baixa a média | Média (exige dois ambientes) | Alta (exige segmentação + monitoramento) |
| **Custo de infraestrutura** | Normal | Alto (infra duplicada durante o processo) | Variável, conforme a estratégia de rollout |
| **Observabilidade necessária** | Moderada | Moderada | Alta (requer métricas em tempo real) |
| **Controle de versão** | Requer compatibilidade entre versões | Exige controle total entre blue e green | Requer controle fino por grupo ou segmento |
| **Indicado para** | APIs internas, serviços stateless | Sistemas críticos, grandes lançamentos | Produtos com grande base de usuários, testes A/B |
| **Velocidade de liberação** | Alta | Alta (após validação no ambiente green) | Progressiva, controlada por dados |

<!-- prettier-ignore-end -->

## Critérios para tomada de decisão

- Risco do sistema em produção
- Capacidade de monitoramento e rollback.
- Necessidade de validar com usuários reais.
- Tempo e custo disponíveis para o deploy.
- Maturidade do time e automação existente.

## Resumo

- Não existe estratégia universalmente melhor.
- Cada contexto exige uma avaliação específica.
- A escolha certa evita retrabalho e falhas graves.
- Teach Leads devem conduzir essa escolha com dados e alinhamento.
- Estratégia de deploy é uma decisão de arquitetura.

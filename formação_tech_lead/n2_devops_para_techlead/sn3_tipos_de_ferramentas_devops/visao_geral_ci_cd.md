# Visão geral de CI/CD

## O que é CI/CD?

- Significa Continuous Integration e Continuous Delivery/Deployment.
- Conjunto de práticas que automatizam o ciclo de build, teste e entrega de software.
- Ajuda a acelerar entregas com mais qualidade e menos risco.

## Continuous Integration (CI)

- Desenvolvedores integram código com frequência em um repositório compartilhado.
  - É uma prática
  - Não necessariamente precisa de uma ferramenta para isso
- A cada commit, um pipeline automatizado é executado (build, testes, validações).
  - 'Pega' a informação e leva para o repositório remoto, ou seja, o codigo está sendo feito na sua máquina e leva para o repositório remoto.
- Objetivo: Detectar problemas cedo, melhorar colaboração e manter o código saudável.
- Foco em garantir que o código esteja sempre em um estado 'testável'.

## Continuous Delivery (CD)

- Após a integração, o código é preparado automaticamente para produção.
- Artefatos são testados, empacotados e enviados para staging ou homologação.
- O deploy para produção é manual, mas o sistema está pronto para executar a qualquer momento.
- Garante que todo commit válido pode ser entregue com um clique ou aprovação.

## Continuous Deployment (CD)

- Evolução de entrega contínua.
- O deploy para produção é automático, sem intervenção humana.
- Requer alto nível de confiança nos testes e automações.
- Ideal para equipes com releases constantes e práticas maduras de qualidade.

## Comparação entre Continuous Delivery e Continuous Deployment

- Ambos automatizam build, testes e empacotamento.
- Delivery: deploy manual, permite janela de aprovação.
- Deployment: deploy automático, acelera feedback e inovação.
- A escolha depende do nível de maturidade e controle desejado pela equipe.

## Benefícios do CI/CD

- Reduz risco de bugs em produção.
- Acelera o tempo de entrega.
- Facilita o rollback e rastreabilidade.
- Cria um ciclo de feedback mais rápido.
- Promove cultura de melhoria contínua.

## Ferramentas populares

- GitLab CI/CD.
- GitHub Actions.
- Jenkins.
- CircleCI.
- Argo (em integração com GitOps).

## CI/CD e DevOps

- CI/CD é um dos pilares do DevOps moderno.
- Automatização é a chave para reduzir atrito entre dev e ops.
- Junto com práticas como IaC, obeservabilidade e GitOps, compõe o ciclo completo.

## Estrutura de Deploy com Setup

![Estrutura de Deploy com Setup](assets/estrutura_deploy_com_setup.png)

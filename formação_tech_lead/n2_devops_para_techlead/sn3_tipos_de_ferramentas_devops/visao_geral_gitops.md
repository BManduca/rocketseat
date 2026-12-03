# Visão geral do GitOps

- É uma das abordagens que esta sendo mais utilizada e que está em grande crescimento.
- Ela so traz vantagens para a empresa como um todo, principalmente para a área de DevOps, para a área de tecnologia em si.

## Introdução ao GitOps

- GitOps é uma abordagem para automação de infraestrutura e aplicações baseadas em Git como fonte única da verdade.
- Inspirado nos princípios de DevOps e infraestrutura como código (IaC).
- Popularizado por ferramentas como Flux e ArgoCD.

![CI/CD Tradicional](./assets/ci_cd_tradicional.png)

## Princípios Fundamentais

- **Fonte única da verdade**: Tudo (infraestrutura e apps) versionado em repositório Git.
- **Automação baseada em pull**: Ferramentas observam o Git e aplicam mudanças no ambiente automaticamente.
- **Reconciliação contínua:** O sistema compara o estado desejado (Git) com o estado atual (cluster) e corrige desvios.
- **Aprovação via Git:** Commits, PRs e revisões humanas se tornam parte do fluxo de mudança.

## Funcionamento na prática

- Dev ou SRE faz alteração no Git (infraestrutura ou app).
- Ferramenta GitOps detecta a mudança.
- Sistema aplica a mudança no cluster (kubernetes geralmente).
- Estado do ambiente é monitorado continuamente para garantir conformidade com o repositório.

## GitOps x CI/CD tradicional

- **CI/CD tradicional:** pipelines empurram código para o ambiente.
- **GitOps:** ambiente puxa o estado desejado do Git.
- GitOps prioriza auditoria, rastreabilidade e segurança.

## Benefícios do GitOps

- Melhora auditoria e rastreabilidade (tudo está versionado).
- Reduz erros manuais com automação contínua.
- Facilita rollback e comparações de versões.
- Promove ambientes imutáveis e reprodutíveis.
- Aumenta a segurança com aprovação via Git.

## Ferramentas Populares

- ArgoCD
- Flux
- Integração com Helm, Kustomize, Jsonnet, entre outros.

## Exemplificação GitOps

- GitOps com processo "normal" de aplicação do código, ou seja, sem ação de um admin.

![GitOps processo normal](./assets/gitops_v1.png)

- GitOps, após admin fazer alteração direta no cluster.

![GitOps com ação de alteração admin](./assets/gitops_action_admin.png)

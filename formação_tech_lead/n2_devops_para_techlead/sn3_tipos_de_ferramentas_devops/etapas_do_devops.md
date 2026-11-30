# Etapas do DevOps

![Etapas do Ciclo do DevOps](./assets/devops_cycle.png)

## Planejamento

- **Objetivo:** Definir requisitos, metas e estratégias antes do desenvolvimento do software
- **Metodologias Ágeis:**
  - Uso de Scrum, Kanban, SAFe para oganização do trabalho.
  - Definição de Sprints, Backlog, Product Roadmap para mantes um fluxo produtivo.
  - Não é simplesmente sair definindo tudo que a gente vai fazer em um Sprint ou no mês, iremos na verdade quebrar em histórias e dentro dessas histórias teremos os objetivos, por isso, é necessário um RoadMap.
  - Daily Stand-ups e Retrospectivas para ajustar estratégias continuamente.

- **Definição de Requisitos:**
  - Etapa em que os desenvolvedores costumam questionar bastante
  - Geralmente empresas que tem o PO, a responsabilidade de fazer essa tradução do negócio para tecnologia é do PO, nem sempre o time de desenvolvimento vai estar tão envolvido com isso.
  - Levantamento de necessidades dos stakeholders
  - Documentação em User Stories e Acceptance Criteria.
  - Análise de viabilidade técnica e alinhamento com o time de desenvolvimento.

- **Ferramentas de Gestão:**
  - Jira, Trello, Asana, ClickUp para organização de tarefas.
  - Miro, FigJam, Lucidchart para criação de diagramas e fluxos.

- **Arquitetura e Design:**
  - Definição de padrões arquiteturais (Monolito, Microservices, Serveless).
  - Modelagem de banco de dados e estrutura do sistema.
  - Planejamento de escalabilidade, segurança e performance.

- **Cultura DevOps no Planejamento:**
  - Envolvimento de todas as equipes desde o início (Dev, Ops, QA, Security).
  - Automação e Infraestrutura as Code (IaC) como parte da estratégia.
  - Uso de métricas para planejamento baseado em dados (DORA Metrics, Lead Time, MTTR).

## Código

- **Objetivo:** Escrever código-fonte limpo, eficiente e versionado para desenvolvimento de software.
- **Práticas de Desenvolvimento:**
  - Clean Code: Código legível, modular e facil de manter.
  - Code Review: Revisão do código por outros desenvolvedores para garantir qualidade e voas práticas.
  - Versionamento: Uso de Git para controle de versões e colaboração.
  - Branches e Workflows: Estratégias como Git Flow, trunk-based development e feature branching.
  - Pair Programming: Desenvolvimento em dupla para melhorar qualidade e disseminação de conhecimento.
    - Particularmente falando, não é uma das melhores experiências você 'codar' com alguém te olhando, principalmente quando você ainda tá tentando resolver um problema, mas se olharmos pro objetivo global, isso é um ponto positivo, porque isso não ficará restrito so na cabeça de quem está desenvolvendo, em uma documentação que pode muitas vezes não estar bem feita, mas assim conseguimos disseminar o conhecimento com todos os níveis de desenvolvedores, do Júnior até o Sênior.
    - Para o DevOps, acabamos desenvolvendo também bastante Workflow, bastante pipeline, então é importante que tenhamos isso bem disseminado, para que todos entendam como cada coisa funciona.
- **Padrões de Código:**
  - Uso de linters (ESLint, Pylint, SonarQube) para manter qualidade e padronização.
  - Adoção de design patterns para organização e reutilização do código.
  - Documentação do código com comentários e README bem estruturados.
- **Ambiente de Desenvolvimento:**
  - Uso de IDEs como VC Code, JetBrains, Vim, etc.
  - Gerencimanento de dependências com pip, npm, Maven, Gradle, entre outros.
  - Uso de Containers (Docker) para padronizar o ambiente de desenvolvimento.
- **Segurança no Código:**
  - Aplicação de boas práticas para evitar vulnearabilidades (SQL Injection, XSS, CSRF).
  - Utilização de ferramentas de análise de segurança como Snyk, Dependabot, OWASP ZAP.

## Build

- **Objetivo:**
  - Transformar o código-fonte em um artefato executável pronto para ser testado e implantado.
- **Processo de Build:**
  - Compilação do código (se aplicável, como em Java, C, Go, etc).
  - Resolução e instalação de dependências.
  - Minificação e otimizações de arquivos (para aplicações Web).
  - Geração de containers (Docker) ou pacotes de distribuição.
    - Prática muito comum hoje em dia, ser adotada como pacote de distribuição sem a imagem Docker.
    - Então na imagem Docker tem tudo ali e ai a gente consegue fazer esse deploy em todos os lugares.
  - Assinaturas de binários para garantir integridade e segurança.]

- **Ferramentas de Build:**
  - Maven/Gradle (Java)
  - Make/CMake (C, C++)
  - npm/yarn (JavaScript)
  - pip/poetry (Python)
  - Docker (Containerização)

- **Continuous Integration (CI):** Automatização do build em pipelines de CI/CD para garantir builds frequentes e consistentes.
- **Artefatos Gerados:** Executáveis, pacotes, containers Docker, bibliotecas, imagens de VM, entre outros.
- **Cache de BUild:** Uso de cache para otimizar tempo e evitar recompilações desnecessárias.
-

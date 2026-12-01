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

## Test

- **Objetivo:** Validar a qualidade e funcionalidade do código antes de ser promovido para outros ambientes.
- **Tipos de Testes:**
  - Testes unitários: Verificam o comportamento de funções ou classes isoladamente.
  - Testes de Integração: Avaliam a comunicação entre diferentes módulos e serviços.
  - Testes Funcionais: Garantem que o software atende aos requisitos especificados.
  - Testes de Regressão: Validam se novas mudanças não quebraram funcionalidades existentes.
  - Testes de Performance: Avaliam tempos de reposta, escalabilidade e consumo de recursos.
  - Testes de Segurança: Identificam vulnerabilidades e riscos de segurança.
  - Testes End-to-End (E2E): Simulam o fluxo completo do usuário no sistema.
- **Ferramentas de Testes:**
  - JUnit/TestNG (Java)
  - PyTest (Python)
  - Jest/Mocha (JavaScript)
  - Selenium/Cypress (Testes de UI)
  - JMeter/K6 (Testes de carga)
- **Automação de Testes:** Uso de pipelines de CI/CD para executar testes automaticamente em cada alteração de código.
- **Teste Coverage (Cobertura de Testes):** Medição da quantidade de código testado para evitar áreas não verificadas.
- **Relatório de Testes:** Geração de logs e dashboards para análise de falhas e qualidade de software.
  - Em algumas empresas, a gente tem algo chamado como COI, por exemplo, COI de qualidade, onde é um time que vai não necessariamente colocar a mão na massa, mas vai orientar toda a parte do time de qualidade e todos os QAs, para que eles consigam ter um acompanhamento geral.

## Release

- **Objetivo:** Tornar a nova versão da aplicação disponível para os usuários finais. O deploy apenas coloca o código no ambiente, mas o release controla quando e como ele é disponibilizado.
- **Gerenciamento de Versionamento:** Uso de versionamento semântico (SemVer) para diferenciar novas funcionalidades, melhorias e correções.
  - Temos aqui um padrão de Major version, Minion version, aonde que é aplicado um Bug fix, uma correção e assim por diante.
  - Principalmente controlar Breaking Changes, ou seja, uma nova funcionalidade que quebra a funcionalidade anterior.
- **Estratégias de Release:**
  - Dark Launch: A funcionalidade é implantada, mas oculta até ser ativada.
  - Gradual Rollout: Liberação progressiva para segmentos específicos de usuários.
  - Big Bang Release: Atualização massiva para todos os usuários ao mesmo tempo (menos recomendada em ambientes críticos).
- **Monitoramento Pós-Release:** Verificação do impacto da nova versão, análise de erros e desempenho para possíveis ajustes.
- **Coleta de Feedback**: Uso de telemetria, testes A/B e feedback de usuários para avaliar a aceitação da nova versão.
- **Coordenação entre Times:** Envolvimento de densevolvimento, QA, operações e suporte para garantir uma transição suave.

## Deploy

- O Processo de deploy é quando movemos a aplicação de um ambiente para outro.
  - Realizar a transição da máquina local do Dev, para um ambiente de desenvolvimento, depois para um ambiente de QA, depois de stage e depois para produção.
- Geralmente temos vários ambientes:
  - **Dev:**
    - Onde o dev cria a aplicação e faz validação do funcionamento da arquitetura.
  - **Homologação:**
    - A aplicação e suas funcionalidades são homologadas.
    - Pode ser disponibilizado acesso a um grupo de usuários.
      - Por exemplo, o time de QA.
  - **Staging:**
    - É um ambiente EXATAMENTE igual ao ambiente de produção.
    - Faz a validação das mudanças em um ambiente maior para testar a escala.
  - **Prod**:
    - Ambiente real onde o usuário acessa.
- Quando vamos aplicar as mudanças realizadas pelo DEV em produção ou então movemos de STAGING para PROD, esse processo é chamado de Deploy.

## Deploy x Release

- **Processos parecidos mas com algumas diferenças.**
- **Você pode ter feito deploy:**
  - Instalado o novo código em outro ambiente.
  - Mas não ter feito o release.
    - Porque a nova funcionalidade não foi **LIBERADA** ao usuário.
    - Essa liberação acontece por exemplo com Feature Flags.
- **Estratégias de deploy:**
  - **Rolling Update:** Atualização gradual sem downtime.
    - Subo a nova versão
    - Garanto que ela ta estável
    - Depois 'mato' a antiga
  - **Blue-Green Deployment:** Dois ambientes espelhados, tráfego controlado pelo load balancer.
    - 90% vai para o ambiente Blue
    - 10% vai para o ambiente Green.
    - Conforme o ambiente Green for dando um feedback positivo, a gente vai aumentando essa porcentagem de acesso.
  - **Canary Deployment:** Liberação gradual da nova release por grupos de usuários.
    - Por aqui é possível controlar, qual usuário que ta acessando
    - No blue-green não é possível controlar, por isso é feito por meio de tráfego
    - Aqui é por grupo de usuários.

## Operações

- **Garantia e Disponibilidade:** Garantir que os serviços estejam disponíveis e operando conforme esperado, com alta disponbilidade e confiabilidade.
- **Gerenciamento de Incidentes:** Detecção, resposta e resolução rápida de falhas, minimizando impactos nos usuários e no negócio.
- **Escalabilidade:** Ajuste automático ou manual da infraestrutura para lidar com variações na carga de trabalho.
- **Gerenciamento de Configuração:** Aplicação de práticas como Infrastructure as Code (IaC) para manter consistência e previsibilidade nos ambientes.
  - Na prática é o seguinte:
    - Dependendo do ambiente, vai subir e vai provisionar a sua estrutura uma vez.
    - Se você tem toda a sua estrutura em Kubernetes, por exemplo, subiu o cluster, subiu todos os buckets, subiu o secret manager, subiu o banco de dados, não vai mexer muito, mas é importante ter versionado.
    - A maior mudança vai ser dentro da aplicação e dentro do kubernetes mesmo, onde você vai colocando, adicionando componentes que vão estendendo as funcionalidades do kubernetes.
- **Segurança Operacional:** Implementação de práticas de segurança, como controle de acesso, auditoria de logs e aplicação de patches de segurança.
- **Gestão de Mudanças:** Controle e implementação de mudanças na infraestrutura e nos serviços para evitar impactos negativos.
- **Backups e Recuperação:** Estratégias para garantir a integridade dos dados e recuperação rápida em caso de falhas ou desastres.

## Monitoramento

- **Observabilidade:** Uso de métricas, logs e traces para compreender o comportamento do sistema e diagnosticar problemas.
  - Buscar ver aonde o problema esta.
  - Isso é muito comentado na Terceira Maneira, aonde conseguimos expandir o conhecimento e também no feedback (Segunda Maneira)
  - Buscar ver tudo que esta acontecendo.
  - Como podemos observar nossa aplicação de dentro para fora.
- **Monitoramento de Infraestrutura:** Acompanhamento do desempenho de servidores, containers, redes e banco de dados.
- **Monitoramento de Aplicação:** Medição de tempos de resposta, consumo de recursos e identificação de gargalos de desempenho.
- **Alertas e Notificações:** Configuração de sistemas de alerta para detecção proativa de falhas ou anomalias.
- **Análise de Logs:** Coleta e análise de logs para entender eventos do sistema, rastrear erros e detectar padrões suspeitos.
  - Transformar esses logs em **Métricas** posteriormente
- **Acompanhamento de Experiência do Usuário:** Monitoramento de latência, tempo de carregamento e erros que afetam a experiência dos usuários finais.
- **Automação de Respostas:** Implementação de ações automáticas para corrigir problemas identificados no monitoramento (auto-healing, self-healing, escalonamento dinâmico)
  - Ex.: Presenciou muito uso de CPU, porque to rodando com dois PODs.
  - Busca fazer um scale.
  - Aumentar a quantidade de pods para lidar com essa carga.
  - Essa é uma das formas de ter uma automação de respostas.
- **Relatórios e Melhoria Contínua:** Uso de dados monitorados para otimizar a performance, reduzir falhas e melhorar a eficiência operacional.

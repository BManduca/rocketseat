# C.A.L.M.S

## Introdução ao CALMS

- O modelo CALMS é um framework criado para avaliar a maturidade DevOps em uma empresa. Ele se baseia em cinco pilares fundamentais que ajudam a **estruturar** a **cultura** e as **práticas DevOps** de forma equilibrada.
- Os cincos pilares do CALMS são:
  - **Culture (Cultura):** Foco na colaboração, transparência e responsabilidade compartilhada entre times de desenvolvimento e operações.
  - **Automation (Automação):** Uso de ferramentas e processos automatizados para garantir entregas rápidas e seguras.
  - **Lean (Mentalidade Lean):** Aplicação dos princípios do Lean Manufacturing para eliminar desperdícios e aumentar a eficiência.
  - **Measurement (Medição):** Coleta e análise de métricas para melhorar a performance e a confiabilidade dos processos.
  - **Sharing (Compartilhamento):** Prática de comunicação aberta e troca de conhecimento entre equipes.

- ### O equilíbrio entre esses pilares é essencial para que DevOps funcione de forma eficiente e traga resultados positivos para a empresa.

## Culture (Cultura) - O Pilar Mais Importante

- A cultura é o fator-chave para o sucesso de DevOps. Empresas que adotam DevOps não apenas implementam ferramentas, mas também promovem uma mentalidade de colaboração e melhoria contínua.
- Principais aspectos da cultura DevOps:
  - Fim dos silos organizacionais: Desenvolvimento, operações e segurança devem trabalhar juntos, evitando atritos entre as equipes.
  - Blameless Culture (Cultura sem culpa): Em vez de procurar culpados quando algo da errado, as equipes devem buscar aprendizado e soluções para evitar erros no futuro.
  - Autonomia e responsabilidade: Os times devem ter liberdade para tomar decisões, mas também precisam ser responsáveis pelos resultados.
  - Feedback contínuo: A comunicação aberta e a cultura de feedback ajudam a aprimorar processos e melhorar a qualidade dos produtos.
- **Exemplo prático: Empresas como Netflix e Google adotam post-mortems blameless, onde discutem falhas abertamente para aprender com elas sem punição.**

## Automation (Automação) - Acelerando a Entrega de Software

- A Automação é essencial para garantir rapidez e confiabilidade nas entregas. Sem automação, DevOps se torna inviável, pois depende de processos manuais que podem gerar falhas e atrasos.
- Principais áreas de automação:
  - CI/CD (Continuous Integration e Continuous Deployment): Automação do pipeline de desenvolvimento, desde o commit do código até a entrega em produção.
  - Infraestrutura como Código (IaC): Automação do provisionamento de servidores e configuração de ambientes por meio de código, garantindo escalabilidade e reprodutibilidade.
  - Testes automatizados: Validação contínua do código para evitar bugs e regressões antes do deploy.
  - Monitoramente e resposta contínua: Ferramentas que detectam falhas e aplicam correções automaticamente.

- **Exemplo prático: Empresas como Amazon fazem milhares de deploys por dia graças a pipelines de CI/CD totalmente automatizados**

## Lean (Mentalidade Lean) - Redução de Despedícios

- A mentalidade Lean vem do Lean Manufacturing e tem como objetivo eliminar desperdícios e melhorar a eficiência dos processos. No contexto DevOps, isso significa:
  - Reduzir tempo de espera: Evitar filas e gargalos no desenvolvimento e deploy.
  - Entregas frequentes e incrementais: Pequenas mudanças constantes são mais seguras do que grandes lançamentos esporádicos.
  - Automação de tarefas repetitivas: Tempo gasto em tarefas manuais pode ser reduzido com automação.
  - Feedback rápido do usuário: Melhorar o produto com base na resposta dos clientes.

- **Exemplo prático: Startups utilizam MVPs (Minimum Viable Productus) para testar ideias rapidamente sem desperdiçar recursos.**

## Measurement (Medição) - O que Não é Medido, Não Pode Ser Melhorado.

- Medição é essencial para entender o desempenho do time e identificar pontos de melhoria.
- Principais métricas DevOps - DORA Metrics (Google):
  - Lead/Cycle Time: Tempo entre a escrita do código e entrega em produção.
  - Deploy frequency: Quantidade de deploys feitos em um determinado período.
  - Mean Time to Restore (MTTR): Tempo médio para recuperar um serviço após uma falha.
    - Gerei uma release, essa release deu problema.
    - Isso afetou o incidente.
    - Então isso vai estar associado àquela equipe, àquele time, àquele profissional, para a gente ter uma ideia.
    - Novamente, a ideia não é buscar culpados, mas a ideia é com que a gente consiga ter, então, indicadores para saber o que a gente pode melhorar
    - É o processo de deploy que ta andando errado.
    - Como eu posso fazer para testar melhor isso antes?
      - Para evitar que isso aconteça só em produção
  - Change Failure Rate: Percentual de mudanças que resultam em falhas.
- Métricas de infraestrutura: Tempo de resposta, uptime, uso de CPU/memória, latência.
- 4 sinais de ouro - SRE.

## Sharing (Compartilhamento) - Transparência e Colaboração

- O Compartilhamento de informações e conhecimento entre equipes é fundamental para cultura DevOps.
  - Buscar não prender conhecimento
  - Torna a experiência do time muito melhor.
- Práticas de compartilhamento:
  - Post-mortems sem culpa: Discussão aberta sobre falhas para aprendizado contínuo.
  - Documentação e Wiki internas: Registro de processos, boas práticas e soluções para problemas comuns.
  - ChatOps: Uso de bots e chats para facilitar a comunicação entre Dev, Sec e Ops.
  - Treinamentos internos: Disseminação do conhecimento dentro da equipe.
- **Exemplo Prático: Empresas como Spotify incentivam a engenharia do conhecimento por meio de guildas e capítulos, onde diferentes times compartilham experiências.**

## Conclusão

- Tech Leads devem atuar como **facilitadores** da cultura DevOps.
- Automação **não substitui** colaboração:
  - Equipes precisam trabalhar juntas para garantir entregas eficientes.
- Medição é a chave para evolução:
  - Empresas que não analisam métricas perdem oportunidades de melhoria.
- Pequenas mudanças contínuas são mais eficazes do que grandes revoluções.
  - Buscar sempre incrementar o software
  - Aumentando sua frequência de deploys
  - Reduzindo seu Lead Time
  - Mantendo o seu change Failure Rate baixo
  - Mantendo o seu MTTR baixo

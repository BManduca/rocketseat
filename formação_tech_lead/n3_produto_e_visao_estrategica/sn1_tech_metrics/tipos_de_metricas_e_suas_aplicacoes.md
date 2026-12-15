# Tipos de Métricas e Suas Aplicações

- Cada métrica tem um propósito específico e responde a um tema ou questão.
- Métricas são classificadas conforme seu objetivo dentro do desenvolvimento de software:
  1. Métricas de processo:
     - Ajudam a medir a eficiência do fluxo de desenvolvimento e entrega do time.
     - Se caso um time demora muito para entregar um recurso, precisamos entender o "Porque".
     - Métricas de processo ajudam a identificar gargalos e otimizar a eficiência do time.
     - Algumas métricas úteis são:
       - **Cycle Time** (Tempo de Ciclo)
         - Mede o tempo entre o ínicio e a finalização de uma tarefa.
         - **Importância:** quanto menor, mais eficiente é o time.
       - **Lead Time** (Tempo de Entrega)
         - Mede o tempo entre a solicitação de uma funcionalidade e sua entrega em produção.
         - **Importância:** indica a agilidade na entrega de valor ao usuário final.
       - **Throughput** (Taxa de Produção)
         - Mede a quantidade de tarefas ou funcionalidades entregues em um período.
         - **Importância:** ajuda a entender a produtividade da equipe.
  2. Métricas de qualidade:
     - Ter um código sem bugs e bem estruturado é fundamental.
     - Se o código precisa constantemente ser reescrito, isso é um alerta.
     - Algumas métricas úteis são:
       - **Test Coverage** (Cobertura de testes)
         - Mede a porcentagem do código que está coberta por testes automatizados.
         - **Importância:** maior cobertura reduz a chance de bugs inesperados.
       - **Code Churn** (Retrabalho no código)
         - Mede quantas linhas de código foram alteradas em um curto período.
         - **Importância:** retrabalho excessivo indica problemas na arquitetura ou requisitos mal definidos.
       - **Defeitos por release**
         - Mede a quantidade de bugs encontrados após uma entrega.
         - **Importância:** um número alto de defeitos indica necessidade de melhoria nos testes e na revisão de código.
     - Essas métricas garantem que o software seja confiável, sustentável e livre de falhas.
  3. Métricas de desempenho:
  4. - Métricas de desempenho medem a velocidade, estabilidade e confiabilidade do software para os usuários.
     - Algumas métricas são:
       - **Latência**
         - Mede o tempo de resposta do sistema a uma requisição do usuário.
         - **Importância:** quanto menor a latência, melhor a experiência do usuário final.
       - SLA (Service Level Agreement - Acordo de Nível de Serviço)
         - Define os níveis mínimos de serviço que um sistema deve fornecer.
         - **Importância:** assegura compromissos de desempenho entre fornecedor e cliente.
       - SLO (Service Level Objective - Objetivo de Nível de Serviço)
         - Meta interna que define um nível de desempenho ideal dentro do SLA.
         - **Importância:** ajuda a equipe técnica a manter padrões de qualidade.
       - SLI (Service Level Indicator - Indicador de Nível de Serviço)
         - Mede, em tempo real, se um sistema está cumprindo os objetivos do SLO.
         - **Importância:** permite ajustes imediatos para evitar falhas.
     - **Métricas de desempenho são essenciais para garantir rapidez, estabilidade e confiabilidade dos sistemas.**
  5. Métricas de negócios:
     - Todo desenvolvedor precisa entender o impacto do seu código na empresa
     - **CAC (Custo de Aquisição de Cliente)**
       - Mede o custo médio para adquirir um novo cliente.
       - **Importância:** empresas devem buscar reduzir o CAC sem comprometer a qualidade do serviço.
     - **LTV (Lifetime Value - Valor do Cliente ao Longo do Tempo)**
       - Mede o valor médio gerado por um cliente durante toda a sua jornada na empresa.
       - **Importância:** quanto maior o LTV, mais rentável é um cliente.
     - **Retenção**
       - Mede a porcentagem de clientes que continuam usando o produto após um período.
       - **Importância:** quanto maior a retenção, mais satisfeitos estão os clientes.
     - **Churn**
       - Mede a quantidade de clientes que deixam de usar o produto.
       - **Importância:** Churn alto indica problemas na experiência do usuário.
     - Ajudam a conectar tecnologia com a estratégia de negócio.
     - Métricas de negócio ajudam a alinhar tecnologia e estratégia, garantindo crescimento sustentável.
     - Métricas de négocio mostram como a tecnologia impacta os resultados financeiros da empresa.

  ![Tipos de métricas e suas aplicações](./assets/tipos_de_metricas_e_suas_aplicacoes.png)

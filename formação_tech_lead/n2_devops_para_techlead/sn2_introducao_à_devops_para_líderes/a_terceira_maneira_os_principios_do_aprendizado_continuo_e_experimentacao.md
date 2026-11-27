# A terceira maneira - Os princípios do Aprendizado Contínuo e Experimentação

## O que vimos até agora

- **Primeira maneira**: Fluxo de trabalho rápido da esquerda para direita.
- **Segunda maneira**: Feedback rápido e constante da direita para a esquerda em todos os estágios do fluxo de valor.
- **Terceira maneira**: Foco na criação de uma cultura de aprendizado contínuo e experimentação.

  ![Fluxo completo: Primeira, Segunda e Terceira Maneira](./assets/fluxo_completo_maneiras.png)

## Nosso objetivo como DevOps

- Criar uma cultura de alta confiança, reforçando a importância do aprendizado diário e que muitas vezes será necessário assumir riscos.
  - Ao falar de cultura de confiança, podemos ter a seguinte visão como exemplo:
    - Vamos fazer o deploy, não precisamos de gemud, conseguimos fazer sem ter impacto no ambiente de prod e sem causar uma indisponibilidade para o cliente final.
    - Então mesmo com a cultura DevOps implementada, muitas empresas ainda não conseguem ter essa cultura de auto-confiança e acaba tendo alguns processos que amarram todo aquilo que acabamos configurando e criando de solução para deixar tudo automatizado.
- Isso é um dos princípios que permite criar um constante conhecimento individual que é, então transformado em conhecimento da equipe e da empresa.

  ![Exemplo de Conhecimento DevOps - individual -> equipe -> empresa](./assets/exemplo_cultura_confianca.png)
  - O Secret Provider se conecta com o Driver CSI
  - O Driver CSI(plugin do kubernets) tem um plugin para o nosso provedor de Cloud e esse plugin faz a conexão com o Secret Manager
  - Quando fazemos o Deploy e temos esse Secret Provider criado, será criado uma Secret, dentro do nosso cluster Kubernetes, pegando as credenciais que tem ali no Secret Manager
  - Temo o POD que está associado, fazendo a leitura da Secret

  - ## O que estava acontecendo?
    - Muitas vezes quando o pessoal estava criando uma nova secret na AWS, ele não estava sincronizando automaticamente, ou seja, teriamos que matar o POD, matar a secret, para que ai sim , o secret provider entendesse que teria algo novo na AWS, preciso ir la buscar e configurar.
    - Após tantas requisições de atendimento que foram acontecendo, foi verificado que só era necessário habilitar a opção de Rotação de Secret, então, o próprio Secret Provider ali, de tempos em tempos, fazia a leitura no secret manager para saber se tinha algum tipo de alteração e com isso então, conseguiamos ter isso atualizado sem ter que reiniciar os PODS, sem ter que matar secrets, sem precisar fazer uma intervenção humana.
    - Então, com tudo isso, pegando os problemas, o conhecimento ficou com usuário no caso, foi repassado para a corporação e conseguimos chegar em uma causa raiz e uma solução definitiva.

- Necessário utilizar uma abordagem científica para melhorar o desenvolvimento dos produtos, aprendendo com nossos sucessos e nossas falhas.
- Mapeando ideias que não funcionam e reforçando as que funcionam.

## A base do funcionamento

- Reservando tempo para aplicar melhorias no trabalho diário.
  - Em muitas empresas, nos temos hoje:
    - Um profissional de DevOps dedicado a projetos
      - Consegue ficar trabalhando na melhoria diária, mas se tiver uma rotação desse time, conseguimos com que todos estejam sempre trabalhando com algo novo ou sempre pegando sua experiência e compartilhando com todo mundo.
    - Um profissional de DevOps dedicado a sustentação
- Introduzindo maneira de degradar nossas aplicações para forçar a melhoria contínua.
- Simulando falhas sob condições controladas para aumentar a resiliência.

## Iniciativas que possibilitam a terceira maneira

- Possibilitar o aprendizado organizacional.
  - Deixar que todo mundo fale, que todo mundo apresente..
- Institucionalizar a melhoria do trabalho diário.
  - Ter uma notação de débito técnico que a gente pode melhorar ou que a gente pode trazer de algo novo para dentro do ambiente e principalmente transformar descobertas locais em melhorias globais.
- Injetar padrões de resiliência em nosso trabalho diário.
  - Como que eu posso ser resiliente?
    - sempre pensando em construir algo que a gente consiga controlar da melhor maneira e consiga ser tolerante a falhas.
- Líderes reforçam a cultura de aprendizado.
  - Buscar ter uma seção de conhecimento, aonde cada um vai compartilhando, criando uma apresentação e compartilha o que aprendeu, o que fez e vai todo mundo, não so dependendo só da documentação e sim dependendo do aprendizado compartilhado de outros membros da equipe.

  - ### Possibilitar o aprendizado organizacional
    - O cenário comum:
      - Um incidente ocorre e impacta o cliente final.
      - A causa é imediatamente atribuída a erro humano.
      - A gerência identifica um culpado e sugere uma punição.
      - Novos processos e aprovações são criados para evitar que o erro ocorra novamente.
    - Consequências:
      - Funcionários evitam relatar problemas por medo de punição.
      - Problemas não são resolvidos na causa raiz, apenas contornados.
      - A empresa desenvolve uma cultura do medo, onde falhas são escondidas.
      - Pequenos problemas se acumulam e geram grandes desastres no futuro.
    - Exemplos:
      - em 2017, um engenheiro da AWS executou um comando errado que derrubou metade dos serviços. Em vez de punir, a empresa revisou seus processos para evitar que o erro ocorresse novamente.
      - No caso do Boeing 737 MAX, falhas foram ocultadas e o problema só foi revelado após dois grandes acidentes.

    - #### Os 3 tipos de cultura pelo Dr. Westrum
      - **Organizações patológicas (tóxica)**
        - Baseado no medo e ameaças. Informações são escondidas, distorcidas ou manipuladas para autopreservação. Erros são vistos como fraqueza e podem levar a punição.
      - **Organizações burocráticaas**
        - Processos e regras rígidas dominam a empresa. Áreas individuais protegem seus "territórios". Erros geram julgamento, podendo resultar em punição, perdão ou apenas justiça sem aprendizado real.
      - **Organizações produtivas(geradora)**
        - Comunicação aberta e compartilhamento de informações são incetivados. Falhas são tratadas como oportunidades de aprendizado. Equipes trabalham juntas para encontrar soluções em vez de culpar indivíduos.

      - Para que o DevOps funcione de verdade, precisamos migrar de culturas patológicas e burocráticas para culturas positivas, onde o aprendizado contínuo e a colaboração são incentivados.
      - "Eliminando a culpa você elimina o medo, eliminando o medo você possibilita a honestidade e a honestidade possibilita a prevenção."

  - ### Institucionalizar a melhoria do trabalho diário

    **Porque a melhoria contínua é essencial?**
    - Muitas equipes não conseguem ou não querem melhorar os processos em que trabalham.
    - Problemas continuam e pioram com o tempo, resultando em retrabalho e desperdício.
    - Sem tempo dedicado à melhoria, o trabalho vira um ciclo infinito de solução de problemas urgentes.

    **Se não corrigirmos a causa raiz**:
    - Apenas aplicamos soluções de contorno
    - O débito técnico se acumula sem controle.
      - Isso se o débito técnico vem sendo registrado e não fica só na cabeça dos profissionais.
    - O time passa mais tempo apagando incêndio do que inovando.
    - O foco muda de criar valor para apenas evitar falhas.

    **DevOps não é só sobre velocidade**
    - A entrega contínua precisa ser acompanhada de melhoria contínua para garantir que amanhã entregaremos melhor do que hoje.
      - Tudo isso na nossa infraestrutura, na nossas capacidades de ferramentas, como também no ciclo de desenvolvimento como um todo, então muita gente que ta entrando nesse mundo de DevOps, acha que configurou meia dúzia de ferramentas ta tudo pronto.. mas não é bem assim.
      - É necessário sempre estar evoluindo, orientando desenvolvedores, orientando outros membros da equipe que não tenham tanto conhecimento sobre DevOps, para que façam a coisa certa.

    **Como melhoraro Trabalho Diário?**
    - Dedicar tempo para:
      - Pagar dívida técnica.
      - Corrigir defeitos.
      - Refatorar código e infraestrutura.
      - Melhorar áreas problemáticas antes que se tornem gargalos críticos.
        - Muitas vezes sabemos que determinada operação, determinada área ela acaba tendo muitos problemas ou gerando muitos problemas, para isso, precisamos atacar logo na causa raiz.
    - Engenheiros se organizam para:
      - Trabalhar continuamente na correção de problemas.
      - Melhorar processos antes que falhas se tornem crises.
      - Criar mecanismos para detectar e prevenir falhas automaticamente.
        - Time de SRE com observabilidade.

    **O Resultado da Melhoria Contínua**:
    - Quando a melhoria do trabalho diário é institucionalizada:
      - Os times encontram e corrigem problemas nas suas áreas de controle o tempo todo, como parte do fluxo de trabalho.
        - Encontrei o problema? Posso criar uma task ou não, se eu for rápido, qualquer coisa já resolvo, não deixo acumulando ou com aquela sensação de "Não fui eu que fiz, não vou ver agora, não é uma prioridade..".
        - Problemas recorrentes são erradicados do sistema e não apenas contornados.
          - Voltamos ao exemplo do Problema no Secret Manager, aonde o problema estava sendo, que toda hora tinha que reiniciar POD, ter que deletar a secret, fazer o restart e tudo mais
          - Quando habilitamos a opção de Rotação de Secret, pronto, resolvemos o problema na **causa raiz**.
        - A equipe consegue detectar e responder a sinais de falha cada vez mais cedo.
        - A correção acontece não apenas quando é mais fácil e barata, mas também quando as consequências ainda são mínimas.

    **Uma cultura de melhoria contínua evita apagamentos de incêndios e transforma equipes em solucionadoras de problemas reais.**

    **Se não corrigirmos a causa raiz dos problemas...**
    - Apenas aplicamos soluções de contorno (workarounds)
    - O débito técnico se acumula sem controle
    - O time passa mais tempo apagando incêndios do que inovando
    - Em algum momento, todo o trabalho se torna tentativa de evitar falhas,e não criação de valor.

    **A melhoria do trabalho diário é mais importante do que apenas trabalhar.**
    **DevOps não é so entregar rápido, mas garantir que amanhã entregaremos melhor do que hoje.**

  - ### Transformar descobertas locais em melhorias globais

    **Por que compartilhar aprendizados?**
    - As equipes e indivíduos desenvolvem expertise a partir de experiências diárias.
    - Esse conhecimento, se não compartilhado, fica restrito a poucos e não beneficia toda a organização.
    - O objetivo é transformar conhecimento tácito (difícil de transferir) em conhecimento explícito, acessível e reutilizável.

    - #### Criando Mecanismos para Disseminação do Conhecimento

      **Como grantir que o conhecimento seja compartilhado?**
      - Disponibilizar pesquisas e relatórios de post-mortem sem culpa para que outras equipes aprendam com os erros e evitem problemas semelhantes.
      - Criar repositórios de código-fonte compartilhados que abrangem toda a organização.
      - Incorporar bibliotecas e configurações reutilizáveis , garantindo acesso ao melhor conhecimento coletivo.

    - #### O impacto da Transformação do Conhecimento
      **Resultados esperados**:
      - Redução de retrabalho e erros recorrentes.
      - Maior alinhamento entre equipes e departamentos.
      - Mais inovação, pois soluções eficazes se tornam padrão organizacional.
      - O aprendizado contínuo impulsiona a eficiência e melhora a entrega de valor ao cliente.

  - ### Injetar padrões de resiliência em nosso trabalho diário

    **O que é resiliência organizacional?**
    - Empresas de baixo desempenho tentam evitar falhas adicionando redundâncias, mas isso pode gerar desperdício e aumentar custos.
      - Mais passiva.
      - Nem sempre a saída é ter redundância.
      - Ter dois servidores, ter dois links, ter 4 bancos de dados.
    - Empresas de alto desempenho introduzem tensão contínua para aumentar o desempenho e a resiliência do sistema.
      - Não vai esperar cair o serviço, ela ficará o tempo todo forçando a 'barra', para ver o que pode ser melhorado.
    - A Toyota, por exemplo, experimenta sobrecarga em linhas de produção para identificar vulnerabilidades e melhorar processos sem necessariamente aumentar recursos.

    **Como fortalecer nossos sistemas?**
    - Reduzir tempos de execução e otimizar processos.
    - Aumentar a cobertura de testes e automatizar verificações.
    - Reestruturar sistemas para aumentar a confiabilidade e a escalabilidade.
    - Expor os sistemas a falhas controladas para garantir resistência a eventos inesperados.

    **Como garantir sistemas robustos?**
    - Realizar exercícios de falha em grande escala, como desligar data centers para testar respostas do sistema.
      - Desabilita um load balance, desabilita duas ou três máquinas do cluster, então a gente consegui ter maneiras de identificar problemas reais.
      - Se eu tenho 4 clusters, dois dão problemas. O que eu posso fazer?
      - Se eu tenho um consumo X de requisição, agora passei para Y, quanto tempo eu demoro para escalar?
      - Como eu posso fazer tudo isso?
    - Utilizar ferramentas como "Engenharia do Caos" ou Chaos Monkey da Netflix, que desliga servidores aleatoriamente para testar a resiliência dos sistemas.
    - Criar um ambiente de experimentação contínua, onde falhas são detectadas antes de impactar os clientes.
      - Tes estratégias como: Blue Green, Canary Deploy...

    **O conceito de antifragilidade:**
    - Criado por Nassim Nicholas Taleb, sugere que sistemas se fortalecem quando expostos ao estresse controlado.
      - Se existir um estresse controlado aonde não vai afetar o usuário, não vai gerar prejuízo para a empresa, o que eu tenho que tirar como lição disso é: como que eu posso evitar com que isso aconteça no futuro?
      - Empresas de alto desempenho adotam práticas que simulam falhas para melhorar a resiliência dos processos.

    **Como aplicar ao fluxo de valor tecnológico?**
    - Reduzir tempos de execução de implementação e aumentar cobertura de testes.
    - Diminuir tempos de execução de testes e reestruturar sistemas quando necessário.
    - Criar cenários de falha simulada, como exercicios de dia de jogo, onde falhas em larga escala são testadas.
    - Implementar ferramentas como Chaos Monkey, que desliga vários servidores aleatoriamente para avaliar a robustez do sistema.

  - ### Líderes reforçam a cultura do aprendizado

    **O papel dos líderes no aprendizado organizacional:**
    - A função do líder não é apenas tomar decisões, mas criar condições para que a equipe desenvolva aprendizado contínuo.
    - A grandeza de uma organização depende da colaboração entre líderes e trabalhadores.
    - Líderes devem atuar como facilitadores da aprendizagem, promovendo um ambiente onde erros são vistos como oportunidades de melhoria.

    **Métodos para Reforçar a Cultura de Aprendizado - Coaching Kata**
    - O Coaching Kata é um treinamento prático de liderança adaptável a qualquer contexto organizacional.
    - Inspirado no método científico, define objetivos claros e iterativos.
    - Envolve estabelecer condições-alvo e testar hipóteses para aprimorar processos.
    - Implementado em empresas como Alcoa e Toyota para garantir aprendizado contínuo.

    **Perguntas-chave que líderes podem fazer para orientar o aprendizado**
    - Qual foi seu último passo e o que aconteceu?
    - O que você aprendeu?
    - Qual é sua próxima condição-alvo?
    - Em que obstáculo você está trabalhando agora?
    - Qual é o resultado esperado?
    - Quando podemos verificar?

    **A Cultura de Aprendizado no Fluxo de Valor Tecnológico**
    - A Toyota aplica a estratégia de aprendizado contínuo na solução de problemas diários.
    - Essa abordagem científica conduz processos internos de melhoria e experimentação para otimizar produtos e serviços.
    - No fluxo de valor tecnológico, esse método ajuda a garantir que o desenvolvimento de software e infraestrutura seja aprimorado com base no aprendizado iterativo.

  - ### A importância da terceira maneira
    - A Terceira Maneira do DevOps valoriza o aprendizado organizacional promovendo confiança e melhoria contínua.
      - Se eu não tenho medo, eu não vou ter medo de inovar, se caso eu tiver medo, isso vai me barrar e vou acabar não inovando como esperado.
    - Aceitar falhas como parte do processo possibilita inovação e melhoria dos sistemas.
    - Institucionalizar a melhoria do trabalho diário e reforçar a cultura de aprendizado torna a organização mais ágil, resiliente e preparada para desafios futuros.

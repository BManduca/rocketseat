# A importância do fluxo de código no sucesso do DevOps

## DevOps deve conhecer muito bem Git

- Parte do nosso trabalho como DevOps lida com automação.
- Quando falamos sobre CI/CD, parte das nossas automações depende de alguns fatores.
  - Fluxo de trabalho com Git utilizado pelo time de dev.
  - Padrão no uso de Branch.
- Vamos conhecer o fluxo básico de trabalho com Git.

## O que é fluxo de código?

- Representa como o código é versionado, testado, revisado e integrado.
- Envolve regras, práticas e ferramentas que organizam o trabalho em equipe.
  - Exemplo: não vamos permitir push direto na branch master, sendo assim, o desenvolvedor precisa criar uma nova branch, fazer o commit, envia para o repositorio remoto e ai sim é feito o merge para master, através de pull request.
  - Impacta diretamente a qualidade, agilidade e previsibilidade das entregas.

## Por que isso importa para o DevOps?

- Um bom fluxo acelera a integração e entregas contínuas
- Reduz conflitos de merge e retrabalho.
- Facilita a automação e o monitoramento do ciclo de vida da aplicação.
- Cria um ambiente de colaboração técnica mais saudável.

## Problemas de um fluxo mal definido

- Integrações demoradas e dolorosas.
- Bugs recorrentes em produção.
- Falta de visibilidade sobre o que esta sendo desenvolvido.
- Times trabalhando de forma isolada sem integração real.

## O impacto no CI/CD

- Integração Contínua exige código sempre testável e integrável.
- Entrega Contínua depende de confiança na base de código.
- Sem um fluxo claro, a esteira quebra ou vira gargalo.
- Automação sem padronização vira risco, não solução.

## Cenário real: duas equipes, dois destinos

- Time A sem fluxo: builds quebrando, deploys manuais, culpa cruzada.
- TIme B com fluxo definido: branches curtas, PRs diários, entrega fluida.
- O que mudou não foi a tecnologia, foi o processo de colaboração.

## O papel do Tech Lead no fluxo de código

- Definir o modelo mais adequado ao time e ao produto.
- Ensinar boras práticas e garantir que todos sigam.
- Estimular revisão de código e melhoria contínua no processo.
- Ser guardão da fluidez e qualidade do desenvolvimento.

## Conclusão

- O fluxo de código é a base invisĩvel da cultura DevOps.
- Impacta desde o commit até o deploy em produção.
- Comece simples, padronize e evolua com o time.
- Próximas aulas: Como escolher e aplicar o melhor fluxo para seu time.

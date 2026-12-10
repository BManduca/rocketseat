# Evite Vendor Lock-in com OpenFeature

## O que é o OpenFeature?

- É uma especificação open source para gerenciamento de toggles.
- Esta presente no LandScape da CNCF.
- Abstrai a implementação da ferramenta de toggle usada.
- Inspirado no modelo do OpenTelemetry.
  - OpenTelemetry é um padrão para que se consiga trabalhar com observabilidade, sem ficar preso a um tipo de fornecedor.
- Promove a padronização entre times e linguagens.
- Permite trocar de backend sem reescrever código da aplicação.

## Problemas do vendor lock-in

- Código acoplado a SDKs específicos de um fornecedor.
- Dificuldade para migrar em caso de aumento de preço ou limitação técnica.
- Falta de portabilidade entre projetos ou linguagens diferentes.
- Time perde flexibilidade de escolha no futuro.
- Risco de dependência excessiva de uma solução comercial.

  ### Sem OpenFeature

  ![Sem OpenFeature](./assets/sem_openfeature.png)

  ### Com OpenFeature com Lib Interna

  ![Com OpenFeature com Lib Interna](./assets/com_openfeature_com_lib_interna.png)
  - Quando falamos de vendo lock-in, estamos falando desse sistema aqui aonde teremos maior controle, sobre como iremos utilizar o OpenFeature
  - Não ficando preso a um único fornecedor

  ### Com OpenFeature sem Lib Interna

  ![Com OpenFeature sem Lib Interna](./assets/com_openfeature_sem_lib_interna.png)

## Como o OpenFeature resolve isso?

- Define uma interface padrão para toggles no código.
- O backend (LaunchDarkly, Unleash, Flagsmith, etc.) vira apenas um puglin.
  - Conecta realmente como se fosse um puglin.
- Muda-se o provedor sem mudar o código da aplicação.
- Torna o código mais limpo e testável.
- Suporta múltiplos fornecedores e ambientes ao mesmo tempo.
-

## Benefícios estratégicos para Tech Leads

- Facilita padronização entre squads e sistemas diferentes.
- Reduz risco de dependência de fornecedor único.
- Melhora a governança e o rastreio dos toggles em uso.
- Ajuda na construção de um ecossistema técnico mais sustentável.
  - Pois hoje teriamos uma forma mais padronizada de trabalhar.
- Dá liberdade para negociar, testar e evoluir ferramentas sem travas.

## Adoção gradual e compatibilidade

- Pode ser adotado mesmo em projetos já existentes com toggles.
- Permite uma transição suave entre ferramentas comerciais e open source.
- Compatível com múltiplas linguagens (Java, Go, Node, Python, etc.).
- Comunidade ativa e suporte de grandes empresas tech.
- Um caminho viável para times que querem mais controle.

## Resumo

- Vendor lock-in é um risco técnico e estratégico real.
- OpenFeature permite independência com padronização.
- O código fica mais flexível, sustentável e adaptável.
- Ideal para empresas que prezam por liberdade e governança.
- Tech Leads devem avaliar o uso do OpenFeature como prática de arquitetura moderna.

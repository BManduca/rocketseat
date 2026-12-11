# Por que pensar em estratégias de deploy importa?

## Deploy não é só subir código

- Um deploy mal planejado pode derrubar o sistema.
- Cada aplicação tem um contexto diferente de risco.
  - Uma aplicação que é uma API, aonde fornece acesso direto aos usuários
  - Vamos supor que tem um Front-end que se comunica com essas APIs
  - Se for feito alguma coisa coisa errada nessa API, pode acabar impactando a experiência do usuário.
  - Seja no tempo de resposta, seja na indisponibilidade de serviço, mas pode causar algum tipo de problema...
- Nem toda feature pode ser liberada do mesmo jeito.
  - Existem releases que iremos fazer que ela não é so alteração no código, ela faz alteração também no banco de dados, sendo assim, temos que ter uma preocupação a mais.
- A forma de deploy afeta usuários, operações e produtos.
- pensar na estratégia é pensar em qualidade de entrega.

## Velocidade com segurança

- Estratégias modernas permitem entregar mais rápido.
- Reduzem o impacto de falhas e aumentam o controle.
  - Segurança no que estamos fazendo.
  - De que iremos fazer o deploy e a aplicação mesmo com algum tipo de erro, não irá parar de impactar.
- Permitem rollback mais simples e previsível.
- Dão autonomia ao time sem perder visibilidade.
- Equilibram agilidade com estabilidade.

## Resumo

- O deploy é a parte essencial da experiência do usuário.
- A escolha da estratégia certa reduz riscos e retrabalho.
- Tech Leads precisam avaliar o impacto de cada escolha.
- Não existe estratégia perfeita, existe a mais adequada.
  - Tem muito a ver com maturidade, com infraestrutura e principalmente com o conhecimento dos times que vão suportar toda essa infraestrutura, que as abordagens modernas nos dizem como fazer.
- A cultura de deploy começa com decisões conscientes.

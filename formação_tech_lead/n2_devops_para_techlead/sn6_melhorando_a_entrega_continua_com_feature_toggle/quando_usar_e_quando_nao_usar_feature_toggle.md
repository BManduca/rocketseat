# Quando usar e quando não usar feature toggle

## Use quando quiser separar deploy da release

- Precisa entregar código sem liberar funcionalidade de imediato.
- Liberação será feita de forma controlada ou progressiva.
- Funcionalidade depende de uma decisão futura do time de produto.
- Permite subir infraestrutura antes da feature estar pronta.
- Ideal para times que entregam de forma contínua.

## Use para testar em produção com segurança

- Permite validar comportamento com público real.
- Pode ativar para times internos, beta testers ou clientes-chave.
- Reduz risco ao limitar o alcance inicial da feature.
- Ajuda na coleta de dados antes do lançamento total.
- Apoia decisões baseadas em observação real.

## Use para gerenciar acesso por perfil de usuário

- Liberação de funcionalidades premium ou restritas.
- Controle por plano, região, grupo ou tipo de conta.
- Estratégias de monetização e segmentação de público.
- Permite A/B tests com variações específicas.
- Aumenta flexibilidade sem necessidade de múltiplas versões.

## Evita usar para decisões técnicas mal resolvidas

- Não use toggle como desculpa para não decidir agora.
- Lógica temporária pode se tornar definitiva por esquecimento.
- Adiar decisões técnicas acumula complexidade no código.
- Toggles mal gerenciados viram armadilhas silenciosas.
- É melhor resolver o design do que esconder atrás de um toggle.

## Evite usar se não houver governança

- Times sem controle vão esquecer toggles no código.
- Falta de processo para revisão e expiração gera bagunça.
  - quem vai ficar responsavel por administrar o Feature Toggle?
  - Essa pessoa que vai ficar responsável por essa parte de governança.
- Sem visibilidade, o risco operacional aumenta.
- Código vira um emaranhado de condições sem sentido.
- Não vale a pena usar toggle sem estrutura para cuidar deles.

## Avalie o custo-benefício antes de criar um toggle

- Cada toggle adiciona complexidade ao código e ao teste.
  - Um esforço a mais de recurso humano.
- Pergunte: Esse controle é realmente necessário?
- Há impacto direto na manutenção e na clareza do sistema.
- Use com propósito, não por hábito.
- Menos toggles bem usados valem mais que muitos mal gerenciados.

## Resumo

- Feature Toggle é poderoso, mas não é solução mágica.
- Saber quando usar é tão importante quanto saber como usar.
- Avaliar contexto, impacto e maturidade do time é essencial.
- A prática precisa vir com disciplina e responsabilidade.
- Tech Leads devem ser guardiões da decisão de usar (ou não) toggles.
  - É muito importante que o Tech Lead conheça bem as opções, para que possa tomar uma melhor decisão.

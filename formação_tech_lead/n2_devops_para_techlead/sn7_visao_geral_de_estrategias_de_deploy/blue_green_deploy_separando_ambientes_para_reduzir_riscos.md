# Blue-Green Deploy: Separando Ambientes para Reduzir Riscos

## O que é o Blue-Green Deployment?

- Dois ambientes idênticos: um em produção (blue), outro atualizado (green).
- O tráfego é redirecionado para o green após testes.
- Rollback é imediato: basta voltar o tráfego para o blue.
- Sem interrupção de serviço, com controle total.
- Muito usado em sistemas críticos e de alta disponibilidade.

  ![Blue-Green Dployment](./assets/fluxo_blue_green_deploy.png)

## Vantagens e quando usar?

- Reduz praticamente a zero o downtime.
- Permite validar a nova versão antes de ativar para todos.
  - Não estamos falando a nível de Feature Toggle e sim a nível de arquitetura, não a nível de software.
- Rollback instantâneo em caso de erro.
- Excelente para lançamentos importantes ou sensíveis.
- Funciona bem com pipelines automatizados.

## Desafios e cuidados

- Custo dobrado de infraestrutura temporariamente.
- Díficil em sistemas com dependência externas complexas.
- Requer sincronização de dados entre os ambientes.
- Problemas com migração de banco podem impactar rollback.
- Precisa de coordenação entre produto, infra e QA.

## Resumo

- Blue-Green é ideal quando o risco é inaceitável.
- Oferece um controle total sobre o que está em produção.
- Deve ser bem ensaiado antes de ser executado.
- Nem sempre é viável, mas quando é, vale a pena.
- Um ótimo recurso em ambientes críticos.

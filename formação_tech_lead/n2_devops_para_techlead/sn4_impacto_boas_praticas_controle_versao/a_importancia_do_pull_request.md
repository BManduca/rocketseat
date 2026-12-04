# A Importância do Pull Request

## O que é um Pull Request (PR)?

- Requisição para integrar mudanças de uma branch na branch principal.
- Momento de revisão técnica, alinhamento e validação de qualidade.
- Não é só "subir código": é parte crítica do fluxo de colaboração.

## Por que o PR é importante?

- Garante que o código siga os padrões do time.
- Permite revisão por pares antes de ir para produção.
- Ajuda na disseminação de conhecimento entre os devs.
- Reduz bugs e retrabalho antes do deploy.

## Boas práticas ao abrir um PR.

- PRs pequenos e objetivos, com contexto claro.
- Mensagem explicando o "porquê", não só o "o quê" foi desenvolvido.
- Relacionar com ticket, card ou funcionalidade correspondente.
- Garantir que testes estão passando antes de abrir.
- Deixar claro se a mudança é crítica ou não.
  - verificar sempre a questão de criticidade, mais por uma questão de priorização e não se perder dentro das atualizaçõs e correções do repositório em questão

## Boas práticas ao revisar um PR

- Foco no comportamento, clareza e impacto na mudança.
- Comentar com empatia, sempre com intenção construitiva.
  - Caso o PR não seja aprovado, sempre mostrar o por que, fala o que pode ser melhorado, de forma realmente construtiva.
- Sugerir melhorias quando fizer sentido, mas sem travar entregas por detalhes.
- Priorizar lógica, performance, segurança e manutenibilidade.
- Validar se testes e automações foram incluídos ou atualizados.

## O papel do DevOps nos PRs

- Automatizar validações: lint, testes, build e segurança.
- Integrar PRs com a pipeline CI/CD para feedback rápido.
- Garantir que só PRs aprovados e testados sejam mergeados.
- Ajuda a criar métricas como tempo de review, aprovação e tempo de vida da branch.
- Promover políticas automatizadas (ex.: mínimo 1 review antes do merge).

## O papel do Tech Lead nos PRs

- Reforçar a importância da revisão como parte do processo, não como obstáculo.
- Garantir que o time mantenha o equilíbrio entre qualidade e agilidade.
- Definir padrões de código e guias de boas práticas.
- Ser exemplo na forma de revisar, sugerir e orientar.
- Identificar gargalos no fluxo de revisão e ajustar com o time.

## Erros comuns com PRs

- Deixar PRs grandes e demorados para revisar.
- Ignorar PRs por dias, travando a entrega.
- Review superfíciais ou automáticos ("aprovado" sem olhar).
- Debates desnecessários por questões de estilo sem impacto real.
  - Perfeccionismo, pode ser um problema.
- Falta de alinhamento sobre o que é prioridade na revisão.

## Resumo

- Pull Request é uma ferramenta de colaboração, aprendizado e controle de qualidade.
- Revisar bem é parte da cultura de excelência em times DevOps.
- Tech Leads e DevOps devem liderar esse processo com clareza e agilidade.

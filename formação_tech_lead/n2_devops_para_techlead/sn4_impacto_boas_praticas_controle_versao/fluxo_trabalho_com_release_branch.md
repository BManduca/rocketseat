# Fluxo de trabalho com Release Branch

- Essa é considerada uma etapa bem importante e também avançada
- Muito profissionais que trabalham como DevOps, não tem esse conhecimento detalhado sobre estratégias de branch.
  - Porque?
  - Porque esta muito relacionada com Engenharia de Software, apesar de DevOps ser a cultura e tudo mais, ainda existe implicitamente uma separação entre o conhecimento de que cada área deveria saber, mas é importante/primordial que o DevOps tenha esse conhecimento também nessa parte de Engenharia de Software, principalmente quando falamos de estratégia e controle de versionamento.
  - Porque isso vai ajudar a definir e conduzir:
    - O que será definido com relação ao CI/CD
    - Como iremos trabalhar com CI/CD
    - Como que a gente vai aplicar políticas de merge, políticas de revisão e tudo mais, a partir do momento que teremos um padrão de branch que está sendo seguido pelos times.

## O que é Release Branch?

- Um branch criada para estabilizar e preparar o código para produção.
- Geralmente criada a partir da branch principal (main ou develop).
- Usada para correções finais, testes e ajustes antes do deploy.
- Branch long-lived (vida longa).

## Quando faz sentido usar?

- Times que ainda têm ciclos de release mais longos.
- Sistemas legados com pouco teste automatizado.
- Contexto que exigem congelamento de features antes do deploy.
- Quando o deploy depende de aprovação manual ou auditoria externa.

## Vantagens do modelo

- Permite ajustes pontuais sem afetar o desenvolvimento contínuo.
- Cria um espaço seguro para a estabilização antes da entrega.
- Ajuda a separar a entrega da próxima sprint ou funcionalidade.

## Riscos e armadilhas

- Código parado muito tempo longe da branch principal.
- Dificuldade de sincronizar correções entre branches, famoso cherry-pick.
- Aumento da complexidade no controle de versão.
- Tendência de virar "zona de conforto" para evitar o CI/CD real.
  - Deixa ali 'guardado' e em algum momento, "alguém" vai e faz o CI/CD, essa pessoa não necessariamente é a pessoa que cuida do DevOps, ou seja, não é a pessoa que está no dia a dia construindo os pipelines.
- Confiança excessiva em testes manuais e deploys manuais.

## O papel do DevOps nesse cenário

- Automatizar testes e validações para garantir estabilidade da release.
- Criar pipelines específicas para testar e entregar a release branch.
- Garantir rastreabilidade de mudanças e controle de versões.
- Orientar o time para que a release seja temporária, não padrão.
- Atuar na redução do tempo de vida da branch com foco em ciclos mais curtos.

## Boas práticas no uso de Release Branches

- Nomeie com padrão claro: exemplo release-v1.2.3
- Cada push deve acionar testes automáticos via CI/CD.
- Use Pull Requests para garantir revisão e qualidade antes do merge.
- Utilize cherry-pick para trazer apenas os commit necessários da branch de desenvolvimento.
  - Num caso de Bugfix por exemplo que esteja corrigindo.
- Resolva conflitos de forma rápida e colaborativa com o time.
- Não prolongue o tempo de vida da branch: finalize e integre o mais rápido possível.

## O papel do Tech Lead

- Avaliar se o uso da release branch ainda faz sentido para o time.
- Evitar acúmulo de mudanças e incentivar entregas menores e mais frequentes.
- Garantir que o time saiba quando e como usar esse tipo de branch.
- Trabalhar em conjunto com o DevOps para revisar o processo continuamente.

## Conclusão da aula

- Release branch pode ser útil, mas deve ser usada com critério.
- Ideal para contextos de transição ou sistemas mais rígidos.
- O objetivo do DevOps moderno é reduzir a dependência de releases manuais.

## O Diagrama do Release Branch

- Diagrama com apenas uma funcionalidade envolvida.
  ![Diagrama do Release Branch com uma funcionalidade](./assets/diagrama_release_branch.png)

- Diagrama com mais de uma funcionalidade envolvida
  ![Diagrama do Release Branch com mais de uma funcionalidade](./assets/diagrama_release_branch_com_varias_funcionalidades.png)

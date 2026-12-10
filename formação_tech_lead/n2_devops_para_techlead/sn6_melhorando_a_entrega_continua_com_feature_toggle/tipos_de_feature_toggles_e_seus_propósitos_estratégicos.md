# Tipos de Feature Toggles e seus Propósitos Estratégicos

## Visão geral dos tipos de toggle

- Cada tipo de toggle resolve um problema diferente.
- Conhecer as categorias ajuda a escolher com consciência.
- O uso estratégico evita complexidade desnecessária.
- Facilita a comunicação entre time técnico e produto.
- É o ponto de partida para governança efetiva.

## Release toggles

- Usado para esconder novas funcionalidades em produção.
- Permite deploy antecipado sem liberar para os usuários.
- Facilita rollout progressivo e testes com público controlado.
- Reduz o risco de liberação de grandes mudanças.
- Muito comuns em times com entrega contínua.

## Experiment toggles

- Permitem validar hipóteses em produção com usuários reais.
- Ajudam em testes A/B ou multivalorados.
  - Parte dos usuários acessam uma versão, outra parte dos usuários acessa outra...
- Guiam decisões de produto com base em dados reais.
- Requerem integração com métricas e análise de resultado.
- Devem ser removidos após a decisão de manter ou descartar a feature.

## Permission toggles

- Controlam acesso por tipo de usuário, plano ou grupo.
- Úteis em sistemas com múltiplos perfis ou tiers de serviço.
- Permitem liberar funcionalidades premium ou restritas.
- Ajudam em estratégias de monetização e testes segmentados.
  - Não é necessário se preocupar tanto com código
  - Temos um recurso adicional que faz com que a gente consiga controlar melhor como que as funcionalidades da nossa aplicação vai funcionar.
- Precisam ser bem gerenciados para evitar lógica complexa.

## Ops toggles e Kill Switch

- Ops toggles alteram comportamento técnico sem mudar código.
- São úteis para mitigar incidentes em tempo real.
- Kill Switch permite desligar uma feature rapidamente.
- Evita escalada de falhas e mantém o sistema disponível.
- Essenciais para sistemas críticos ou de alta disponibilidade.

## Quando usar cada tipo de toggle

- Release: quando quer adiar a liberação sem travar o deploy.
- Experiment: quando há uma hipótese a ser validada.
- Permission: quando há públicos distintos com acessos diferentes.
- Ops/Kill Switch: quando precisa de controle operacional imediato.
- A decisão deve considerar risco, público e estratégia de produto.

## Resumo

- toggles não são todas iguais - cada um serve a um propósito.
- A escolha errada pode complicar o sistema e o time.
- Conhecer os tipos nos permite a uma aplicação mais eficiente e segura.
- Organização e clareza evitam confusão futura.
- Um bom Tech Lead sabe orientar o time nesse uso estratégico.

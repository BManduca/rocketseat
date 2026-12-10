# Como feature toggles se encaixam no pipeline devops

## Como Feature Toggles se encaixam no CI/CD

- Permite que o código seja entregue continuamente sem liberar a feature.
- O deploy acontece normalmente, mas o toggle controla a ativação.
- Facilita integração contínua sem travar entregas parciais.
- Evita dependência de datas expecíficas de release.
- Garante estabilidade em ambientes produtivos.

## Integração com testes automatizados

- Testes precisam validar o comportamento com o toggle ligado e desligado.
- Ajuda a garantir que a feature não quebre funcionalidades existentes.
- Permite teste direcionado po cenário (on/off).
- Exige atenção na cobertura de testes parametrizados.
- Aumenta a confiança na entrega contínua.

## Controle de rollout no pipeline

- Toggles permite ativação progressiva após o deploy.
- Estratégicas como 1%, 10%, 100% podem ser automatizadas no pipeline.
- Rollout pode ser baseado em regiões, usuários ou horários.
- Facilita testes em produção com menor impacto.
- Garante feedback em tempo real antes de liberar para todos os usuários finais.

## Observabilidade atrelada aos toggles

- Ativar uma feature sem métricas é voar no escuro.
- Cada toggle precisa estar vísivel nos dashboards de monitoramento.
- Logs, métricas e alertas devem estar ligados à nova funcionalidade.
  - Isso também acaba adicionando uma certa complexibilidade no quesito de observabilidade.
- Permite identificar rapidamente falhas ou impactos negativos.
- Apoia decisões de continuar, pausar ou reverter.
  - Com base na parte de monitoramento e observabilidade, ter dados para tomar uma decisão se iremos continuar, pausar ou reverter.

## Rollback sem redeploy

- Em caso de erro, desligar o toggle evita um novo deploy.
  - Em cenários aonde não tem autorização para ficar fazendo múltiplos deploys, aonde precisa ficar fazendo agendamento ou ter aprovação, em que ainda sim seria outro time que aprova, outro time que executa e assim por diante, você acaba deixando esse controle na mão do desenvolvedor então, se ele quiser desativar o toggle para recuperar um problema ou porque ele quer desativar é so ir na interface do sistema de gerenciamento de toggle e desativa.
- O tempo de resposta é imediato e controlado.
- Ajuda a manter o uptime mesmo com problemas em novas features.
  - Ajuda em casos aonde foi prometido uma funcionalidade em determinada entrega.
  - A mesma foi entregue e não esta funcionando como esperado.
  - Solução: Eu não te entreguei mais e desabilito a flag e a aplicação volta em como estava antes.
- Reduz dependência da equipe de infraestrutura para corrigir falhas.
  - Em alguns cenários a equipe de infra ou devops mesmo precisa ir lá ajudar e com essa funcionalidade, não precisa mais desse tipo de 'apoio'
  - Toda a capacidade/gerenciamento fica na mão do desenvolvedor e isso acaba sendo muito importante e interessante.
- Traz agilidade operacional e segurança para o negócio.

## Resumo

- Toggle são aliados do pipeline DevOps moderno.
- Permitem deploy contínuo com controle total de release.
- Testes, observabilidade e rollback ganham flexibilidade com eles.
- Reduzem riscos, aumentam a estabilidade e aceleram entregas.
- Um bom pipeline considera o ciclo de vida completo de cada toggle.

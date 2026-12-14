# Boas práticas e armadilhas em estratégias de deploy

## Observabilidade como parte do deploy

- Toda estratégia precisa de métricas claras.
- Monitorar erros, performance, consumo e comportamento.
- Logs, traces e alertaas devem ser configurados por versão.
  - É importante no momento que definir o seu deploy, bucar informar além de onde é passado a imagem, por exemplo se rodar em kubernetes ou containers, ao passar a imagem já saberemos qual a versão da imagem.
  - É importante ter uma forma de identificar através de labels, qual que é a versão que a gente ta utilizando naquela imagem, porque a gente consegue depois, através da observabilidade, por exemplo, até mesmo o próprio istio, vai trazer essas informações para gente e assim conseguimso identificar, apartir do deploy da imagem X, foi quando eu comecei ter um aumento do tempo de resposta, apartir da versão Y, é onde eu comecei ter uma maior latência. Assim, conseguimos ter todo esse monitoramento.
- Sem observabilidade, o risco aumenta mesmo com boa estratégia.
- Métricas guiam decisões durante e após o rollout.

## Boas práticas e técnicas

- Automatize o rollback e rollout progressivo.
- Monitore versões de forma separada.
- Teste rollback em ambiente reais antes de ir para produção.
- Documente qual estratégia foi usada em cada deploy.
- Sempre tenha um plano de contingëncia.
  - Seja uma automação
  - Uma ação manual

## Rollback eficiente e rápido

- Rolling: rollback gradual ou completo conforme automação.
- Blue-Green: rollback imediato com troca de tráfego.
- Canary: rollback parcial ou por segmento de usuários.
- O sucesso de rollback depende de preparação e visibilidade,
- Cada estratégia exige um plano de rollback próprio.

## Armadilhas comuns

- Fazer deploys sem visibilidade de impacto.
- Usar blue-green sem preparar banco de dados.
  - banco de dados é uma fase crítica aqui.
- Tentar rollout do canário sem controle de sessão ou estado.
  - Coisas que precisam se controladas sempre do lado da aplicação.
  - Não adianta a infraestrutura prover esse tipo de solução, se a aplicação não ta preparada para rodar dessa maneira.
- Ignorar o alinhamento entre time de negócio e tech.
- Achar uma estratégia técnica que resolve tudo sozinha.
  - Não é possível
  - Vai se preciso alinhar várias partes do nosso processo e falar com time de dev, com time de QA e time de segurança, para que possamos montar uma solução.

## Resumo

- Estratégia de deploy é a parte da arquitetura e do planejamento.
- Boas práticas evitam dores futuras e retrabalho.
- Armadilhas estão mais na cultura do que na técnica.
- Tech Leads devem liderar o processo com visão de produto e risco.
- Um bom deploy começa antes do código estar pronto.

## O papel do Tech Lead

- Escolher estratégia certa junto do time.
- Garantir que exista a visibilidade e capacidade de rollback.
- Promover melhoria contínua no processo de deploy.
- Ser ponte entre engenharia, produto e negócio.
- Criar um ambiente onde deploy não é medo, é rotina.

## Resumo pt. 2 (Observabilidade)

- Deploy sem monitoramento é voo cego.
- Rollback precisa ser pensando antes do problema acontecer.
  - É preciso traçar essa estrutura.
- Estratégias boas se tornam ruins sem visibilidade e controle.
- DevOps exige visão de ponta a ponta do deploy.
- Observabilidade é peça-chave de qualquer entrega segura.
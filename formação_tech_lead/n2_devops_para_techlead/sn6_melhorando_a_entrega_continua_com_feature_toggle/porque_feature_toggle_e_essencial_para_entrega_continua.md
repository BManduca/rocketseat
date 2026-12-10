# Porque Feature Toggle é essencial para entrega continua?

## Separando deploy da release

- Deploy é o ato de subir o código para produção.
- Release é liberar a funcionalidade para o usuário final.
- Obs.: Na maioria dos casos isso acontece no mesmo momento.
  - O desenvolvedor gera a imagem, fazendo o build apartir do CI, depois já faz o deploy e libera a funcionalidade para o usuário final durante o deploy.
- Com toggles, é possível subir a feature sem ativá-lá.
  - Vai realizar o deploy, vai levar a imagem pro ambiente produtivo, porém, a funcionalidade em si, ela não vai ser liberada nesse momento.
  - Isso permite preparar o ambiente com antecedência, reduzindo a pressa e a pressão nas datas de entrega.
  - É possível entregar partes da funcionalidade aos poucos em produção (ainda desativadas), sem precisar segurar código em _branches_ de longa duração — o que evita conflitos de _merge_ e outros problemas de integração.

## Reduzindo riscos em produção

- Funcionalidade pode ser ativada gradualmente.
- Se algo der errado, é so desligar o toggle.
  - Assim volta tudo como era antes, sem nenhum tipo de problema.
- Evita rollback complexo e perda de tempo com hotfix.
- A equipe ganha tempo para analisar o problema com calma.
- O impacto no usuário é praticamente zero.
  - Praticamente apartir do momento que for identificado, o time já consegue ir lá e desabilitar a feature.

## Facilitando testes em produção

- Ativa a funcionalidade só para um grupo específico.
- Possível testar com time interno, beta testers ou clientes-chave.
- Validação em ambiente real, com dados reais.
- Ideal para times que praticam continuous delivery.
- Menos dependência de ambientes de homologação.
  - Porque muitas vezes o ambiente não ta 100% preparado.
  - A carga não ta atualizada.

## Aumentando a confiança no deploy

- Saber que dá pra desligar a feature aumenta a segurança do time.
- Desenvolvedores perdem o medo de fazer deploy.
  - Obviamente que teremos um certo nível de responsabilidade, mas com certeza o medo de **'Putz, será que vai dar errado?'**
  - Não vai acontecer mais.
- Deploys passam a ser mais frequentes e tranquilos.
- Diminui o estresse e os "deploys de madrugada".
- Cria uma cultura de melhoria contínua.

## Menos branches, menos complexidade.

- Com toggles, não é preciso criar branch por versão ou cliente.
- Todo o código fica na main, sob controle de ativação.
- Reduz conflitos de merge e retrabalho.
- A estratégia de versionamento fica mais simples.
- Mantém o time focado no valor e não na manutenção de branches.

## Rollback sem dor de cabeça

- Desativar o toggle = rollback imediato.
- Não exige novo deploy nem intervenção de infraestrutura.
- Ideal para lidar com bugs inesperado.
- A resposta é rápida, o impacto é mínimo.
- Evita que o time entre em pânico.

## Suporte ao release progressivo

- Liberação por porcentagem, localização, perfil de usuário etc.
- Permite observar o comportamento da feature por etapa.
  - Vai liberando, vai entendendo com a experiência dos usuários, qual é o impacto daquela feature.
  - Isso eu já posso liberar ou não, isso vai ocasionar um bug...
- Dá tempo para analisar métricas e ajustar se necessário.
- Estratégia ideal para produtos com alto tráfego ou risco.
- Liberação deixa de ser um "evento" e vira um "processo".
  - Passa de um **evento de deploy** para **processo de deploy**

## Ambientes mais seguros para inovar

- Permite experimentar sem comprometer a experiência de todos.
- Cria um espaço seguro para testar ideias e ajustar com base em feedback.
- Apoia decisões baseadas em dados, não em achismo.
- Times podem lançar mais rápido e corrigir com mais controle.
- A inovação vira hábito, não exceção.

## Resumo

- [Feature Toggle](#feature-toggle) é uma ferramenta estratégica, não só técnica.
- Permite entregas frequentes, seguras e alinhadas com o negócio.
- Reduz o risco, aumenta a confiança e melhora o fluxo de valor.
- Para Tech Leads, é essencial entender quando e como usar.
- O verdadeiro poder está na capacidade de liberar valor sem medo.

---

## Glossário

### Feature Toggle

**Engenharia de Software (Feature Toggle / Feature Flag)**

É uma técnica de programação que envolve trechos de código em uma condição (`if`/`else`) controlada por uma configuração externa. Isso permite ativar, desativar ou testar funcionalidades em produção sem precisar fazer um novo deploy de código.

- **Lançamento gradual (Canary Release):** libera um recurso novo apenas para 5% dos usuários ou para a equipe interna.
- **Kill Switch:** desativa imediatamente uma funcionalidade que apresentou falha em produção.
- **Testes A/B:** exibe versões diferentes de um fluxo para grupos distintos de usuários.

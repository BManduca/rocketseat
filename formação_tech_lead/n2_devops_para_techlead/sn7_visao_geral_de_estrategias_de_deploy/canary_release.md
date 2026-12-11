# Canary Release: Liberação controlada e orientada a dados

## O que é o Canary Release?

- Nova versão é liberada para um pequeno grupo de usuários primeiro.
- Permite testar impacto real em produção com pouco risco.
  - Estaos falando dessa segmentação do grupo de usuário, através de abordagens de infraestrutura, não estamos falando da mesma forma como a gente controla quando falamos de feature toggle.
  - Prover uma forma para que a infraestrutura possibilite isso
- Pode ser segmentado por região, plano, device ou percentual.
- Rollout é progressivo conforme resultados positivos.
- É uma abordagem focada em dados e monitoramento.

## Benefícios estratégicos

- Reduz risco de impacto em massa por falhas.
- Da tempo para observar métricas e feedback antes da liberação total.
- Ideal para validar performance e comportamento real.
- Ótimo para produtos com muitos usuários ou mudanças sensíveis.
- Suporta rollback parcial e ajuster durante rollout.

# Resumo

- Canary Release é uma estratégia poderosa e flexível.
- Foca em aprendizado e adaptação com base em dados.
- Requer maturidade em observabilidade e automação.
- É uma das abordagens mais modernas para entrega segura.
- Ideal para times que praticam DevOps com responsabilidade.

## Ferramentas

1. [Istio](https://istio.io/latest/blog/2017/0.1-canary/)
   - Istio é um service mesh que permite controlar o tráfego entre os serviços.

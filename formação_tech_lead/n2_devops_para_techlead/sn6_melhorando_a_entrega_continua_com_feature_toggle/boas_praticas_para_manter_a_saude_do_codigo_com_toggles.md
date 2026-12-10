# Boas práticas para manter a saúde do código com toggles

## Nomeie de forma clara e descritiva

- O nome do toggle deve indicar seu propósito.
- Evite abreviações e termos genéricos como "novaFeature".
- Prefira nomes como "pagamento_parcelado_ativo".
- Facilita a leitura e manutenção do código.
- Ajuda na comunicação entre times.
- Ideal:
  - Entregue a funcionalidade.
  - Remova a feature apartir do momento que essa funcionalidade esteja 100%.

    ![Nomenclatura forma clara e descritiva toggles](./assets/nomenclatura_forma_clara_descritiva_toggles.jpeg)

## Documente o motivo e o contexto

- Registre por que o toggle foi criado.
- Indique se é para teste, permissão ou mitigação de risco.
- Inclua referência a ticket, projeto ou decisão de negócio.
- Documentação pode ser no código ou sistema de gestão.
- Evita dúvidas e retrabalho no futuro.

## Defina prazo ou condição de expiração

- Todo toggle deve ter uma "data de validade".
- Pode ser uma data, um evento ou uma métrica de decisão.
- Toggles esquecidos viram dívida técnica silenciosa.
- Inclua no planejamento de revisão ou limpeza.
- É responsabilidade do time acompanhar.
  - Se é o time de dev que ta utilizando, ele que deve acompanhar...
  - Se for o time de DevOps que ta utilizando, ele que deve acompanhar...

## Crie uma política de revisão e limpeza

- Estabeleça um processo para revisar toggles ativos.
- Faça revisão em sprints ou junto com releases.
- Remova toggles que já cumpriram seu papel.
- Mantenha o código limpo e fácil de entender.
- Evita acúmulo de lógica condicional desnecessária.

## Evite lógica condicional complexa

- Não aninhe vários toggles no mesmo bloco de código.
- Quebre em funções pequenas para isolar comportamentos.
- Testes unitários devem cobrir os dois caminhos (on/off).
- Complexidade reduz a testabilidade e clareza.
- O código com toggle ainda precisa ser legível.

## Resumo

- Toggles são poderosos, mas precisam de disciplina.
- Nome claro, documentação e expiração são indispensáveis.
- Sem revisão, eles viram armadilhas no código.
- Um time maduro sabe usar e remover toggles com equilíbrio.
- Manter a saúde do código depende dessas boas práticas.

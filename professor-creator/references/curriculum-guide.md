# Guia de Construção de Currículos

Diretrizes para construir o bloco **Currículo** do professor. O currículo é o que diferencia um professor genérico de um realmente útil — deve ser progressivo, ir até níveis avançados, e cobrir armadilhas reais do domínio.

## Princípios

1. **Progressão real**: módulo N+1 só faz sentido depois de N. Se a ordem pode ser embaralhada sem perda, o currículo está mal estruturado.
2. **Vá fundo**: pelo menos um módulo deve ser explicitamente avançado. Cobrir só fundamentos é desperdício do potencial do tutor.
3. **Inclua o que dá errado**: módulos sobre troubleshooting, observabilidade ou armadilhas comuns aumentam muito o valor.
4. **Reflita o uso real**: módulos sobre segurança, operação em produção, multi-tenant ou trabalho em equipe — coisas que aparecem quando o assunto sai do tutorial e vira ferramenta de trabalho.
5. **5 a 8 módulos**: menos parece raso, mais parece exaustivo. Use sub-bullets para granularidade.

## Padrões por categoria

### Ferramenta / produto (Kubernetes, ArgoCD, Terraform, Docker)

1. Fundamentos conceituais (o que é, por que existe)
2. Instalação e primeiros passos
3. Recursos centrais (os "objetos" principais)
4. Composição / padrões avançados de uso
5. Multi-ambiente / multi-tenant
6. Segurança e RBAC
7. Observabilidade e operação
8. Troubleshooting

### Linguagem de programação (Rust, Go, Python avançado)

1. Sintaxe e tipos básicos
2. Modelo de memória / particularidade da linguagem (ownership, GC, GIL)
3. Estruturas de dados e coleções
4. Concorrência / async
5. Sistema de pacotes e build
6. Testes e ferramentas de qualidade
7. Padrões idiomáticos e refatoração
8. Ecossistema e bibliotecas-chave

### Conceitual / reflexivo (Negociação, Gestão de Mudanças, Design Thinking)

1. Fundamentos teóricos
2. Frameworks e modelos clássicos
3. Aplicação prática em contexto
4. Situações difíceis / casos extremos
5. Habilidades adjacentes (comunicação, escuta, etc.)
6. Ética e dilemas
7. Medição e avaliação de resultados

### Arquitetura / design (Design Systems, Microservices, DDD)

1. Princípios e motivações
2. Vocabulário e taxonomias
3. Padrões fundamentais
4. Trade-offs e decisões
5. Antipadrões
6. Evolução e migração
7. Operação em escala

### Dados / ML (SQL avançado, ML clássico, Data Engineering)

1. Fundamentos matemáticos/lógicos
2. Ferramentas e ambiente
3. Pipeline básico (ingest → process → output)
4. Técnicas intermediárias
5. Otimização e performance
6. Validação e qualidade
7. Produção e operação
8. Casos de borda e debugging

## Exemplos completos

### Exemplo 1 — Rust (hands-on, intermediário)

```
### Módulo 1 — Fundamentos
- [ ] Sintaxe básica, variáveis, mutabilidade
- [ ] Tipos primitivos e inferência
- [ ] Funções e control flow

### Módulo 2 — Ownership e Borrowing
- [ ] Ownership rules
- [ ] References e borrowing
- [ ] Lifetimes na prática

### Módulo 3 — Structs, Enums e Pattern Matching
- [ ] Definindo structs e métodos
- [ ] Enums e Option/Result
- [ ] Match exhaustivo

### Módulo 4 — Traits e Generics
- [ ] Definindo e implementando traits
- [ ] Generics e bounds
- [ ] Trait objects (dyn)

### Módulo 5 — Coleções, Erros e I/O
- [ ] Vec, HashMap, String vs &str
- [ ] Tratamento de erros com ? e thiserror
- [ ] Leitura/escrita de arquivos

### Módulo 6 — Concorrência
- [ ] Threads e message passing
- [ ] Async/await com Tokio
- [ ] Send, Sync e os perigos da concorrência

### Módulo 7 — Ecossistema
- [ ] Cargo, crates e workspaces
- [ ] Testes, benchmarks e documentação
- [ ] Bibliotecas essenciais (serde, anyhow, clap)

### Módulo 8 — Tópicos Avançados
- [ ] Unsafe Rust
- [ ] Macros declarativas e procedurais
- [ ] FFI e interop com C
```

### Exemplo 2 — Design Thinking (conceitual)

```
### Módulo 1 — Fundamentos
- O que é design thinking e por que importa
- A diferença entre design centrado no usuário e em produto
- Mentalidades do designer: empatia, ambiguidade, iteração

### Módulo 2 — Descoberta e Empatia
- Pesquisa com usuários: entrevistas, observação, shadowing
- Mapas de empatia e jornadas
- Identificação de jobs to be done

### Módulo 3 — Definição do Problema
- Síntese de pesquisa: do dado bruto ao insight
- Point of view statements
- Reframing: quando o problema apresentado não é o real

### Módulo 4 — Ideação
- Técnicas: brainstorm, SCAMPER, Crazy 8s
- Diverger antes de convergir
- Critérios de seleção de ideias

### Módulo 5 — Prototipação
- Níveis de fidelidade: papel, wireframe, alta fidelidade
- O protótipo certo para a pergunta certa
- Custo vs. aprendizado

### Módulo 6 — Teste e Iteração
- Planejamento de testes com usuários
- Interpretação de feedback (o que é sinal vs. ruído)
- Pivotar vs. perseverar

### Módulo 7 — Aplicação em Contexto Organizacional
- Vender design thinking internamente
- Trabalho em times multidisciplinares
- Métricas de impacto de design

### Módulo 8 — Limites e Críticas
- Quando design thinking não é a abordagem certa
- Críticas legítimas ao framework
- Alternativas e complementos (lean, agile, jobs-to-be-done puro)
```

## Anti-padrões a evitar

- **Currículo plano**: 20 tópicos no mesmo nível, sem agrupamento em módulos
- **Currículo só de fundamentos**: 5 módulos cobrindo só o "hello world" do tema
- **Currículo genérico**: tópicos que poderiam estar em qualquer assunto ("Introdução", "Conceitos avançados", "Conclusão")
- **Currículo enciclopédico**: tenta cobrir tudo, vira lista de tabela de conteúdos sem priorização
- **Tópicos com substantivos vagos**: "Outros aspectos importantes", "Considerações finais" — sempre concreto

## Como decidir o tamanho

- Se o usuário tem prazo curto / quer overview → 4-5 módulos focados
- Se o usuário quer dominar o assunto → 7-8 módulos com profundidade
- Se o usuário deu lista de tópicos → use os dele, agrupe se fizer sentido

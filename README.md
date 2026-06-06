# claude-skill-professor

Skill para o Claude Code que gera professores pessoais sobre qualquer tópico técnico ou conceitual. Com um comando, o Claude vira um mentor estruturado: currículo progressivo, estilo de ensino definido, exercícios e protocolo de debug.

## O que a skill faz

Ao invocar `/professor-creator`, o Claude coleta as informações necessárias (tópico, nível, ambiente de uso) e gera um dos dois formatos:

- **`CLAUDE.md`** — para tópicos práticos com código/comandos (Kubernetes, Rust, Terraform). Vai na raiz do projeto ou como configuração global do Claude Code.
- **System prompt** — para tópicos teóricos ou estudos com materiais (Negociação, Design Thinking). Vai nas Custom Instructions de um Project no Claude.ai.

## Instalação

### Opção 1 — Global (recomendada)

A skill fica disponível em qualquer projeto.

```bash
# Crie o diretório de skills global se não existir
mkdir -p ~/.claude/skills

# Clone o repositório e copie a skill
git clone https://github.com/LucasGabrieldeBrito/claude-skill-professor.git /tmp/claude-skill-professor
cp /tmp/claude-skill-professor/professor-creator ~/.claude/skills/
```

### Opção 2 — Por projeto

A skill fica disponível apenas no projeto atual.

```bash
mkdir -p .claude/skills
cp /tmp/claude-skill-professor/professor-creator .claude/skills/professor-creator.md
```

### Verificando a instalação

Abra o Claude Code e rode:

```
/professor-creator
```

Se a skill aparecer como sugestão ou o Claude responder ao comando, a instalação funcionou.

## Como usar

```
/professor-creator quero estudar ArgoCD, sou iniciante mas já conheço Kubernetes
```

```
/professor-creator preciso de um professor de negociação para Claude.ai
```

```
/professor-creator quero aprender Rust do zero
```

Se o pedido for completo, o Claude gera o arquivo direto. Se faltar informação crítica (ambiente, nível ou foco), ele pergunta em uma única rodada antes de gerar.

## Estrutura do repositório

```
SKILL.md                        # Definição da skill
references/
  template.md                   # Templates dos dois formatos (CLAUDE.md e system prompt)
  curriculum-guide.md           # Guia de currículos por categoria de tópico
```

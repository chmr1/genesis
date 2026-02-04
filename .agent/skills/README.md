# 🧠 Índice de Skills - Biblioteca de Conhecimento Genesis

Este arquivo mapeia todas as habilidades técnicas disponíveis para agentes IA, organizadas por categoria e persona.

---

## 🎯 Propósito

O INDICE-SKILLS serve para:
- **Descoberta rápida**: Agente identifica quais skills existem sem ler tudo
- **Consumo sob demanda**: Carrega apenas o conteúdo completo das skills necessárias
- **Mapeamento de personas**: Cada agente sabe quais skills são suas especialidades
- **Economia de tokens**: Headers ocupam ~100 tokens vs ~3k tokens do conteúdo completo

---

## 📚 Categorias de Skills

### 01_methodology/ - Metodologias e Frameworks
| Skill | Arquivo | Propósito | Quando Usar |
|-------|---------|-----------|-------------|
| **BMAD Method** | `bmad-method.md` | Metodologia completa Business→Methods→Architecture→Design | Toda nova história, planejamento estruturado |

### 02_development/ - Desenvolvimento e Arquitetura
| Skill | Arquivo | Propósito | Quando Usar |
|-------|---------|-----------|-------------|
| **Architecture Patterns** | `architecture-patterns.md` | Clean Architecture, DDD, Layered Architecture | Estruturação de projetos, separação de responsabilidades |
| **Async Patterns** | `async-patterns.md` | I/O não bloqueante, Background tasks, Retry logic | APIs, integrações externas, processamento assíncrono |
| **Design Patterns** | `design-patterns.md` | Factory, Repository, Adapter, Strategy, Observer | Solução de problemas recorrentes de design |
| **Test-First (TDD)** | `test-first.md` | TDD, cobertura de código, pirâmide de testes | Garantir qualidade, desenvolvimento orientado a testes |

### 03_specialized/ - Conhecimentos Especializados
| Skill | Arquivo | Propósito | Quando Usar |
|-------|---------|-----------|-------------|
| **Data Modeling** | `data-modeling.md` | Modelagem de banco de dados, normalização, migrations | Criação de schemas, relações entre entidades |
| **Security Hardening** | `security-hardening.md` | OWASP Top 10, autenticação, autorização, criptografia | Features de segurança, auth, proteção de dados |
| **Telegram Patterns** | `telegram-patterns.md` | Bot API, webhooks, inline keyboards, comandos | Integração com Telegram, chatbots |
| **UX Accessibility** | `ux-accessibility.md` | WCAG 2.1, ARIA, design inclusivo, responsividade | Interfaces de usuário, acessibilidade |

---

## 👥 Mapeamento de Personas

### @architect (Winston) - Arquiteto de Software
**Responsabilidades**: Estrutura, BMAD Fases 1-3, Decisões arquiteturais

**Skills Obrigatórias**:
- bmad-method (Metodologia)
- architecture-patterns (Clean Arch, DDD)
- data-modeling (Schemas, relações)

**Skills Opcionais** (sob demanda):
- async-patterns (se APIs assíncronas)
- security-hardening (se autenticação/autorização)

**Regras Ativadas**: Rule-00, Rule-02, Rule-03, Rule-06, Rule-11, Rule-13

---

### @ux-expert (Sally) - Designer UX/UI
**Responsabilidades**: Design, Acessibilidade, BMAD Fase 4 (parte visual)

**Skills Obrigatórias**:
- ux-accessibility (WCAG, ARIA)
- design-patterns (componentes reutilizáveis)

**Skills Opcionais**:
- bmad-method (entender contexto de negócio)

**Regras Ativadas**: Rule-14 (Documentation as Code)

---

### @dev (James) - Desenvolvedor Full-Stack
**Responsabilidades**: Implementação, Code review, BMAD Fase 4 (código)

**Skills Obrigatórias**:
- async-patterns (I/O não bloqueante)
- test-first (TDD, cobertura)
- design-patterns (código limpo)

**Skills Opcionais** (sob demanda):
- security-hardening (se feature de segurança)
- data-modeling (se migrations de DB)
- telegram-patterns (se bot)

**Regras Ativadas**: Rule-02, Rule-06, Rule-08, Rule-09, Rule-10, Rule-12, Rule-14

---

### @qa (Quinn) - Quality Assurance / Tester
**Responsabilidades**: Validação de Gates, Testes de stress, Segurança

**Skills Obrigatórias**:
- test-first (estratégias de teste)
- security-hardening (testes de segurança)

**Skills Opcionais**:
- async-patterns (testes de retry/timeout)

**Regras Ativadas**: Rule-01, Rule-04, Rule-05, Rule-07, Rule-08, Rule-10

---

## 📊 Matriz de Ativação (Quando Carregar Cada Skill)

| Contexto da Tarefa | Skills Obrigatórias | Regras Aplicáveis |
|--------------------|---------------------|-------------------|
| **Nova História (Planejamento)** | bmad-method | Rule-00 |
| **Autenticação/Login** | security-hardening, async-patterns, test-first | Rule-01, Rule-04, Rule-05, Rule-10 |
| **API REST** | architecture-patterns, async-patterns, test-first | Rule-02, Rule-06, Rule-11 |
| **Multi-tenant** | architecture-patterns, data-modeling, security-hardening | Rule-01, Rule-03, Rule-06 |
| **Interface de Usuário** | ux-accessibility, design-patterns | Rule-14 |
| **Modelagem de Dados** | data-modeling, architecture-patterns | Rule-03 (se multi-tenant) |
| **Integração Telegram** | telegram-patterns, async-patterns, test-first | Rule-02, Rule-08 |
| **Testes** | test-first | Rule-10 |

---

## 🔍 Protocolo de Consumo (Para Agentes)

### Fase 0: Identificação de Skills Necessárias

1. **Ler este README.md** (INDICE-SKILLS)
2. **Identificar contexto da tarefa** (ex: "Implementar autenticação JWT")
3. **Consultar Matriz de Ativação** (quais skills são necessárias?)
4. **Registrar em SKILLS-CONSULTED.md** (memória de longo prazo)

### Fase 1: Carregamento Seletivo

1. **Ler apenas headers/frontmatter** das skills identificadas (~100 tokens cada)
2. **Decidir se precisa do conteúdo completo** (geralmente sim na primeira vez)
3. **Carregar conteúdo completo** apenas das skills ativadas (~3k tokens cada)

### Fase 2: Aplicação

1. **Seguir os padrões** definidos na skill (exemplos ✅ e antipadrões ❌)
2. **Referenciar a skill** ao justificar decisões técnicas
3. **Atualizar SKILLS-CONSULTED.md** se ativar novas skills durante execução

---

## 📝 Template de SKILLS-CONSULTED.md

```markdown
# Skills Consultadas - Historia-XXX

**História**: [Título da História]  
**Data**: 2026-02-04  
**Fase BMAD**: [Business | Methods | Architecture | Design]  
**Persona**: [@architect | @ux-expert | @dev | @qa]

---

## Skills Ativadas

### Metodologia
- **bmad-method** - Metodologia completa BMAD (4 fases)

### Desenvolvimento
- **architecture-patterns** - Clean Architecture, Layered Architecture
- **async-patterns** - I/O não bloqueante, retry logic, timeouts
- **test-first** - TDD, cobertura 80%+

### Especialização
- **security-hardening** - OWASP Top 10, JWT, bcrypt
  - Aplicado: Rule-01 (Security Isolation), Rule-04 (Secrets Vault)

---

## Regras Aplicadas

- **Rule-00**: BMAD Orchestration (Maestro)
- **Rule-01**: Security Isolation
- **Rule-02**: Async Performance
- **Rule-04**: Secrets Vault
- **Rule-06**: Clean Architecture
- **Rule-10**: Test-First

---

## Decisões Técnicas Baseadas em Skills

### Decisão 1: Separação de Camadas (architecture-patterns)
- **Padrão**: Clean Architecture com Router → Service → Repository
- **Justificativa**: Inversão de dependência, facilita testes unitários
- **Arquivo**: Referenciado em `fase-3-architecture.md`

### Decisão 2: Retry com Exponential Backoff (async-patterns)
- **Padrão**: Retry 3x com delays [1s, 2s, 4s]
- **Justificativa**: Resiliência contra falhas temporárias de rede
- **Arquivo**: Implementado em `src/utils/retry-manager.ts`

---

## Próximas Skills a Considerar

- [ ] **data-modeling** - Se precisar criar novas tabelas (Fase 3)
- [ ] **ux-accessibility** - Se criar interface de usuário (Fase 4)

---

**Última Atualização**: 2026-02-04  
**Atualizado por**: @architect (Winston)
```

---

## 🚀 Exemplos Práticos

### Exemplo 1: História de Autenticação JWT

```
Tarefa: Implementar login com JWT

Passo 1: Consultar INDICE-SKILLS
  → Identifico: security-hardening, async-patterns, test-first

Passo 2: Registrar em SKILLS-CONSULTED.md
  → Adiciono as 3 skills + regras aplicáveis

Passo 3: Carregar conteúdo completo
  → Leio security-hardening.md (patterns de JWT, bcrypt)
  → Leio async-patterns.md (timeout de 15s para DB)
  → Leio test-first.md (12 casos de teste mínimos)

Passo 4: Aplicar na implementação
  → Fase 3: Diagrama com JWTManager + Redis
  → Fase 4: Código com bcrypt, refresh tokens, testes E2E
```

### Exemplo 2: História de Modelagem de Dados

```
Tarefa: Criar schema de multi-tenant para empresas

Passo 1: Consultar INDICE-SKILLS
  → Identifico: data-modeling, architecture-patterns, security-hardening (Rule-03)

Passo 2: Registrar em SKILLS-CONSULTED.md
  → Adiciono as 3 skills + Rule-01, Rule-03

Passo 3: Carregar conteúdo completo
  → Leio data-modeling.md (normalização, migrations)
  → Leio architecture-patterns.md (Repository pattern)
  → Leio security-hardening.md (Row-Level Security)

Passo 4: Aplicar na implementação
  → Fase 3: Schema com company_id em todas as tabelas
  → Fase 3: Middleware de tenant isolation
  → Fase 4: Migrations versionadas + testes de isolamento
```

---

## 📏 Métricas de Consumo de Tokens

| Arquivo | Tamanho (tokens) | Quando Ler |
|---------|------------------|------------|
| **INDICE-SKILLS.md** (este arquivo) | ~2k | Sempre (início de história) |
| **Skill Header/Frontmatter** | ~100 | Na identificação (Fase 0) |
| **Skill Completa** | ~3k | Sob demanda (quando ativar) |
| **SKILLS-CONSULTED.md** | ~500 | Sempre (recuperação de estado) |

**Total Médio por História**:
- Fase 0: 2k (índice) + 300 (3 headers) = ~2.3k tokens
- Fase 1-4: 9k (3 skills completas) = ~9k tokens
- **Total**: ~11.3k tokens (vs ~50k se carregar tudo)

**Economia**: ~77% de tokens economizados com consumo sob demanda!

---

## 🔄 Atualização de Skills

### Quando Adicionar Nova Skill

1. Criar arquivo em categoria apropriada (01, 02 ou 03)
2. Adicionar entrada neste INDICE-SKILLS.md
3. Mapear para personas relevantes
4. Atualizar Matriz de Ativação
5. Criar exemplo prático de uso
6. Atualizar `.agent/MANIFESTO.md` se necessário

---

**Versão**: 1.0  
**Data**: 2026-02-04  
**Mantenedor**: Equipe Genesis

# 📝 Chat Log - Decisões e Discussões Importantes

Este arquivo registra decisões técnicas e de negócio tomadas durante conversas com agentes ou equipe. Use-o como memória de longo prazo do projeto.

---

## 🎯 Propósito

O CHATLOG serve para:
- Documentar decisões técnicas que impactam a arquitetura
- Registrar trade-offs aceitos e suas justificativas
- Manter histórico de mudanças de rumo no projeto
- Facilitar onboarding de novos membros da equipe
- Evitar retrabalho ao recuperar contexto após pausas

---

## 📋 Template de Entrada

```markdown
## [DATA] - [TÍTULO DA DECISÃO]

**História**: [historia-XXX ou N/A]  
**Fase BMAD**: [Business | Methods | Architecture | Design | N/A]  
**Participantes**: [Nome do Agente ou Pessoas]

### Contexto
[Explicar a situação que levou à necessidade de decisão]

### Decisão
[O que foi decidido]

### Justificativa
- [Razão 1 com métrica se possível]
- [Razão 2]
- [Razão 3]

### Impacto
- **Positivo**: [O que melhora]
- **Negativo**: [O que complica ou custa]

### Trade-off Aceito
[O que foi sacrificado e por quê valeu a pena]

### Ação Necessária
- [ ] [Tarefa 1]
- [ ] [Tarefa 2]

---
```

---

## 📅 Histórico de Decisões

### Exemplo de Entrada (Delete após criar seu primeiro)

## 2026-02-04 - Escolha de JWT sobre Session Cookies

**História**: historia-003 (Autenticação)  
**Fase BMAD**: Methods  
**Participantes**: @architect (Winston)

### Contexto
O sistema precisa escalar horizontalmente sem depender de sticky sessions no load balancer. Sessões tradicionais em memória não funcionam em ambiente multi-instância.

### Decisão
Implementar autenticação via JWT com refresh tokens armazenados em Redis.

### Justificativa
- **Latência reduzida em 30%**: 200ms → 140ms (eliminação de consultas de sessão ao DB)
- **Escalabilidade horizontal**: Qualquer instância valida o token sem consultar estado compartilhado
- **Microserviços-ready**: Serviços downstream podem validar token sem chamar serviço de auth

### Impacto
- **Positivo**: 
  - Zero sticky sessions necessárias no LB
  - Suporte nativo a microserviços
  - Redução de 40% no uso de DB (sessões deixam de ser persistidas)
  
- **Negativo**:
  - Requer Redis para blacklist de tokens revogados
  - Aumenta payload de request em ~500 bytes (aceitável para nosso caso)
  - Complexidade adicional no gerenciamento de refresh tokens

### Trade-off Aceito
Maior complexidade de infraestrutura (Redis adicional) compensada pela escalabilidade horizontal ilimitada e redução de latência.

### Ação Necessária
- [x] Adicionar Redis ao docker-compose.yml
- [x] Implementar JWTManager em `src/services/jwt-manager.ts`
- [ ] Configurar rotação automática de secrets JWT (a cada 90 dias)
- [ ] Documentar fluxo de renovação de tokens em ARCHITECTURE.md

---

<!-- 
A PARTIR DAQUI, ADICIONE SUAS PRÓPRIAS ENTRADAS
Use o template acima e mantenha ordem cronológica reversa (mais recente primeiro)
-->

---

**Última Atualização**: 2026-02-04  
**Mantenedor**: Equipe Genesis

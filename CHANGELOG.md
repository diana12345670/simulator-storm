# Changelog

Todas as mudancas notaveis do Bot de Simulador serao documentadas aqui.

---

## [1.1.0] - Novembro 2025

### Adicionado
- Novo comando `/alterar-jogador` para substituir jogadores em torneios em andamento
- Suporte completo para substituicao em todos os modos (1v1, 2v2, 3v3, 4v4)
- Atualizacao automatica de permissoes de canal ao substituir jogador
- Notificacao no canal da partida quando ha substituicao
- Documentacao completa (Termos de Servico, Politica de Privacidade, FAQ)

### Corrigido
- Bug na listagem de torneios que nao incluia dados de times
- Mapeamento correto de campos de times no PostgreSQL

---

## [1.0.0] - Novembro 2025

### Adicionado
- Sistema completo de torneios (1v1, 2v2, 3v3, 4v4)
- Geracao automatica de brackets
- Sistema de ranking local e global
- Paineis de ranking ao vivo
- Dashboard web com estatisticas
- Assistente Kaori com IA (OpenAI)
- Sistema de banimento de usuarios e servidores
- Criacao automatica de canais de partida
- Suporte a selecao manual e aleatoria de times
- Sistema de W.O. (Walkover)
- Persistencia hibrida (PostgreSQL + JSON fallback)
- Comandos administrativos para o dono do bot

### Comandos Implementados
- `/simulador1v1`
- `/simulador2v2`
- `/simulador3v3`
- `/simulador4v4`
- `/rank_simu`
- `/setup`
- `/banir_simu`
- `/desbugar`
- `/servidores`
- `/sair_server`
- `/banir_server`

---

## Legenda

- **Adicionado** - Novas funcionalidades
- **Alterado** - Mudancas em funcionalidades existentes
- **Descontinuado** - Funcionalidades que serao removidas
- **Removido** - Funcionalidades removidas
- **Corrigido** - Correcoes de bugs
- **Seguranca** - Correcoes de vulnerabilidades

---

Para sugestoes de novas funcionalidades, entre em contato pelo servidor de suporte!

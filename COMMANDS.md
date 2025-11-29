# Guia de Comandos

Lista completa de comandos disponiveis no Bot de Simulador.

---

## Comandos de Torneio

### /simulador1v1
Cria um torneio no formato 1v1 (duelos individuais).

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| jogo | Nome do jogo | Sim |
| versao | Versao do jogo | Sim |
| modo | Modo/Mapa de jogo | Sim |
| jogadores | Quantidade (4, 8, 16, 32, 64) | Sim |
| premio | Premio do torneio | Nao |

**Exemplo:**
```
/simulador1v1 jogo:Valorant versao:8.0 modo:Ascent jogadores:8 premio:Nitro
```

---

### /simulador2v2
Cria um torneio no formato 2v2 (duplas).

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| jogo | Nome do jogo | Sim |
| versao | Versao do jogo | Sim |
| modo | Modo/Mapa de jogo | Sim |
| jogadores | Quantidade (4, 8, 16, 32, 64) | Sim |
| escolha_times | Aleatorio ou Manual | Sim |
| premio | Premio do torneio | Nao |

**Exemplo:**
```
/simulador2v2 jogo:CS2 versao:Latest modo:Mirage jogadores:8 escolha_times:Manual
```

---

### /simulador3v3
Cria um torneio no formato 3v3 (trios).

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| jogo | Nome do jogo | Sim |
| versao | Versao do jogo | Sim |
| modo | Modo/Mapa de jogo | Sim |
| jogadores | Quantidade (6, 12, 24, 48, 96) | Sim |
| escolha_times | Aleatorio ou Manual | Sim |
| premio | Premio do torneio | Nao |

---

### /simulador4v4
Cria um torneio no formato 4v4 (equipes).

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| jogo | Nome do jogo | Sim |
| versao | Versao do jogo | Sim |
| modo | Modo/Mapa de jogo | Sim |
| jogadores | Quantidade (8, 16, 32, 64) | Sim |
| escolha_times | Aleatorio ou Manual | Sim |
| premio | Premio do torneio | Nao |

---

### /alterar-jogador
Substitui um jogador por outro em um torneio em andamento.

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| jogador_sair | Jogador que sera removido | Sim |
| jogador_entrar | Jogador que entrara | Sim |
| torneio_id | ID do torneio (opcional) | Nao |

**Exemplo:**
```
/alterar-jogador jogador_sair:@PlayerAFK jogador_entrar:@NovoPlayer
```

---

## Comandos de Ranking

### /rank_simu
Exibe o ranking de jogadores.

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| tipo | local ou global | Sim |
| ao_vivo | Criar painel ao vivo | Nao |

**Exemplos:**
```
/rank_simu tipo:local
/rank_simu tipo:global ao_vivo:sim
```

---

## Comandos de Configuracao

### /setup
Configura o cargo que pode criar simuladores no servidor.

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| cargo | Cargo de criador | Sim |

**Exemplo:**
```
/setup cargo:@Organizador
```

---

## Comandos de Moderacao

### /banir_simu
Bane um usuario de participar de simuladores.

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| usuario | Usuario a ser banido | Sim |
| motivo | Motivo do banimento | Nao |

**Exemplo:**
```
/banir_simu usuario:@Cheater motivo:Uso de hacks
```

---

### /desbugar
Tenta corrigir problemas em torneios travados.

**Uso:**
```
/desbugar
```

---

## Comandos do Dono (Restritos)

### /servidores
Lista todos os servidores onde o bot esta.

### /sair_server
Remove o bot de um servidor especifico.

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| server_id | ID do servidor | Sim |

### /banir_server
Bane um servidor de usar o bot.

**Parametros:**
| Parametro | Descricao | Obrigatorio |
|-----------|-----------|-------------|
| server_id | ID do servidor | Sim |
| motivo | Motivo do banimento | Nao |

---

## Botoes de Interacao

Durante os torneios, varios botoes estao disponiveis:

### Painel de Inscricao
- **Entrar** - Inscreve-se no torneio
- **Sair** - Remove sua inscricao
- **Time 1/2/3...** - Escolhe um time (modo manual)
- **Cancelar Simulador** - Cancela o torneio (apenas criador)

### Canal de Partida
- **Time 1 Venceu** - Declara vitoria do Time 1
- **Time 2 Venceu** - Declara vitoria do Time 2
- **W.O.** - Abre menu de Walkover

---

## Dicas de Uso

1. **Sempre configure primeiro**: Use `/setup` antes de criar torneios
2. **Verifique permissoes**: O bot precisa de permissoes adequadas
3. **Use descricoes claras**: Facilita para os jogadores entenderem
4. **Monitore as partidas**: Fique atento aos canais de partida

---

Precisa de ajuda? Consulte a [FAQ](./FAQ.md) ou entre em contato pelo suporte!

# Perguntas Frequentes (FAQ)

Encontre respostas para as duvidas mais comuns sobre o Bot de Simulador.

---

## Configuracao Inicial

### Como adiciono o bot ao meu servidor?
Use o link de convite oficial do bot. Voce precisa ter permissao de "Gerenciar Servidor" para adiciona-lo.

### O que devo fazer primeiro apos adicionar o bot?
Use o comando `/setup` para configurar o cargo que tera permissao para criar simuladores.

### Quais permissoes o bot precisa?
- Gerenciar Canais
- Gerenciar Cargos
- Enviar Mensagens
- Incorporar Links
- Ler Historico de Mensagens
- Criar Convites

---

## Criando Torneios

### Como criar um torneio?
Use um dos comandos de simulador:
- `/simulador1v1` - Para duelos individuais
- `/simulador2v2` - Para duplas
- `/simulador3v3` - Para trios
- `/simulador4v4` - Para equipes de 4

### Qual a diferenca entre selecao "Aleatorio" e "Manual"?
- **Aleatorio**: O bot distribui os jogadores em times aleatoriamente
- **Manual**: Os jogadores escolhem em qual time querem entrar

### Quantos jogadores posso ter em um torneio?
Depende do modo:
- **1v1**: 2, 4, 8, 16, 32 ou 64 jogadores
- **2v2**: 4, 8, 16, 32 ou 64 jogadores
- **3v3**: 6, 12, 24, 48 ou 96 jogadores
- **4v4**: 8, 16, 32 ou 64 jogadores

### O torneio inicia automaticamente?
Sim! Quando todos os jogadores entrarem, o torneio inicia automaticamente e os canais de partida sao criados.

---

## Durante o Torneio

### Como declarar o vencedor de uma partida?
O criador do torneio pode usar os botoes "Time 1 Venceu" ou "Time 2 Venceu" no canal da partida.

### O que e W.O. (Walkover)?
W.O. e quando um jogador ou time nao comparece. Use o botao "W.O." e selecione quem venceu por falta do adversario.

### Como substituir um jogador que nao apareceu?
Use o comando `/alterar-jogador`:
```
/alterar-jogador jogador_sair:@JogadorAusente jogador_entrar:@NovoJogador
```

### Posso cancelar um torneio em andamento?
Sim, o criador pode usar o botao "Cancelar Simulador" no painel principal.

---

## Sistema de Ranking

### Como funciona o ranking?
- Cada vitoria de partida: +10 pontos
- Vitoria do torneio: +100 pontos

### Qual a diferenca entre ranking local e global?
- **Local**: Pontuacao apenas no seu servidor
- **Global**: Pontuacao geral, mas so servidores com 200+ membros contribuem

### Como ver o ranking?
Use o comando `/rank_simu`:
- `/rank_simu tipo:local` - Ranking do servidor
- `/rank_simu tipo:global` - Ranking global

### O que e o painel de ranking ao vivo?
Um painel que atualiza automaticamente mostrando o ranking atual. Use `/rank_simu ao_vivo:sim` para criar um.

---

## Kaori (Assistente IA)

### Quem e a Kaori?
Kaori e a assistente de IA que ajuda a mediar partidas. Ela pode entender mensagens naturais sobre resultados.

### Como usar a Kaori?
No canal da partida, mencione "Kaori" ou diga quem venceu naturalmente. Exemplos:
- "Kaori, ganhamos!"
- "Time 1 ganhou a partida"
- "Perdemos, o outro time levou"

### A Kaori funciona sem internet?
Se a chave da OpenAI nao estiver configurada, a Kaori funciona em modo offline com respostas pre-definidas.

---

## Problemas Comuns

### O bot nao responde aos comandos
1. Verifique se o bot tem as permissoes necessarias
2. Confirme que usou `/setup` para configurar
3. Verifique se voce tem o cargo de criador

### Os canais de partida nao foram criados
Verifique se o bot tem permissao para:
- Gerenciar Canais
- Criar canais na categoria

### Meu ranking nao atualizou
- Rankings atualizam apos finalizacao da partida
- Torneios com menos de 3 participantes nao contam pontos
- Paineis ao vivo atualizam a cada 5 minutos

### O torneio travou
Use o comando `/desbugar` para tentar corrigir problemas ou contate o suporte.

---

## Comandos Administrativos

### Como banir um usuario dos simuladores?
Use `/banir_simu usuario:@Usuario motivo:"Razao do ban"`

### Como ver em quantos servidores o bot esta?
Apenas o dono do bot pode usar `/servidores`

### Como remover o bot de um servidor remotamente?
Apenas o dono do bot pode usar `/sair_server`

---

## Outras Perguntas

### O bot e gratuito?
Sim, todas as funcionalidades sao gratuitas.

### Posso ter multiplos torneios simultaneos?
Atualmente, recomendamos um torneio por vez por servidor para evitar conflitos.

### Os dados sao salvos se o bot reiniciar?
Sim, todos os dados sao salvos em banco de dados persistente.

### Como reportar um bug?
Entre em contato pelo servidor de suporte oficial com detalhes do problema.

---

Nao encontrou sua pergunta? Entre em contato pelo servidor de suporte!

# 🎮 LIGA 4 — Connect 4

> Quatro em linha. Uma estratégia. Um vencedor.

## 📌 Sobre o projeto

**Liga 4** é uma implementação digital do clássico jogo Connect Four (Quatro em Linha), desenvolvida utilizando HTML, CSS e JavaScript puro.

O objetivo é conectar quatro fichas da mesma cor em uma sequência horizontal, vertical ou diagonal antes do adversário.

O jogo oferece partidas contra uma inteligência artificial com três níveis de dificuldade ou partidas entre dois jogadores no mesmo dispositivo.

Sua interface apresenta uma estética tecnológica inspirada em terminais e sistemas computacionais, com cores neon, animações e efeitos sonoros.

## ✨ Funcionalidades

- **Dois modos de jogo:**
  - Contra CPU: enfrente uma inteligência artificial.
  - 2 jogadores: dispute partidas localmente com outra pessoa.
- **Três níveis de dificuldade:**
  - Fácil.
  - Médio.
  - Difícil.
- **Sistema de pontuação:** registra vitórias de cada jogador e empates.
- **Alternância de primeiro jogador:** o jogador inicial muda entre partidas consecutivas.
- **Sistema de desfazer:** permite reverter jogadas anteriores.
- **Detecção automática de vitória:** identifica sequências de quatro fichas.
- **Destaque visual:** as quatro fichas vencedoras recebem uma animação especial.
- **Animação de queda:** as fichas simulam a física de uma peça caindo no tabuleiro.
- **Efeitos sonoros:** sons sintetizados para movimentações, vitórias, derrotas e empates.
- **Música procedural:** trilha sonora gerada diretamente pelo navegador.
- **Controles por teclado:** permite jogar sem depender exclusivamente do mouse.
- **Interface responsiva:** adapta-se a diferentes tamanhos de tela.
- **Suporte a movimento reduzido:** respeita a preferência de acessibilidade do sistema operacional.

## 🕹️ Como jogar

1. Abra o jogo no navegador.
2. Escolha entre jogar contra a CPU ou contra outro jogador.
3. Caso escolha a CPU, selecione o nível de dificuldade.
4. Escolha uma das sete colunas do tabuleiro.
5. Sua ficha será inserida na coluna e cairá até a posição disponível mais baixa.
6. Alterne as jogadas com o adversário.
7. Conecte quatro fichas da sua cor para vencer!

### 🎯 Objetivo

Conseguir alinhar quatro fichas consecutivas da mesma cor em qualquer uma das seguintes direções:

- Horizontal.
- Vertical.
- Diagonal crescente.
- Diagonal decrescente.

Se todas as posições do tabuleiro forem preenchidas sem que nenhum jogador consiga formar uma sequência de quatro fichas, a partida termina em empate.

## 🎮 Controles

### Mouse e toque

| Ação | Função |
|---|---|
| Clicar em uma coluna | Inserir uma ficha |
| Passar o cursor sobre uma coluna | Visualizar a posição selecionada |

### Teclado

| Tecla | Função |
|---|---|
| ← | Selecionar coluna anterior |
| → | Selecionar próxima coluna |
| Enter | Inserir ficha |
| ↓ | Inserir ficha |
| Espaço | Inserir ficha |
| 1–7 | Selecionar e jogar diretamente em uma coluna |
| N | Iniciar nova partida |
| U | Desfazer jogada |

## 🤖 Inteligência artificial

A CPU utiliza o algoritmo **Minimax com poda Alpha-Beta** para analisar possíveis jogadas e escolher movimentos estrategicamente vantajosos.

O algoritmo avalia diferentes configurações do tabuleiro, considerando possibilidades de vitória, ameaças adversárias e posições favoráveis.

### Níveis de dificuldade

| Dificuldade | Profundidade | Comportamento |
|---|---:|---|
| Fácil | Variável | Prioriza vitórias imediatas, considera bloqueios e introduz aleatoriedade |
| Médio | 4 | Analisa possibilidades futuras com Minimax |
| Difícil | 6 | Analisa um número maior de jogadas futuras |

### Critérios de avaliação

A inteligência artificial considera:

- Possibilidades de formar quatro fichas.
- Possibilidades de vitória imediata.
- Necessidade de bloquear sequências adversárias.
- Controle da coluna central.
- Formação de sequências de duas e três fichas.
- Posições estratégicas no tabuleiro.

A busca utiliza poda Alpha-Beta para reduzir a quantidade de posições que precisam ser analisadas.

## 🏆 Sistema de pontuação

O placar acompanha três categorias:

| Indicador | Descrição |
|---|---|
| Jogador 1 | Quantidade de vitórias do primeiro jogador |
| Jogador 2 | Quantidade de vitórias do segundo jogador ou CPU |
| Empates | Quantidade de partidas terminadas sem vencedor |

O botão **Zerar placar** reinicia os contadores.

O botão **Nova partida** reinicia o tabuleiro, preservando o placar acumulado.

## 💻 Tecnologias utilizadas

- **HTML5:** estrutura e elementos do jogo.
- **CSS3:** interface, cores, animações e responsividade.
- **JavaScript:** lógica de jogo, gerenciamento de estado e inteligência artificial.
- **Web Audio API:** criação de música e efeitos sonoros sintetizados.

O projeto não utiliza frameworks ou bibliotecas externas.

## 🚀 Como executar

O jogo funciona diretamente em navegadores modernos, sem instalação de dependências.

### Execução local

1. Baixe ou clone o repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo em um navegador moderno.
4. Escolha o modo de jogo e comece a partida!

```bash
git clone <URL_DO_REPOSITORIO>
cd <NOME_DO_REPOSITORIO>
```

Em seguida, abra o arquivo `index.html`.

## 🎨 Identidade visual

O projeto utiliza uma interface de inspiração cyberpunk, com elementos visuais de terminais e sistemas digitais.

**Paleta de cores:**

- 🔵 Ciano: jogador 1.
- 🩷 Magenta: jogador 2.
- 🟢 Verde: mensagens de status.
- 🔷 Azul-escuro: tabuleiro e painéis.
- ⚫ Preto: plano de fundo.

As fichas possuem efeitos de iluminação, gradientes e animações para proporcionar uma experiência visual mais dinâmica.

## 📂 Estrutura do projeto

```text
LIGA-4/
└── index.html
```

Todo o projeto está concentrado em um único arquivo HTML, contendo:

- Estrutura da interface.
- Estilização CSS.
- Lógica do jogo.
- Algoritmo de inteligência artificial.
- Sistema de pontuação.
- Controles de teclado.
- Sistema de áudio.

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

---

**LIGA 4 — CONNECT4.EXE**

`> WAITING FOR PLAYER...`

`> CONNECT FOUR TO WIN.`

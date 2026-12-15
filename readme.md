# Super Trunfo (Python)

Implementação em linha de comando do clássico jogo de cartas **Super Trunfo** com temática de carros esportivos, desenvolvido em Python como projeto de algoritmos.

## Sobre o Projeto

O jogo utiliza um baralho de 8 cartas de carros, embaralhadas e distribuídas igualmente entre dois participantes. A cada rodada, o jogador da vez escolhe um atributo para comparar com a carta do adversário. Quem tiver o maior valor vence a rodada e acumula as cartas disputadas até que um dos lados fique sem cartas.

### Funcionalidades

- **Dois modos de jogo:**
  - **Jogador vs Computador (`1`):** você enfrenta a máquina, que escolhe os atributos aleatoriamente nos turnos dela.
  - **Jogador vs Jogador (`2`):** dois jogadores alternam escolhas no mesmo terminal.
- **Sistema de empate (Monte):** em caso de valores iguais, as cartas da rodada ficam acumuladas no monte e são entregues ao vencedor da próxima disputa.
- **Histórico de vitórias:** ao final de cada partida, o vencedor (`Jogador 1` ou `Jogador 2`) é registrado automaticamente no arquivo `ranking.txt`.

## Baralho e Atributos

Cada carta possui um nome e três atributos numéricos comparáveis:

| Carta | 1 - Velocidade | 2 - Tanque | 3 - Ano |
| :--- | :---: | :---: | :---: |
| Ferrari F40 | 324 | 120 | 1987 |
| Bugatti Chiron | 420 | 100 | 2016 |
| Porsche 911 | 310 | 64 | 1964 |
| McLaren P1 | 350 | 72 | 2013 |
| Lamborghini Aventador | 350 | 90 | 2011 |
| Nissan GT-R | 315 | 74 | 2007 |
| Ford Mustang | 250 | 61 | 1964 |
| Chevrolet Camaro | 290 | 72 | 1966 |

## Pré-requisitos

- **Python 3.x** instalado.
- Nenhuma biblioteca externa é necessária (utiliza apenas o módulo padrão `random`).

## Como Executar

1. Clone ou baixe este repositório para a sua máquina.
2. No terminal, acesse a pasta do projeto e execute:

```bash
python3 segundo_projeto_de_algoritimos.py
```

*(No Windows, você pode usar `python segundo_projeto_de_algoritimos.py`.)*

## Como Jogar

1. Ao iniciar o programa, escolha o modo de jogo digitando `1` (Jogador vs Computador) ou `2` (Jogador vs Jogador).
2. O **Jogador 1** inicia escolhendo o número do atributo da sua carta atual (`1` para Velocidade, `2` para Tanque ou `3` para Ano).
3. O vencedor da rodada recolhe as cartas disputadas (e qualquer carta acumulada no monte) e passa a ter o direito de escolher o atributo na rodada seguinte.
4. A partida termina quando um dos jogadores fica com `0` cartas, e o resultado é salvo em `ranking.txt`.

## Estrutura de Arquivos

```text
.
├── segundo_projeto_de_algoritimos.py   # Código principal do jogo
└── ranking.txt                         # Gerado automaticamente ao fim das partidas
```

# Desafio — Movimentando as Peças do Xadrez

Projeto base em **Python** para validar e executar movimentos legais das peças de xadrez no **terminal**.
Foco: **movimentação das peças** (não inclui xeque/xeque-mate, roque, en passant, relógio).

## Requisitos
- Python 3.10+

## Como executar
```bash
# 1) (opcional) criar venv
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2) Rodar o jogo em modo CLI
python -m chess.cli
```

## Como jogar (CLI)
- O tabuleiro é mostrado a cada turno.
- Digite movimentos no formato: `e2 e4` (origem e destino, separados por espaço).
- Comandos úteis: `help`, `board`, `quit`/`exit`.
- Capturas são automáticas quando o destino possui peça adversária.
- Regras implementadas:
  - Torre, Bispo, Dama: movimentos deslizantes com bloqueio.
  - Cavalo: "L" (pula peças).
  - Rei: 1 casa em qualquer direção.
  - Peão: avanço 1; avanço duplo a partir da posição inicial; captura diagonal.
- Regras **não implementadas** (ficam como evolução/TODO):
  - Xeque/xeque-mate, roque, en passant, promoção (atualmente apenas movimenta até a última fileira).

## Estrutura
```
chess/
  __init__.py
  board.py
  pieces.py
  game.py
  cli.py
README.md
```
- `pieces.py`: classes de peças e sua lógica de movimentos.
- `board.py`: representação do tabuleiro (8x8), utilitários e renderização.
- `game.py`: controle de turno, validação de jogadas e aplicação de movimentos.
- `cli.py`: interface de linha de comando.

## Teste rápido
- Início padrão (brancas embaixo). Tente:
  - `e2 e4`
  - `e7 e5`
  - `g1 f3`
  - `b8 c6`

## Dicas para o README da entrega
No seu repositório do GitHub, inclua:
- Como instalar/rodar
- Escopo do trabalho (o que foi implementado)
- Prints do terminal (opcional)
- Roadmap/TODO

---

> **Autor:**  Rith Deivdi Carvalho Pereira   
> **Disciplina:** Desafio Movimentando as Peças do Xadrez  
> **Prazo:** 31/10/2025
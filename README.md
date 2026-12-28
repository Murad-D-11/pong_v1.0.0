# Pong

Two-player Pong built with Python's Turtle module, as a high school culminating project (May 2024).

**[Portfolio write-up](https://dashdamirovmurad.com/projects.html#pong)** on my website.

| Title screen | In play |
|---|---|
| ![Title screen](docs/pong-title.png) | ![A rally](docs/pong-game.png) |

## Run

Needs only Python 3 (Turtle is part of the standard library).

```bash
python main.py
```

## Controls

| Key | Action |
|---|---|
| `W` / `S` | Player 1 up / down |
| `↑` / `↓` | Player 2 up / down |
| `S` on the title screen | Start |
| `I` on the title screen | Instructions |
| `P` | Pause or resume |
| `R` | Reset, or restart after a win |
| `L` | Leave |

First to 7 points wins. The ball speeds up with each paddle hit, up to a cap.

## Layout

| Path | Contents |
|---|---|
| `main.py` | Screens and game loop |
| `Classes/arena.py` | Centre line and circle |
| `Classes/ball.py` | Ball movement and speed |
| `Classes/paddles.py` | Paddles |
| `Classes/controls.py` | Held-key tracking |
| `Classes/scoreboard.py` | Score |

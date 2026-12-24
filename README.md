# Hi, I'm Lauro

A programmer looking to make the world better with good software.

## Gambit: 3D chess in the browser

**[▶ Play it now](https://lauroasr.github.io/gambit/)** · [Read the code](https://github.com/lauroasr/gambit)

Play the computer, or send a friend a link. It runs on phones and desktops, in English and Portuguese, with nothing to install and no account.

<a href="https://lauroasr.github.io/gambit/"><img src="images/gambit-classic.jpg" width="49%" alt="Gambit's classic style: gold and black pieces on a green marble board"></a> <a href="https://lauroasr.github.io/gambit/"><img src="images/gambit-magic.jpg" width="49%" alt="Gambit's witchcraft style: wizards and dragons on a purple board, among floating candles"></a>

What is interesting under the hood:

- **Online play without a game server.** The invite link carries a secret. Both devices derive an AES-GCM key from it and exchange encrypted game states through public message brokers.
- **Its own chess engine.** An alpha-beta search with three levels runs in a Web Worker, so the board stays smooth while the computer thinks.
- **No 3D model files.** Every piece, board and texture is generated in code with three.js.
- **Checked before every release.** Lint and unit tests must pass before a change goes live, and browser tests include a real online game between two players.

Built with TypeScript, three.js and Vite.

<div align="center">

<img src="assets/net-tic-tac-toe-banner.svg" alt="Net Tic-Tac-Toe — a Java socket game between a client and server" width="100%" />

<br />

[![Play the demo](https://img.shields.io/badge/WATCH_GAMEPLAY-Tic--Tac--Toe-247F86?style=for-the-badge&logo=youtube&logoColor=white)](https://raw.githubusercontent.com/atandritC/Project-Demos/main/Tic-Tac-Toe.gif)

<br />

`JAVA` &nbsp; · &nbsp; `TCP SOCKETS` &nbsp; · &nbsp; `CONSOLE GAME`

</div>

<br />

> **The idea** &nbsp; A small networked Tic-Tac-Toe game that uses a Java TCP socket to pass numbered moves between a console client and a server. The client plays **X**; the server plays **O**.

## ◈ Explore

<div align="center">

| &nbsp;01&nbsp; **The game** | &nbsp;02&nbsp; **Message flow** | &nbsp;03&nbsp; **Run locally** | &nbsp;04&nbsp; **Current scope** |
|:---:|:---:|:---:|:---:|
| [How it plays](#how-it-plays) | [How the connection works](#the-client-server-flow) | [Start a game](#run-locally) | [Implementation notes](#implementation-notes) |

</div>

## How it plays

This project pairs one Java client with one Java server. The client connects to the server on port `8080` and enters a square number from **1–9**. The server applies the client’s move as X, prompts its own operator for an O move, and sends that square back. Both programs keep and print a copy of the board.

```text
 1 | 2 | 3
---+---+---
 4 | 5 | 6
---+---+---
 7 | 8 | 9
```

The game checks rows, columns, and diagonals for a winning line. Its command-line interface uses only the Java standard library; no external packages or build tool are required.

## The client-server flow

The client and server exchange Java `int` values over a TCP connection. A normal turn sends a selected square from the client to the server, then sends the server’s selected square back to the client. The server owns the listening socket; the client currently connects to `localhost`.

```mermaid
sequenceDiagram
  participant C as Client (X)
  participant S as Server (O)
  C->>S: Connect to localhost:8080
  loop Until a player wins
    C->>C: Display board and read square 1–9
    C->>S: Send client square as int
    S->>S: Apply X move and check for a win
    S->>S: Read server operator's O move
    S->>C: Send server square as int
    C->>C: Apply O move and check for a win
  end
  S-->>C: Send win signal when client wins
  C-->>S: Send win signal when server wins
```

The wire protocol is deliberately minimal and tied to these two programs. It does not include a separate lobby, player matchmaking, or a text-based `row,col` message format.

## Run locally

You need a JDK with `javac` and `java` available in your terminal.

1. Clone the project and compile both classes:

   ```sh
   git clone https://github.com/atandritC/Net-Tic-Tac-Toe.git
   cd Net-Tic-Tac-Toe
   javac Server.java Client.java
   ```

2. In one terminal, start the server. It waits for one client on port `8080` and prompts the server-side player for moves:

   ```sh
   java Server
   ```

3. In a second terminal on the same machine, start the client:

   ```sh
   java Client
   ```

Enter a square number when prompted. The client currently connects to `localhost:8080`, and the server port is set directly in `Server.java`. To play across two machines, the client connection address must be changed to the server machine’s reachable IP address, and the server’s port must be reachable through the network firewall.

## Implementation notes

| File | Role |
|---|---|
| `Server.java` | Opens the port, accepts a client, manages the server-side board and move, and checks winning lines. |
| `Client.java` | Connects to the server, reads the client’s move, displays the board, and handles win signals. |

The server and client each maintain their own board state. For this learning project, they exchange square numbers and special integer win signals rather than sending a full board snapshot after every move.

### Current scope

- The server accepts one client and also acts as the second player.
- Port `8080` and the client’s `localhost` address are hard-coded.
- Input is read as an integer; malformed text can end the program with an exception.
- Square bounds are checked, but occupied-square moves are not handled with a full retry-and-resynchronize flow.
- Draw detection and disconnect recovery are not complete game states in the current implementation.

This keeps the code small enough to follow while making clear which areas would need work before treating it as a robust multiplayer game.

## Built with

**Language:** Java<br />
**Networking:** `java.net.ServerSocket`, `java.net.Socket`<br />
**Input and protocol:** Java I/O streams, `DataInputStream`, `DataOutputStream`<br />
**Interface:** Console

---

<div align="center">

**Net Tic-Tac-Toe** · A compact exercise in sockets, turn-taking, and shared game state.

</div>

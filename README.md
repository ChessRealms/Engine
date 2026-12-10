# ChessRealms.Engine

[![NuGet](https://img.shields.io/nuget/v/ChessRealms.Engine.svg)](https://www.nuget.org/packages/ChessRealms.Engine)

A .NET 10 library for standard chess rules. Generate legal moves, play them
using board coordinates or algebraic notation, exchange games as PGN, and save
a game with its history so a player can resume it later.

## Quick start

Add the package to your .NET 10 project.

```sh
dotnet add package ChessRealms.Engine
```

```csharp
using ChessRealms.Engine;

var game = new ChessGame();
game.MakeMove(CoordinateMove.Parse("e2e4")); // A player moves a piece on the board.
game.MakeSanMove("e5");                     // A player enters a move as text.
game.MakeSanMove("Nf3");

string pgn = PgnGame.FromGame(game).ToPgn();
// The movetext after the headers is "1. e4 e5 2. Nf3 *".
```

## Play and inspect moves

| Task | API | Behavior |
| --- | --- | --- |
| Show the board and available moves | `GetPiece(square)`, `CopyBoardTo(buffer)`, `GetLegalMoves()` | Read one square, copy all 64 squares, or get a read-only snapshot of legal moves for the side to play. |
| Play a move from board coordinates | `MakeMove(move)` | Checks the move against the position. `CoordinateMove.Parse("e2e4")` checks syntax only. Promotions require a piece suffix, such as `a7a8n`. |
| Preview or display a move in standard algebraic notation (SAN) | `TryParseSan(text, out move)`, `FormatSan(move)` | Resolve text to a legal move or generate its canonical label. Both use the position **before** the move and leave it unchanged. |
| Play SAN immediately | `MakeSanMove(text)` | Resolves and applies the move in one call, avoiding the second legal-move search in `ParseSan` followed by `MakeMove`. |

Both move entry points return `MoveResult.None` on rejection and leave the game
unchanged. On success, `MoveResult` describes the move, including capture, check
or mate. Read `game.Outcome` for the game result, winner and finish reason.
See the [SAN guide](https://github.com/ChessRealms/Engine/blob/main/docs/san.md)
for canonical spellings, error handling and buffer-based formatting.

## Choose a game format

| Format | Use it for | What survives loading |
| --- | --- | --- |
| **FEN** | Set up a puzzle or display a position | Board, side to move, castling rights, en passant target and move counters. `ChessGame.FromFen(game.ToFen())` starts a fresh history with one occurrence of that position. |
| **PGN** | Exchange a game with another chess application | Tags, starting position, mainline moves and declared result. Replay rebuilds history and undo. A result such as `1-0` can describe resignation while the replayed board still has legal moves. |
| **Versioned JSON** | Save and resume a game in your application | Initial FEN, played moves and any successful draw claim, including its reason and optional intended move. Restoration rebuilds repetition counts, outcome and undo. |

**Import PGN for play.** The overload below returns both the immutable document
and the game built during validation, using a single replay. Use
`PgnGame.Parse(pgn)` when you only need the document. Calling `ToGame()` on
that document later replays the moves again.

```csharp
PgnGame document = PgnGame.Parse(pgn, out ChessGame replay);
```

PGN import accepts one game with canonical SAN. Comments, annotations and
variations produce a structured diagnostic through `PgnGame.TryParse`.
For export, use `ToPgn()` for a string or `WriteTo(writer)` to write directly
to a `TextWriter`. See the [PGN guide](https://github.com/ChessRealms/Engine/blob/main/docs/pgn.md).

**Restore JSON for play.** Use `FromRecordJson` to validate and restore the
game in one replay. Choose `GameRecord.Deserialize(json)` when you need an
immutable record. Passing that record to `ChessGame.FromRecord` replays it again.

```csharp
string json = GameRecord.Serialize(game.ExportRecord());
ChessGame restored = ChessGame.FromRecordJson(json);
```

## Browse history and explore variations

A ply is one move by either player. In the quick-start game, ply 0 is the
starting position and ply 3 is the position after `Nf3`.

| Task | API | What it reads or changes |
| --- | --- | --- |
| Display a move counter | `game.PlyCount` | Reads the count directly. `game.History.Count` would construct a snapshot of the entire line. |
| Show the board at one ply | `game.GetFenAtPly(ply)` | Formats and caches just that position. Use `game.ToFen()` for the current position, or `TryFormatFenAtPly` to write into your own character buffer. |
| Display the full move list | `game.History` | Read the snapshot once and iterate over its moves, flags and before/after FEN strings. |
| Explore a continuation | `game.Clone()` | Creates an independent game with history and repetition counts. Play moves on the clone to keep the original line. |
| Take back a move | `game.UndoMove()` | Restores the previous position, repetition count and outcome. Returns false when there is no move to undo. |

## Rules and scope

- Standard play includes castling, en passant, all four promotion choices,
  checkmate and stalemate.
- Threefold repetition and the 50-move rule allow a draw claim. Use
  `AvailableDrawClaims` for the current position or `GetAvailableDrawClaims(move)`
  for an intended move. A successful `ClaimDraw(reason, move)` ends the game
  while leaving that move unplayed.
- Fivefold repetition and the 75-move rule end the game automatically. Checkmate
  takes precedence on the final move. Dead-position detection covers bare kings,
  a single bishop or knight against a bare king, and bishops-only positions
  where all bishops occupy squares of the same color.

The package focuses on standard board play. AI search, UCI, Chess960, clocks
and tournament services are outside its scope. The
[game API guide](https://github.com/ChessRealms/Engine/blob/main/docs/game-rules-api.md)
covers FEN validation and rule boundaries. The
[repetition guide](https://github.com/ChessRealms/Engine/blob/main/docs/repetition.md)
explains how the engine identifies repeated positions.

## Release highlights

| Version | Consumer-facing additions |
| --- | --- |
| **1.0.0** | Legal board play, FEN, game outcomes, draw claims, history, undo and cloning. |
| **1.1.0** | Immutable game records and versioned JSON persistence, including successful draw claims. |
| **1.2.0** | Canonical SAN, mainline PGN with diagnostics, direct JSON restoration and FEN lookup by ply. |

## Repository and development

The public API lives in `ChessRealms.Engine`. The repository also includes a
console game, perft runner, benchmarks and tools for the internal bitboard and
magic attack tables. To build the package from source, use the SDK pinned in
`global.json` and run from the repository root.

```sh
dotnet restore ChessRealms.Engine.slnx --locked-mode
dotnet build ChessRealms.Engine.slnx -c Release --no-restore
dotnet test ChessRealms.Engine.slnx -c Release --no-build --filter "TestCategory!=Deep"
dotnet pack src/ChessRealms.Engine/ChessRealms.Engine.csproj -c Release --no-build
```

See the [contribution guide](https://github.com/ChessRealms/Engine/blob/main/CONTRIBUTING.md)
for validation and opt-in deep perft tests. The
[benchmark guide](https://github.com/ChessRealms/Engine/blob/main/docs/performance.md)
describes how to compare replay paths, FEN queries, SAN and managed allocations.

# TrashAnimal

A real-time multiplayer card game: a .NET 10 game engine, an ASP.NET Core REST + SignalR API, and a React/TypeScript browser client.

## Screenshots

<table>
  <tr>
    <td align="center" width="70%">
      <img src="docs/media/monitor-dark-theme.webp" width="720" alt="TrashAnimal desktop UI in dark theme">
      <br>
      <sub><b>Desktop</b> — dark theme</sub>
    </td>
    <td align="center" width="30%">
      <img src="docs/media/mobile-light-theme.webp" width="320" alt="TrashAnimal mobile UI in light theme">
      <br>
      <sub><b>Mobile</b> — light theme</sub>
    </td>
  </tr>
</table>

## How to play

New to TrashAnimal? [HOW_TO_PLAY.md](HOW_TO_PLAY.md) walks through creating or joining a lobby, taking a turn, every token and card, scoring, and how to read the game board.

## What's inside

| Project | Description |
|---|---|
| `TrashAnimal` | Core game rules, turn structure, card effects, and scoring. Also builds as a console CLI for local play. |
| `TrashAnimal.Api` | ASP.NET Core REST API and SignalR hubs for lobbies and game sessions (in-memory). |
| `TrashAnimal.Web` | React 19 + TypeScript + Vite client with a typed API/SignalR services layer. |
| `TrashAnimal.Tests` / `TrashAnimal.Api.Tests` | xUnit tests for domain logic and API contracts. |

## Running locally

Prerequisites: [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and Node.js/npm.

Start the API:

```powershell
dotnet run --project TrashAnimal.Api
```

Start the web client in a second terminal:

```powershell
npm --prefix TrashAnimal.Web install
npm --prefix TrashAnimal.Web run dev
```

Then open <http://localhost:5173/TrashAnimal/>. The API runs at <http://localhost:5080>, with interactive docs at <http://localhost:5080/scalar/v1>.

## Tests

```powershell
dotnet test
npm --prefix TrashAnimal.Web run test:run
```

## Documentation

- [HOW_TO_PLAY.md](HOW_TO_PLAY.md) — player-facing rules and game-board guide
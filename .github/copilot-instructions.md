# Copilot Workspace Instructions

## Required development checklist

- [ ] `dotnet build SocOps/SocOps.csproj`
- [ ] `dotnet test` (if tests exist)
- [ ] `dotnet format` / lint and fix any analyzer warnings
- [ ] `dotnet run --project SocOps/SocOps.csproj`

## What this repo is

A .NET 10 Blazor WebAssembly social bingo game workshop app.
Players answer icebreaker prompts and mark bingo squares to win.

## Key commands

```bash
cd SocOps
dotnet build SocOps.csproj
dotnet run --project SocOps.csproj
```

## Main structure

- `Components/` — game UI components
- `Services/` — game state and rules
- `Data/Questions.cs` — bingo prompts
- `Pages/` — routable app pages
- `wwwroot/css/app.css` — utility CSS classes

## Conventions

- Keep rendering in components and game logic in services
- Use `PascalCase` for public C# members and component names
- Prefer event callbacks over direct DOM manipulation

## Useful references

- `README.md` — repo overview and quick start
- `workshop/GUIDE.md` — lab workflow and tasks
- `.solutions/` — completed checkpoint examples
- `.github/agents/` — existing agent definitions
- `.github/prompts/` — workspace prompt files

## Note

App launches by default on `http://localhost:5166`.

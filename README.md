🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops

A social bingo playground for live event mixers, built with **Blazor WebAssembly**.

> Turn networking prompts into a fun, interactive game for teams and events.

🎮 **[Play the Game](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)** • 📚 **[View Lab Guide](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/)**

---

## 🚀 Why this project matters

Soc Ops is designed to make event networking easy and playful.
Participants scan a bingo board, ask each other questions, and aim to complete a row by finding people who match the card prompts.

Ideal for:

- icebreakers at conferences
- team-building sessions
- workshop and classroom activations

---

## ✨ Key benefits

- **Playable in the browser** with Blazor WebAssembly
- **Reusable Razor components** for game board, modal, and screen UI
- **Clear state design** in `SocOps/Services`
- **Editable question set** in `SocOps/Data/Questions.cs`
- **Ready for GitHub Pages** deployment from `main`

---

## 🧩 Features

- responsive bingo board UI
- dynamic question cards
- game rules and match detection
- modal game summary and play controls
- lightweight client-side architecture

---

## ▶️ Try it locally

```bash
cd SocOps
dotnet run
```

Open the URL shown by the command to play.

---

## 🛠 Build

```bash
cd SocOps
dotnet build
```

---

## 📁 Project structure

- `SocOps/Program.cs` — app startup and service registration
- `SocOps/App.razor` — main app shell
- `SocOps/Components/` — reusable UI components
- `SocOps/Pages/` — page wrappers and navigation
- `SocOps/Services/` — game logic and shared state
- `SocOps/Models/` — bingo data models
- `SocOps/Data/Questions.cs` — game questions
- `SocOps/wwwroot/css/app.css` — global styling

---

## 🧠 Workshop support

This repository also includes learning content for the GitHub Copilot Agent Lab:

- `workshop/` — offline lab content
- `README.es.md` — Spanish version
- `README.pt_BR.md` — Portuguese version

---

## ℹ️ Notes

- Prefer editing the main `SocOps/` project rather than the example `.solutions/` folders.
- The repository is intended for learning, prototyping, and UX-focused Blazor game development.
- GitHub Pages deploys automatically on push to `main`.

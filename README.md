# 🧠 Modular Prompt Architecture

**A system for building structured, reusable GPT prompts.**  
Modular Prompt Architecture (MPA) lets you design prompts using interchangeable components—so you can scale, test, and evolve your AI workflows without chaos.

Built for solo builders, teams, and anyone serious about AI prompt design.

---

## 🔧 What This Is

Modular Prompt Architecture (MPA) is a framework for constructing GPT prompts from discrete modules:

- **Personas** — Define the AI’s role and mindset  
- **Clarifiers** — Shape the task (refine, critique, simplify, etc.)  
- **Tone Rules** — Control style, sentence structure, and formatting  
- **Output Types** — Lock the structure (markdown, CSV, table, etc.)

Instead of crafting messy one-off prompts, MPA lets you compose them like LEGO bricks.

---

## 📦 Folder Structure

```
modular-prompt-architecture/
├── modules/
│   ├── persona/
│   ├── clarifier/
│   ├── tone_rules/
│   └── output/
├── examples/
│   └── bad_vs_upgraded.md
├── tools/
│   └── improve_prompt.md
├── .gitignore
└── README.md
```

---

## 🧠 Why Modular?

Most prompts fail because they:

- Combine tone, intent, and structure haphazardly  
- Can’t be reused or extended easily  
- Get overwritten or lost when scaled to teams

Modular prompts fix that. They can be:

- Versioned  
- A/B tested  
- Swapped in and out  
- Shared across roles, apps, and environments

---

## 🛠️ How To Use

### 1. Choose Your Modules

- Select a `persona` (e.g., coach, researcher, critic)  
- Add a `clarifier` (e.g., explain, condense, translate)  
- Choose a `tone rule` (e.g., calm, poetic, terse)  
- Pick an `output format` (e.g., markdown, JSON)

### 2. Combine Into a Master Prompt

Concatenate your selections into one instruction set:

```
[persona/default.txt]  
[clarifier/refine.txt]  
[tone_rules/calm.txt]  
[output/markdown.txt]
```

### 3. Paste Into GPT and Run It

Copy the full combined prompt and paste it into ChatGPT.  
This will run your structured instruction set exactly as intended.  
Try different combinations and log results in the `examples/` folder.

---

## 🧰 Prompt Improvement Engine

Included in `/tools/improve_prompt.md`, this system lets GPT analyze and upgrade flawed prompts by:

- Diagnosing common issues  
- Rebuilding them using modular components  
- Returning both versions side-by-side with an explanation

Use this to debug your own prompts or improve client-facing ones.

---

## 📊 See It In Action

Check [`examples/bad_vs_upgraded.md`](./examples/bad_vs_upgraded.md) for real transformations using this architecture.

---

## 🔮 Expansion Ideas

- Add `/runtime/` modules for GPT version control  
- Build config-based prompt builders  
- Convert into LangChain prompt templates  
- Use with Copilot or VS Code extensions

---

## 👤 Created By

**Daniel** — GPT systems builder and structured prompt engineer.  
This project is part of a public toolkit to demonstrate intentional prompt design for AI workflows.

---

> No license applied. Use for learning, consulting, or internal workflows.

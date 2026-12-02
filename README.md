<p align="center">
  <img src="assets/banner.webp" width="820" alt="Gabriel Delboni Dias. AI Engineer and Forward Deployed Engineer. From customer problem to production system. Projects: Belíssima (aFill), Íris, Nyx. Open to Germany and the Netherlands.">
</p>

I build LLM systems and stay with them until they run in production: agents with tool calling, structured output, guardrails and evals. My base is backend (Java and Spring Boot, TypeScript, Python). I study Cybersecurity at FATEC Americana, which shapes how I handle prompt injection and personal data in agents.

Based in Brazil. Open to AI Engineer and Forward Deployed Engineer roles in Germany and the Netherlands.

🌐 **English** · [Português](README.pt-BR.md)

## Projects

### Belíssima · aFill

My day job: an AI product running in production for aFill's customers. The code is private. My part goes from the customer's problem to the system that serves them.

### Íris · public soon

- **Problem:** a personal assistant is only useful if it knows your routine and can act in your apps, and only safe if it never acts on its own.
- **System:** an assistant built on Claude that manages tasks, routines and coding projects. Every action that creates, changes or deletes something waits for a click.
- **Status:** the text-based core is in review. Voice comes next. The repository opens when that phase closes.

### [Nyx](https://github.com/G-Delboni/nyx)

- **Problem:** coding agents finish or get stuck while you look elsewhere, and delegating to them without review is a risk.
- **System:** a Windows tray app in Tauri 2, Rust and React. It follows Claude Code sessions through hooks, shows the week's usage, speaks its alerts, and delegates work in steps.
- **Result:** human approval by construction. The model only proposes actions, and the core only acts after a click.

## How I work

**Customer problem → System → Production**

1. **Customer problem.** I start with the people who have the problem and write down what "working" means for them.
2. **System.** I build the smallest agent that solves it, with strict tools, cost and personal-data guards, and evals that run offline in CI.
3. **Production.** I ship it, watch the real conversations, and turn each failure into a new eval case.

## More code

- **[agente-whatsapp-ia](https://github.com/G-Delboni/agente-whatsapp-ia)**: WhatsApp assistant on the Anthropic API, in Python and FastAPI. Hand-written agent loop, prompt caching, guards and an offline eval suite. Also extracts invoices and receipts into structured data with per-field confidence.
- **[AITaskAssistant](https://github.com/G-Delboni/AITaskAssistant)** (Lume): Java 21 and Spring AI with Gemini. The model turns natural language into a structured command, and the Java code owns the business rules.
- **[SpringAiFinancial](https://github.com/G-Delboni/SpringAiFinancial)**: personal finance assistant with Spring AI tool calling and speech-to-text.
- **[yoru](https://github.com/G-Delboni/yoru)**: local personal organizer. FastAPI and SQLite server, with an offline-first Android app in Kotlin.

## Stack

- **AI:** Anthropic API (Claude), Google Gemini, Spring AI, tool calling, structured output, prompt caching, evals, guardrails
- **Backend:** Java, Spring Boot, TypeScript, Node.js, Python, FastAPI, PostgreSQL
- **Testing and tooling:** JUnit, Vitest, pytest, Playwright, Docker, GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/gabriel-delboni-dias) · [Portfolio](https://www.gabrieldelboni.com.br)

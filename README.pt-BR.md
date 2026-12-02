<p align="center">
  <img src="assets/banner.webp" width="820" alt="Gabriel Delboni Dias. AI Engineer e Forward Deployed Engineer. Do problema do cliente ao sistema em produção. Projetos: Belíssima (aFill), Íris, Nyx. Disponível para Alemanha e Holanda.">
</p>

Construo sistemas com LLMs e fico com eles até rodarem em produção: agentes com tool calling, saída estruturada, guardrails e evals. Minha base é backend (Java e Spring Boot, TypeScript, Python). Estudo Cibersegurança na FATEC Americana, o que orienta como trato prompt injection e dados pessoais em agentes.

Moro no Brasil. Disponível para vagas de AI Engineer e Forward Deployed Engineer na Alemanha e na Holanda.

🌐 [English](README.md) · **Português**

## Projetos

### Belíssima · aFill

Meu trabalho: um produto de IA rodando em produção para os clientes da aFill. O código é privado. Minha parte vai do problema do cliente ao sistema que o atende.

### Íris · pública em breve

- **Problema:** uma assistente pessoal só é útil se conhece a sua rotina e age nos seus apps, e só é segura se nunca age sozinha.
- **Sistema:** uma assistente construída sobre o Claude que cuida de tarefas, rotinas e projetos de programação. Toda ação que cria, muda ou apaga algo espera um clique.
- **Estado:** o núcleo por texto está em revisão. A voz vem depois. O repositório abre quando essa fase fechar.

### [Nyx](https://github.com/G-Delboni/nyx)

- **Problema:** agentes de código terminam ou travam enquanto você olha para outro lado, e delegar a eles sem revisão é um risco.
- **Sistema:** um aplicativo de bandeja para Windows em Tauri 2, Rust e React. Acompanha as sessões do Claude Code por hooks, mostra o uso da semana, fala os avisos e delega o trabalho em etapas.
- **Resultado:** aprovação humana por construção. O modelo só propõe ações, e o núcleo só age depois de um clique.

## Como eu trabalho

**Problema do cliente → Sistema → Produção**

1. **Problema do cliente.** Começo pelas pessoas que têm o problema e escrevo o que "funcionar" significa para elas.
2. **Sistema.** Construo o menor agente que resolve, com ferramentas estritas, guardas de custo e de dados pessoais, e evals que rodam offline no CI.
3. **Produção.** Coloco no ar, acompanho as conversas reais e transformo cada falha em um novo caso de eval.

## Mais código

- **[agente-whatsapp-ia](https://github.com/G-Delboni/agente-whatsapp-ia)**: atendente de WhatsApp sobre a API da Anthropic, em Python e FastAPI. Laço de agente escrito à mão, cache de prompt, guardas e uma suíte de evals offline. Também extrai notas fiscais e recibos para dados estruturados, com confiança por campo.
- **[AITaskAssistant](https://github.com/G-Delboni/AITaskAssistant)** (Lume): Java 21 e Spring AI com Gemini. O modelo transforma linguagem natural em um comando estruturado, e o código Java é dono das regras de negócio.
- **[SpringAiFinancial](https://github.com/G-Delboni/SpringAiFinancial)**: assistente de finanças pessoais com tool calling do Spring AI e transcrição de voz.
- **[yoru](https://github.com/G-Delboni/yoru)**: organizador pessoal local. Servidor FastAPI e SQLite, com app Android em Kotlin offline-first.

## Stack

- **IA:** API da Anthropic (Claude), Google Gemini, Spring AI, tool calling, saída estruturada, cache de prompt, evals, guardrails
- **Backend:** Java, Spring Boot, TypeScript, Node.js, Python, FastAPI, PostgreSQL
- **Testes e ferramentas:** JUnit, Vitest, pytest, Playwright, Docker, GitHub Actions

## Contato

[LinkedIn](https://www.linkedin.com/in/gabriel-delboni-dias) · [Portfólio](https://www.gabrieldelboni.com.br)

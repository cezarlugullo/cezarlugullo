# Cezar Lugullo

**Full stack developer.** I build product features end to end: backend, frontend, desktop app and the release pipeline that ships them.

I came to programming through science: as a marine biologist, from my undergraduate studies through my master's, I worked with ecological data and statistical analyses in R, and started writing scripts to make that work reproducible. I still care most about clarity, traceability and things that can be verified.

---

## Prosa · local-first meeting notes for Windows

[Website](https://cezarlugullo.github.io/prosa/) · [Download](https://github.com/cezarlugullo/prosa/releases/latest) · [Changelog](https://cezarlugullo.github.io/prosa/changelog/)

Records and transcribes meetings on the user's own computer, then completes their notes with a summary, decisions and tasks linked to the minute they were said. Built on the open-source [Vibe](https://github.com/thewh1teagle/vibe) (MIT); I've added 600+ commits since May 2026.

- **Desktop:** Tauri (Rust) + React/TypeScript + Tailwind.
- **On-device speaker recognition** in a Rust crate I wrote.
- **Self-hosted hub in Rust** that serves the update feed and keeps shared projects in sync; the app installs only updates signed with the project key.
- **Operations:** daily encrypted backups with a weekly restore test, structured JSON logs, health checks, numbered migrations.
- **Releases:** 22 public releases with SHA-256 checksums; CI checks the site's links, accessibility and SEO on every publish.

<sub>The app's source is private; the public repo hosts releases and documentation.</sub>

## Product engineering on a SaaS platform · private codebase

Full stack on a PHP platform: database, backend, UI, deployment and tests. ~760 commits since January 2026.

**Across the stack:** PHP controllers and models · UI components and screens in JavaScript/CSS · Python services for the MCP integration · Docker-based deployment · Playwright end-to-end tests.

Highlights:

- An **OAuth 2.1 authorization server** built end to end, from its tables to the consent screen: PKCE, refresh-token rotation, revocation and client registration, so AI assistants can connect to the platform through **MCP**.
- **Connected apps** management: users see which apps have access, with an audit trail and revocation.
- An **AI generation pipeline** with fallback across model providers, streaming and a per-phase audit trail.
- **Document data extraction** with LLMs, where each extracted field links back to its place in the source document.
- **Team and permissions:** invitations that carry each member's actual permissions.
- **End-to-end testing** with Playwright and an automated QA agent.

---

## Stack

**Languages:** TypeScript · JavaScript · PHP · Rust · Python  
**Frontend & desktop:** React · Tailwind · Vite · Tauri  
**Backend & infra:** Node.js · Docker · OAuth 2.1 · MCP  
**Testing:** Playwright  
**AI:** LLM APIs (OpenAI, Anthropic, Gemini) · Whisper

## Contact

[LinkedIn](https://www.linkedin.com/in/cezar-araujo-7206a2195/)

<details>
<summary>🇧🇷 Versão em português</summary>

# Cezar Lugullo

**Desenvolvedor full stack.** Construo funcionalidades de produto de ponta a ponta: backend, frontend, app desktop e o processo de release que as entrega.

Entrei na programação pela ciência: como biólogo marinho, da graduação ao mestrado, trabalhei com dados ecológicos e análises estatísticas em R, e comecei a escrever scripts para tornar esse trabalho reproduzível. Continuo prezando clareza, rastreabilidade e o que pode ser verificado.

## Prosa · notas de reunião locais para Windows

[Site](https://cezarlugullo.github.io/prosa/) · [Baixar](https://github.com/cezarlugullo/prosa/releases/latest) · [Novidades](https://cezarlugullo.github.io/prosa/changelog/)

Grava e transcreve reuniões no próprio computador e completa as notas com resumo, decisões e tarefas ligadas ao minuto em que foram ditas. Construído sobre o [Vibe](https://github.com/thewh1teagle/vibe) (MIT), com mais de 600 commits meus desde maio de 2026.

- **Desktop:** Tauri (Rust) + React/TypeScript + Tailwind.
- **Reconhecimento de quem falou**, no próprio computador, num crate Rust que escrevi.
- **Hub próprio em Rust**, que serve o feed de atualizações e sincroniza projetos compartilhados; o app só instala atualizações assinadas com a chave do projeto.
- **Operação:** backup diário criptografado com teste semanal de restauração, logs JSON estruturados, health check e migrações numeradas.
- **Releases:** 22 versões públicas com checksums SHA-256; a CI confere links, acessibilidade e SEO do site a cada publicação.

<sub>O código do app é privado; o repositório público traz as versões e a documentação.</sub>

## Engenharia de produto numa plataforma SaaS · código privado

Full stack numa plataforma PHP: banco de dados, backend, interface, deploy e testes. Cerca de 760 commits desde janeiro de 2026.

**Em todas as camadas:** controllers e models em PHP · componentes e telas em JavaScript/CSS · serviços Python para a integração MCP · deploy com Docker · testes de ponta a ponta com Playwright.

Destaques:

- **Servidor de autorização OAuth 2.1** feito de ponta a ponta, das tabelas à tela de consentimento: PKCE, rotação de refresh token, revogação e registro de clientes, para conectar assistentes de IA à plataforma via **MCP**.
- **Apps conectados:** o usuário vê quem tem acesso, com trilha de auditoria e revogação.
- **Pipeline de geração com IA**, com fallback entre provedores, streaming e auditoria por fase.
- **Extração de dados de documentos** com LLM, com cada campo apontando para o trecho de origem.
- **Equipe e permissões:** convites que levam as permissões reais de cada membro.
- **Testes de ponta a ponta** com Playwright e um agente de QA automatizado.

</details>

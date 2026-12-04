# ServerDeck
https://github.com/JMBT666/servermanager/blob/main/.gitignore/ServerDeck%20Setup%200.1.0.exe
**Enterprise Multi-Server Linux VPS Management, Cloud Automation & Static Blog Platform.**

ServerDeck is an all-in-one desktop control plane built for sysadmins, DevOps engineers, and digital publishers. It combines an encrypted local credential vault, multi-tab SSH terminal, SFTP Monaco code editor, real-time server telemetry, 1-click LEMP/WordPress provisioning, and a multi-tenant static blog engine powered by Cloudflare Pages.

## Key Features

- **Zero-Knowledge Local Security Vault**: Encrypts SSH credentials and API tokens locally using **AES-256-GCM** with **Argon2id** key derivation, auto-lock timer, TOFU host key verification, and a redacted Security Audit Trail.
- **Multi-Tab Terminal & SFTP Code Editor**: Interactive multi-tab SSH terminal powered by `xterm.js` alongside a full-featured SFTP file manager with an integrated **Monaco Editor** (`Ctrl+S` remote save).
- **Real-Time Telemetry & 1-Click Installer**: Live CPU, RAM, disk, network I/O, and open port diagnostics over SSH, plus automated provisioning for Docker, Nginx, Node.js, MySQL, Redis, and Python.
- **Cloudflare DNS & WordPress LEMP Deployer**: Manage Cloudflare DNS zones/records directly, quick-point records to active VPS IPs, and deploy WordPress on LEMP with automated Certbot SSL.
- **Multi-Tenant Static Blog Engine (Cloudflare Pages)**:
  - **5-Step Guided Project Wizard** with multi-domain (`1:N`) Cloudflare zone validation.
  - **20 Curated Editorial Themes** with AI-assisted niche/language matching.
  - **AI Auto-Post & Quality Gate** with SHA-256 deduplication and prompt-injection defense.
  - **SEO & Dofollow Backlink Manager** with IndexNow submission and disavow export.
  - **Strict Legal Gating**: Blocks production builds unless all 5 required legal pages are published and free of placeholders.
  - **Fail-Safe Batch Parallel Deploy**: Compile immutable static artifacts and deploy across multiple projects/domains concurrently.
- **AI Ops Assistant**: Diagnose server logs, generate Nginx configurations, and craft bash scripts directly inside your workflow.

## Tech Stack

- **Desktop & Runtime**: Electron 34, Node.js, TypeScript
- **Frontend**: React 19, Vite, Tailwind CSS, Lucide Icons, `i18next` (EN/ID)
- **Editors & Terminals**: Monaco Editor, `@xterm/xterm`
- **Backend & Security**: `ssh2`, `better-sqlite3`, `hash-wasm` (Argon2id), `zod`
- **Testing & Packaging**: Vitest, `electron-builder` (Windows NSIS & MSI)

## Getting Started

```bash
# Install dependencies
npm install

# Run in development mode
npm run dev

# Run unit tests
npm test

# Build & package Windows installer
npm run pack:nsis
```

## License

MIT

<div align="center">

# Olá, sou o Marcos Linces 👋
### **Android & Fullstack Systems Engineer • Linces Dev Estúdio de Aplicações**

[![Portfólio Interativo](https://img.shields.io/badge/🚀_ACESSAR_MEU_PORTFÓLIO_INTERATIVO-10B981?style=for-the-badge&logo=googlechrome&logoColor=051B11)](https://marcospalinces.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcos-paulo-augsten-linces-4b6889153/)
[![E-mail](https://img.shields.io/badge/Contato-171B24?style=for-the-badge&logo=minutemailer&logoColor=10B981)](mailto:marcoslinces@outlook.com)

</div>

---

👨‍💻 Especialista em ecossistemas móveis modernos (**Kotlin 2.0+, Jetpack Compose, Material Design 3 e Offline-First**) e na modernização de sistemas corporativos de missão crítica (**Java & XML**), unindo arquitetura de ponta a ponta com **Spring Boot 3**, **PostgreSQL**, **Cloudflare Workers & Cloudflare R2 (S3-compatible)**, **Docker + Coolify**, **GitHub Actions CI/CD**, **painéis Headless CMS em React / Next.js & TypeScript** e desenvolvimento acelerado via **Engenharia Agêntica no Google Antigravity**.

### 🌐 Experiência Interativa no GitHub Pages
Não veja apenas código estático — explore os ecossistemas em execução! Meu portfólio interativo (PT/EN) apresenta **ambiente de demonstração ao vivo 24/7**, **comparativos visuais Antes vs. Depois**, **arquitetura multi-camadas navegável** e **pré-visualização das interfaces em tela cheia**:

👉 **[Clique aqui para explorar o Portfólio Completo (`marcospalinces.github.io`)](https://marcospalinces.github.io/)**

---

## 🧪 Testar Ecossistema ao Vivo (Demo para Recrutadores)

O ecossistema **Pilgrim E-commerce** opera 24/7 em infraestrutura real com ambiente **Sandbox/Demo 100% isolado da Produção** para avaliação técnica imediata:

| Ação Rápida | Acesso Direto | Descrição |
| :--- | :--- | :--- |
| 💻 **1. Abrir CMS Demo** | [**Acessar CMS Demo (Login 1 clique como Convidado) ↗**](https://pilgrim-cms-demo.marcospalinces.workers.dev) | Autentica em 1 clique no perfil `DEMO_VIEWER` (`org-demo`), sem expor credenciais no bundle frontend. |
| 📱 **2. Baixar APK Demo** | [**Download Direto `Pilgrim Demo` (`app-demo-release.apk` • ~15 MB) ↓**](https://raw.githubusercontent.com/MarcosPALinces/ComposeStore-Kit-Preview/main/APK-Preview/app-demo-release.apk) | Download imediato (`com.composestore.app.demo`) conectado à API Demo. *Build pré-Play Store ainda sem assinatura oficial da conta de desenvolvedor — autorize fontes desconhecidas no Android.* |
| 🌐 **3. Testar App no Navegador** | [**Abrir Emulador Web Sob Demanda ↗**](TODO_EMULATOR_URL) <!-- TODO_EMULATOR_URL: substituir pela URL do emulador web (Appetize/ similar) --> | Teste interativo do aplicativo Android direto pelo navegador, sem precisar instalar o APK. |
| 🩺 **4. Status da API Demo** | [**Consultar Healthcheck `/health` (JSON) ↗**](https://api-demo.135-148-205-131.sslip.io/health) | Validação em tempo real da API Spring Boot + conexão ativa com o PostgreSQL da Demo. |

### 🛡️ Arquitetura de Isolamento: Produção vs. Demo Pública
- **Bancos PostgreSQL Fisicamente Isolados:** O ambiente do cliente piloto (`org-piloto`) e o ambiente público de recrutadores (`org-demo`) operam em containers e bases PostgreSQL independentes gerenciados via **Docker + Coolify** (Traefik + SSL automático).
- **Cloudflare R2 Separado & Bloqueio de Upload Binário:** Em Produção, o CMS realiza upload direto para um bucket dedicado no **Cloudflare R2** (API compatível com S3) + backups criptografados a cada 6h. Na Demo (`APP_DEMO_MODE=true`), a API bloqueia uploads externos (`403 Forbidden`) e serve uma **Galeria Curada** em alta resolução para segurança e controle estrito de custos.
- **Auto-Healing Horário (`@Scheduled`):** Um job agendado na API Demo restaura automaticamente o catálogo padrão de tecnologia, banners e cupons a cada **1 hora cheia**, mantendo o ambiente sempre limpo após testes de visitantes (rota desativada por política `fail-closed` em Produção).

### 🗺️ Roadmap do Ecossistema Pilgrim E-commerce
- **`v1.0 Live` (Atual):** Infraestrutura 24/7 em produção (Docker + Coolify, PostgreSQL, Cloudflare Workers & R2, GitHub Actions CI/CD → GHCR), CMS *Pilgrim App Studio* (Server-Driven UI + OMS) e App Android Offline-First com flavors `prod` e `demo` isolados.
- **`v1.1 Pagamentos, Frete & Google Auth`:** Integração final homologada com Mercado Pago (PIX dinâmico + Cartão tokenizado client-side), cotação logística de frete/CEP e Google Sign-In em produção.
- **`v1.2 E-commerce Web`:** Loja Web com SSR/ISR em **Next.js / React** consumindo a mesma API monolito multi-canal + nova aba *Pilgrim Web Studio* no CMS.

---

### 📂 Destaques dos Projetos
* **📱 Pilgrim E-commerce Omnichannel:** App Android 100% Jetpack Compose + Room (Offline-First) sincronizado com painel administrativo Web CMS (React 19 / Next.js Architecture + Cloudflare Workers), API Spring Boot 3 (OMS), PostgreSQL e Cloudflare R2.
* **🏢 DataMobile Enterprise (Antes vs. Depois):** Refatoração profunda de sistema legado (Java/XML) para Material Design 3, integrando biometria facial local com **ONNX Runtime (Edge AI)** operando 100% offline.

---

### 🛠️ Conhecimento Técnico & Stacks em Produção

| Camada | Tecnologias & Práticas |
| :--- | :--- |
| **📱 Android & Mobile** | **Kotlin 2.0+**, **Jetpack Compose**, **Material Design 3**, **Room (Offline-First)**, Product Flavors (`prod` / `demo`), Clean Architecture & UDF, Coroutines & StateFlow, Dagger Hilt, Type-Safe Navigation, **ONNX Edge AI**, Java & XML Views. |
| **⚡ Backend, Dados & DevOps** | **Spring Boot 3** (Kotlin/Java 21), Spring Data JPA, **PostgreSQL 16** (Flyway Migrations), OMS State Machine, **Cloudflare R2 (S3-compatible API)**, **Docker + Coolify** (Traefik SSL), **GitHub Actions CI/CD** (GHCR + Deploy Webhooks). |
| **💻 Frontend Web & Edge** | **React 19**, **Next.js Architecture**, **TypeScript**, **Tailwind CSS**, **Cloudflare Workers**, Vite, `@dnd-kit` (Drag & Drop), Simulador Mobile Live, Dashboards Executivos (BI). |
| **🤖 Engenharia Agêntica** | **Google Antigravity IDE**, **Gemini & Claude**, Orquestração de Subagentes em Monorepo Virtual, Governança Multi-Repositório, TDD & Validação Fullstack Assistida por IA. |

<br>

<div align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-3DDC84?style=flat-square&logo=jetpackcompose&logoColor=051B11" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Android_SDK_35-3DDC84?style=flat-square&logo=android&logoColor=051B11" alt="Android" />
  <img src="https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers_&_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers & R2" />
  <img src="https://img.shields.io/badge/Docker_+_Coolify-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker + Coolify" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/React_19_/_Next.js-0EA5E9?style=flat-square&logo=react&logoColor=051B11" alt="React & Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Google_Antigravity-10B981?style=flat-square&logo=google&logoColor=051B11" alt="Google Antigravity" />
</div>

# Jeason Steven Campos Briceño — Frontend Developer

Caracas, Venezuela (100% remoto) · [Tu Correo Electrónico] · +58 [Tu Teléfono] · [github.com/JeasonCB](https://github.com/JeasonCB) · linkedin.com/in/[TuUsuario]

## Resumen Profesional
Programador Frontend orientado a rendimiento, especializado en **React 19, Next.js 16 y Tailwind CSS 4**. Integro **Cloud** (Supabase, Vercel) e **IA generativa** (Gemini, LangChain, Gemma *on-device*) sobre interfaces de alta concurrencia. Multiplataforma comprobada **Web + Móvil nativo** (Expo SDK 55). Enfocado en reducir *TTI/LCP* (métricas de tiempo hasta interactivo y de pintado del contenido principal) para plataformas escalables y **EdTech**.

## Experiencia

**Ingeniero Frontend & Rendimiento Gráfico — `musmart.co`** · *Sep 2025 — Presente*  
`Next.js 16` · `React 19` · `Three.js/WebGL` · `Framer Motion` · `Supabase SSR` · `Expo SDK 55`
- **Three.js + InstancedMesh + Object Pool**: *Draw Calls* (instrucciones CPU→GPU) reducidos de **1,200 a <85/frame**, sosteniendo **60 FPS** sin degradación térmica.
- **Web Workers** (hilos en segundo plano): –**51.8% TBT** (Total Blocking Time) al desacoplar el paradigma imperativo de Three.js del ciclo declarativo de React.
- *i18n* con `next-intl`, suite **Vitest + Testing Library**, exportadores **PDF/Excel** (`@react-pdf/renderer`, `jsPDF`, `exceljs`) y dashboards **Recharts**.
- Extendí la plataforma a **app nativa iOS/Android/Web** (React Native 0.83 + expo-router v6) con **Gemma on-device** vía `react-native-litert-lm` y voz nativa.

**Frontend Cinemático — `Bodabar`** · *May — Ago 2025* · `HTML5` · `CSS3` · `Intersection Observer`
- **LCP a 1.2 s** vía `translate3d` + `requestAnimationFrame`, **erradicando Layout Thrashing** (recálculo costoso de geometría).
- *Single-file* sin frameworks **<53 KB** con tipografía, layout responsivo y animaciones complejas.

**Frontend & Integrador IA — `zeroAgency`** · *Dic 2025 — Presente* · `Astro 5` · `React 19` · `Tailwind 4` · `Supabase` · `Gemini API` · `LangChain`
- *Code-splitting* + *island architecture*: **–30% FCP** (First Contentful Paint).
- **Gemini API** (`@google/genai`) vía **LangChain**: **+40%** retención de sesión.
- **Supabase BaaS** (Auth + RLS + SSR + JWT): **–200 ms** de latencia en consultas relacionales.

## Proyectos Destacados
- **Bella Macchina ERP** — Next.js 16 + SWR + Socket.io + Zustand: 8 módulos departamentales en tiempo real, **RBAC** y **multi-divisa** *white-label* configurable desde `super-admin`.
- **Bots Cambiarios** — Next.js 15 + Supabase RLS + Dash Blockchain: checkout cripto end-to-end (HD wallet único, 3 confirmaciones), **AES-256-GCM**, geo-restricción y *cron jobs* en **Vercel Edge**.
- **Scrapper USD-USDT** — Go + Docker: microservicio de tasas que alimenta a mis frontends financieros con baja latencia y *failover* multi-fuente.

## Educación
**Estudiante de Organización y Sistemas — IUDAG** · *Abril 2026 (proyectos de grado en ejecución)*. Procesamiento automatizado de datos con Python e indicadores de gestión lógica.

## Habilidades Técnicas
- **Frontend & Gráficos:** React 19, Next.js 16 (App Router, RSC, SSR/SSG), React Native + Expo SDK 55, Astro 5, Tailwind 4, TypeScript 5, WebGL, **Three.js (InstancedMesh)**, Framer Motion, Radix UI.
- **Performance:** Web Workers, Intersection Observer, *Memory Pooling*, *code-splitting*, `requestAnimationFrame`, Turbopack, *hardware-accelerated CSS*.
- **Estado / Datos:** TanStack Query, SWR, Zustand, React Hook Form + Zod, Socket.io-client, Axios + JWT.
- **Testing:** Vitest, Testing Library, MSW, happy-dom, Vitest-Cucumber (BDD).
- **Cloud / Backend:** Supabase (Auth/RLS/SSR), Vercel (Edge + Cron), Render, Docker, NestJS, PostgreSQL + Prisma, AWS S3, EAS Build.
- **IA:** Gemini API (`@google/genai`), LangChain, Google AI Studio, **Gemma on-device** (`react-native-litert-lm`).

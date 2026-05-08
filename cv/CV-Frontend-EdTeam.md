# Jeason Steven Campos Briceño

**Caracas, Venezuela (Modalidad 100% Remota)**  
[Tu Correo Electrónico Profesional] · +58 [Tu Número de Teléfono]  
[github.com/JeasonCB](https://github.com/JeasonCB) · linkedin.com/in/[TuUsuario]

---

## RESUMEN PROFESIONAL

Programador Frontend orientado a rendimiento con especialización determinista en el ecosistema **React 19, Next.js 16 y Tailwind CSS 4**. Experiencia demostrable en la integración de plataformas **Cloud** (Computación en la nube) y modelos de **Inteligencia Artificial** (LLMs — Grandes Modelos de Lenguaje) para optimizar interacciones asíncronas de usuario. Capacidad multiplataforma comprobada en **Web** (Next.js / Astro) y **Móvil nativo** (React Native + Expo SDK 55). Enfocado en la reducción del *Time to Interactive* (TTI — métrica que mide el tiempo en milisegundos hasta que una página es completamente interactiva) y en la creación de interfaces de alta concurrencia adaptadas a infraestructuras web escalables y plataformas **EdTech** (Tecnología Educativa).

---

## EXPERIENCIA PROFESIONAL Y ARQUITECTURA WEB

### Ingeniero de Frontend & Rendimiento Gráfico — Plataforma `musmart.co`
*Septiembre 2025 — Presente* · `Next.js 16` · `React 19` · `Three.js` · `Framer Motion` · `Supabase SSR`

- **Arquitecté el motor de renderizado** de la interfaz integrando el núcleo de **Three.js** dentro del ecosistema **Next.js 16 (App Router)**, reemplazando la manipulación secuencial del DOM (Document Object Model — estructura lógica de un documento HTML) por un *pipeline* (tubería de procesamiento) de aceleración por hardware basado en **WebGL**.
- **Implementé el patrón arquitectónico Object Pool** (Piscina de objetos — técnica de retención en memoria para evitar el recolector de basura) y el uso estricto de **InstancedMesh**, logrando reducir los *Draw Calls* (Llamadas de instrucción de la CPU a la GPU) de un pico teórico de **1,200** a un límite sostenido **inferior a 85 llamadas por fotograma**. Esto paralelizó el cálculo de vértices en más de **1,024 núcleos lógicos**, asegurando una fluidez ininterrumpida de **60 FPS** (Fotogramas por segundo) sin degradación térmica del dispositivo cliente.
- **Aislé la ingesta de datos asíncronos** y algoritmos de estado empleando **Web Workers** (hilos de ejecución aislados en segundo plano), reduciendo el *Total Blocking Time* (TBT — tiempo total de bloqueo del hilo principal) en un **51.8%** al erradicar la colisión de estado entre el paradigma imperativo de Three.js y el ciclo de vida declarativo de React.
- **Diseñé el sistema de internacionalización (i18n)** con `next-intl` y máquinas de estados *Hero → Form* para flujos progresivos, sostenido por una suite de pruebas **Vitest + Testing Library + happy-dom** que garantiza cero regresión sobre componentes críticos.
- **Implementé exportadores documentales** (`@react-pdf/renderer`, `jsPDF`, `exceljs`) y dashboards analíticos con **Recharts** sobre el panel administrativo SSR, integrando Supabase SSR para sesión segura del lado servidor y firmas presignadas de **AWS S3** para activos privados.
- **Extendí la plataforma a una app nativa multiplataforma** (iOS, Android, Web) con **React Native 0.83 + Expo SDK 55 + expo-router v6**, embebiendo modelos de IA *on-device* mediante `react-native-litert-lm` (Gemma) y reconocimiento de voz nativo `expo-speech-recognition`.

### Desarrollador Frontend Cinemático — Plataforma `Bodabar`
*Mayo 2025 — Agosto 2025* · `HTML5` · `CSS3 avanzado` · `Intersection Observer API`

- **Diseñé la arquitectura de interfaz** para una experiencia web cinemática de alta resolución, implementando técnicas de intersección de observadores (Intersection Observer API) para la carga diferida (*lazy loading*) de activos multimedia pesados.
- **Reduje el Largest Contentful Paint (LCP** — tiempo de renderizado del contenido visual más grande en pantalla**)** a **1.2 segundos** mediante la aceleración por hardware de transformaciones CSS (`transform: translate3d`) y la sincronización de animaciones complejas atadas al scroll utilizando `requestAnimationFrame`, **erradicando el Layout Thrashing** (recálculo repetitivo y costoso de la geometría de la página por el navegador).
- **Entregué un *single-file* HTML/CSS** sin frameworks que cubre tipografía, layout responsivo y animaciones complejas en **menos de 53 KB**, demostrando dominio de fundamentos sin dependencia de librerías.

### Desarrollador Frontend & Integrador IA — `zeroAgency`
*Diciembre 2025 — Presente* · `Astro 5` · `React 19 + Next.js` · `Tailwind 4` · `Supabase` · `Gemini API`

- **Desarrollé arquitecturas de interfaz de usuario escalables** utilizando **React 19 / Astro 5.9** y JavaScript (ES2024+), reduciendo el tiempo de carga del *First Contentful Paint* (FCP — tiempo exacto en milisegundos que tarda el navegador en renderizar el primer elemento visual) en un **30%** mediante técnicas de partición de código (*code-splitting*) e *island architecture*.
- **Integré flujos de Inteligencia Artificial generativa** utilizando **Gemini API** (`@google/genai`) a través del framework **LangChain**, automatizando el procesamiento asíncrono de consultas y optimizando la retención de sesión en un **40%**.
- **Gestioné la arquitectura de backend como servicio** (BaaS — infraestructura de base de datos alojada en la nube) mediante **Supabase** (Auth + PostgreSQL + RLS + SSR), asegurando la autenticación criptográfica integral con JWT y disminuyendo la latencia de las consultas relacionales en **200 milisegundos**.
- **Despliegue continuo** sobre **Vercel** con `@vercel/analytics` para Core Web Vitals en producción.

---

## PROYECTOS ADICIONALES DESTACADOS

### `Bella Macchina ERP` — Frontend Corporativo Multi-departamento
`Next.js 16` · `React 19` · `Tailwind 4` · `SWR` · `Socket.io` · `Zustand` · `React Hook Form + Zod` · `MSW`

- Construí **8 módulos departamentales** aislados (Sales, Cashier, Finance, Delivery, Warehouse, Purchases, Admin, Auth) con **sincronización en tiempo real** vía **SWR + Socket.io**, eliminando la necesidad de refresco manual y previniendo la sobrecarga de red para métricas y catálogos.
- **Sistema multi-divisa** (BCV / BCV EUR / Binance) configurable por entorno y por panel `super-admin` con persistencia en `localStorage`, habilitando modo demo *white-label* para presentaciones comerciales.
- **Control de Acceso Basado en Rol (RBAC)** sobre Supabase Auth con inyección global de JWT por interceptor Axios y *mocking* de red mediante **MSW** para entornos de prueba aislados.

### `Bots Cambiarios` (Dash E-commerce) — Plataforma de Pago Cripto
`Next.js 15` · `Turbopack` · `Supabase RLS` · `React Email + Resend` · `Dash Blockchain`

- Flujo *end-to-end* de checkout con **pago en criptomoneda Dash**, **dirección HD única por compra**, verificación blockchain con **3 confirmaciones mínimas** y validación de monto exacto (±0.1%).
- **Encriptación AES-256-GCM** sobre todas las API keys, **geo-restricción** (VE / CO), *rate limiting* (5 req/15 min) y **emails transaccionales** con React Email + Resend.
- **Vercel Edge Functions + Cron jobs** para entrega automatizada diferida 24 h post-pago, con dashboards de auditoría y *security alerts*.

### `Scrapper USD-USDT` — Microservicio de apoyo a Frontend
`Go` · `Docker`

- Microservicio dockerizado de scraping de tasas **USD/USDT** consumido por mis frontends financieros (ERP y E-commerce) para mostrar precios en tiempo real con baja latencia y *failover* multi-fuente.

---

## EDUCACIÓN

### Estudiante de Organización y Sistemas — Instituto Universitario de Administración y Gerencia (IUDAG)
*Abril 2026 (Proyectos de grado en ejecución)*

- Especialización académica en **procesamiento automatizado de datos con Python**, ergonomía algorítmica de interfaces humanas e indicadores de gestión lógica, desarrollando competencias analíticas transferibles a la ingeniería de software estructural.

---

## HABILIDADES TÉCNICAS

- **Core Frontend & Gráficos:** React 19, Next.js 16 (App Router, RSC, SSR/SSG), React Native 0.83, Expo SDK 55 (expo-router v6), Astro 5, Tailwind CSS 4, TypeScript 5, JavaScript (ES2024+), WebGL, **Three.js crudo, InstancedMesh**, Framer Motion, Radix UI / shadcn-style, DaisyUI.
- **Optimización de Navegador:** Web Workers, Intersection Observer API, CSS Hardware Acceleration, Memory Pooling, *code-splitting*, *lazy loading*, `requestAnimationFrame`, Turbopack.
- **Estado, Datos & Formularios:** TanStack React Query, SWR, Zustand, React Hook Form + Zod, Socket.io-client, Axios, JWT (`jwt-decode`).
- **Testing & QA:** Vitest, Testing Library, MSW, happy-dom, Vitest-Cucumber (BDD).
- **Infraestructura & Backend:** Supabase (Auth + RLS + SSR), Node.js, NestJS, PostgreSQL + Prisma, Google Cloud, **Vercel (Edge Functions, Cron)**, Render, Docker, EAS Build.
- **Inteligencia Artificial:** Gemini API (`@google/genai`), LangChain, Google AI Studio, **Gemma on-device** (`react-native-litert-lm`).
- **i18n & Documentos:** `next-intl`, `@react-pdf/renderer`, `jsPDF`, `exceljs`, Recharts, `country-flag-icons`, `libphonenumber-js`.

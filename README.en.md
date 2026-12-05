## Naiara Bedin

**Software Developer · Flutter (Android & iOS) · Payments (TEF/POS) · IoT**

🇧🇷 [Português](README.md) · 🇺🇸 English

I build Flutter apps that work with real hardware: Android POS terminals,
self-service kiosks, smart lockers and BLE/MQTT devices, with payments
working end to end. I take them from requirements and architecture to
native Android integrations in Java, Node.js APIs, store releases and
production support.

[Portfolio](https://nrbedin.github.io) ·
[LinkedIn](https://www.linkedin.com/in/naiara-bedin/) ·
[Résumé (PDF, Portuguese)](https://nrbedin.github.io/cv/Curriculo_Naiara_Bedin.pdf)

### Featured projects

| Project | What it shows | Stack |
| --- | --- | --- |
| [**pos_payment_kit**](https://github.com/nrbedin/pos_payment_kit) | One Dart payment API for Android POS terminals, with a native Java adapter per gateway and shared rules for concurrency, timeouts and errors. The example app uses a layered architecture (presentation, domain, data) with tests in every layer. | Flutter · Dart · Java · Platform Channels · MobX · flutter_modular |
| [**pix_brcode**](https://github.com/nrbedin/pix_brcode) | Generates, parses and validates Pix BR Code (EMV QRCPS) payloads in pure Dart, with CRC16. Includes a CLI and a layered Flutter example that creates, shares and reads Pix QR codes. | Dart · Flutter · MobX · flutter_modular |
| [**intl_phone_number_countries**](https://github.com/nrbedin/intl_phone_number_countries) [![pub package](https://img.shields.io/pub/v/intl_phone_number_countries.svg)](https://pub.dev/packages/intl_phone_number_countries) | International phone field for Flutter, published on pub.dev: country picker, as-you-type mask, validation and a read-only mode. | Dart · Flutter |
| [**iot-sensor-dashboard**](https://github.com/nrbedin/iot-sensor-dashboard) | Real-time IoT monitoring: simulated sensors publish over MQTT, a layered Fastify API stores readings in PostgreSQL, raises threshold alerts and pushes everything over WebSocket to a React dashboard. Swagger/OpenAPI, structured logs and Docker Compose tested in CI. | Node.js · TypeScript · Fastify · MQTT · PostgreSQL · Prisma · React · Docker |
| [**nrbedin.github.io**](https://github.com/nrbedin/nrbedin.github.io) | My portfolio: React 19 and TypeScript, pre-rendered HTML, light and dark themes, accessible SVG diagrams, tests and CI deploy to GitHub Pages. | React · TypeScript · Vite · Vitest |

### What I work with

- Payment integrations with multiple acquirers on Android POS terminals,
  through Platform Channels and native SDKs in Java
- Kiosk-mode apps with offline-first data and over-the-air updates
- Evolving Node.js REST APIs documented with Swagger/OpenAPI
- Production observability: structured logs, telemetry and health checks
  in OpenObserve
- BLE and MQTT devices with authenticated commands
- Layered architecture (presentation, domain, data) with MobX and
  flutter_modular, and tests at every layer
- CI/CD with GitHub Actions, Codemagic and Shorebird

### AI in my workflow

I use AI (Claude Code) in my day-to-day development, while the architecture
and the decisions stay mine. AI speeds up implementation, review and
documentation; what goes into the code follows the rules I defined and
passes the tests.

One example, on a self-service app in production:

- **Architecture and business rules reference**, which I structured: stack,
  module organization, the layers of each feature, builds per flavor,
  environment and payment gateway, the business rules of each flow (from
  customer identification to payment and sale recovery), API, code
  standards, tests and known pitfalls.
- **Specification for a redesign of every screen**: conventions, what must
  not change (business rules, state, payment and peripheral integrations),
  the design system foundation (tokens, typography, scales and performance
  rules for modest hardware), the screen pattern, the components, the spec
  of each screen and dialog, and a layout testing strategy across many
  screen formats, from POS terminals to kiosks, in light and dark themes.
- Both documents change together with the code and act as **context and
  contract for the AI**: every task starts from the written rule, and the
  redesign touched only the presentation layer, with tests that fail if a
  screen breaks.

I also automated technical documentation: a knowledge base synced as
versioned Markdown, an in-house MCP server used by customer support AI
agents, and AI content review on pull requests.

### Tech

| Area | |
| --- | --- |
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![MobX](https://img.shields.io/badge/MobX-FF9955?style=flat-square&logo=mobx&logoColor=white) ![Flutter Modular](https://img.shields.io/badge/Flutter%20Modular-5C2D91?style=flat-square) ![Platform Channels](https://img.shields.io/badge/Platform%20Channels-455A64?style=flat-square) ![Shorebird OTA](https://img.shields.io/badge/Shorebird%20OTA-1E3A5F?style=flat-square) |
| **Back end and APIs** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) ![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-4A5568?style=flat-square) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **Databases** | ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white) ![Hive](https://img.shields.io/badge/Hive-FFA000?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-4A5568?style=flat-square) |
| **DevOps and observability** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Codemagic](https://img.shields.io/badge/Codemagic-F45E3F?style=flat-square&logo=codemagic&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) ![OpenObserve](https://img.shields.io/badge/OpenObserve-5A67D8?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) |
| **Hardware and IoT** | ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) ![Bluetooth LE](https://img.shields.io/badge/Bluetooth%20LE-0082FC?style=flat-square&logo=bluetooth&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![UART](https://img.shields.io/badge/UART-4A5568?style=flat-square) ![JNI/C](https://img.shields.io/badge/JNI/C-A8B9CC?style=flat-square) |
| **Computer vision** | ![ML Kit](https://img.shields.io/badge/ML%20Kit-4285F4?style=flat-square) ![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) |
| **Applied AI and automation** | ![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Google Drive API](https://img.shields.io/badge/Google%20Drive%20API-4285F4?style=flat-square&logo=googledrive&logoColor=white) ![Docusaurus](https://img.shields.io/badge/Docusaurus-3ECC5F?style=flat-square&logo=docusaurus&logoColor=white) |

**Payments and POS:** TEF · POS · Smart POS · Pix · Stone SDK · PagSeguro
PlugPag · Fiserv CliSiTef/mSiTef · Clover SDK · Elgin · acquirer
certification

**Terminals and peripherals:** Sunmi · Gertec · Positivo · Tectoy · POS
printers · USB-HID, camera and BLE readers

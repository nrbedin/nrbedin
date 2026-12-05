## Naiara Bedin

**Desenvolvedora de Software · Flutter (Android e iOS) · Pagamentos TEF/POS · IoT**

🇧🇷 Português · 🇺🇸 [English](README.en.md)

Desenvolvo apps Flutter que conversam com hardware de verdade: maquininhas
POS Android, totens de autoatendimento, lockers inteligentes e dispositivos
BLE/MQTT, com o pagamento funcionando de ponta a ponta. Cuido do
levantamento de requisitos e da arquitetura até as integrações nativas
Android em Java, as APIs em Node.js, a publicação nas lojas e a sustentação
em produção.

[Portfólio](https://nrbedin.github.io) ·
[LinkedIn](https://www.linkedin.com/in/naiara-bedin/) ·
[Currículo (PDF)](https://nrbedin.github.io/cv/Curriculo_Naiara_Bedin.pdf)

### Projetos em destaque

| Projeto | O que mostra | Stack |
| --- | --- | --- |
| [**pos_payment_kit**](https://github.com/nrbedin/pos_payment_kit) | Uma única API Dart de pagamento para maquininhas POS Android, com um adapter nativo em Java para cada gateway e regras comuns de concorrência, timeout e erros. O app de exemplo usa arquitetura em camadas (presentation, domain e data), com testes em todas elas. | Flutter · Dart · Java · Platform Channels · MobX · flutter_modular |
| [**pix_brcode**](https://github.com/nrbedin/pix_brcode) | Gera, interpreta e valida o BR Code do Pix (padrão EMV QRCPS) em Dart puro, com CRC16. Tem um CLI e um app Flutter de exemplo, em camadas, que gera, compartilha e lê QR Codes Pix. | Dart · Flutter · MobX · flutter_modular |
| [**intl_phone_number_countries**](https://github.com/nrbedin/intl_phone_number_countries) [![pub package](https://img.shields.io/pub/v/intl_phone_number_countries.svg)](https://pub.dev/packages/intl_phone_number_countries) | Campo de telefone internacional para Flutter, publicado no pub.dev: seletor de país, máscara enquanto digita, validação e modo somente leitura. | Dart · Flutter |
| [**iot-sensor-dashboard**](https://github.com/nrbedin/iot-sensor-dashboard) | Monitoramento IoT em tempo real: sensores simulados publicam via MQTT, uma API Fastify em camadas grava no PostgreSQL, gera alertas por limite e envia tudo por WebSocket a um dashboard React. Swagger/OpenAPI, logs estruturados e Docker Compose testado no CI. | Node.js · TypeScript · Fastify · MQTT · PostgreSQL · Prisma · React · Docker |
| [**nrbedin.github.io**](https://github.com/nrbedin/nrbedin.github.io) | Meu portfólio: React 19 e TypeScript, HTML pré-renderizado, tema claro e escuro, diagramas em SVG acessíveis, testes e deploy no GitHub Pages pelo CI. | React · TypeScript · Vite · Vitest |

### O que eu faço

- Integração de pagamentos com várias adquirentes em maquininhas POS
  Android, por Platform Channels e SDKs nativos em Java
- Apps em modo kiosk, com dados offline-first e atualização remota (OTA)
- Evolução de APIs REST em Node.js documentadas com Swagger/OpenAPI
- Observabilidade em produção: logs estruturados, telemetria e health
  check no OpenObserve
- Dispositivos BLE e MQTT com comandos autenticados
- Arquitetura em camadas (presentation, domain e data) com MobX e
  flutter_modular, e testes em todas as camadas
- CI/CD com GitHub Actions, Codemagic e Shorebird

### IA no desenvolvimento

Uso IA (Claude Code) no meu dia a dia de desenvolvimento, com a arquitetura e
as decisões sob minha responsabilidade. A IA acelera a implementação, a
revisão e a documentação; o que entra no código segue as regras que eu
defini e passa pelos testes.

Um exemplo, num app de autoatendimento em produção:

- **Referência de arquitetura e regras de negócio**, que eu estruturei:
  stack, organização dos módulos, camadas de cada feature, build por
  flavor, ambiente e gateway de pagamento, as regras de negócio de cada
  fluxo (da identificação do cliente ao pagamento e à recuperação de
  venda), API, padrões de código, testes e pontos de atenção.
- **Especificação de um redesign de todas as telas**: convenções, o que não
  pode mudar (regras de negócio, estado, integrações de pagamento e
  periféricos), a base do design system (tokens, tipografia, escalas e
  regras de performance para hardware modesto), o padrão de tela, os
  componentes, a especificação de cada tela e diálogo, e a estratégia de
  testes de layout em vários formatos de tela, de POS a totens, no tema
  claro e no escuro.
- Os dois documentos mudam junto com o código e servem de **contexto e
  contrato para a IA**: cada tarefa parte da regra escrita, e o redesign
  mexeu só na camada de apresentação, com testes que falham se uma tela
  quebrar.

Também automatizei a documentação técnica: base de conhecimento
sincronizada em Markdown versionado, servidor MCP próprio consumido por
agentes de IA de suporte e revisão de conteúdo por IA nos pull requests.

### Tecnologias

| Área | |
| --- | --- |
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![MobX](https://img.shields.io/badge/MobX-FF9955?style=flat-square&logo=mobx&logoColor=white) ![Flutter Modular](https://img.shields.io/badge/Flutter%20Modular-5C2D91?style=flat-square) ![Platform Channels](https://img.shields.io/badge/Platform%20Channels-455A64?style=flat-square) ![Shorebird OTA](https://img.shields.io/badge/Shorebird%20OTA-1E3A5F?style=flat-square) |
| **Back-end e APIs** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) ![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-4A5568?style=flat-square) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **Bancos de dados** | ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white) ![Hive](https://img.shields.io/badge/Hive-FFA000?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-4A5568?style=flat-square) |
| **DevOps e observabilidade** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Codemagic](https://img.shields.io/badge/Codemagic-F45E3F?style=flat-square&logo=codemagic&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) ![OpenObserve](https://img.shields.io/badge/OpenObserve-5A67D8?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) |
| **Hardware e IoT** | ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) ![Bluetooth LE](https://img.shields.io/badge/Bluetooth%20LE-0082FC?style=flat-square&logo=bluetooth&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![UART](https://img.shields.io/badge/UART-4A5568?style=flat-square) ![JNI/C](https://img.shields.io/badge/JNI/C-A8B9CC?style=flat-square) |
| **Visão computacional** | ![ML Kit](https://img.shields.io/badge/ML%20Kit-4285F4?style=flat-square) ![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) |
| **IA aplicada e automação** | ![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Google Drive API](https://img.shields.io/badge/Google%20Drive%20API-4285F4?style=flat-square&logo=googledrive&logoColor=white) ![Docusaurus](https://img.shields.io/badge/Docusaurus-3ECC5F?style=flat-square&logo=docusaurus&logoColor=white) |

**Pagamentos e POS:** TEF · PDV · Smart POS · Pix · Stone SDK · PagSeguro
PlugPag · Fiserv CliSiTef/mSiTef · Clover SDK · Elgin · homologação com
adquirentes

**Terminais e periféricos:** Sunmi · Gertec · Positivo · Tectoy · impressoras
POS · leitores USB-HID, câmera e BLE

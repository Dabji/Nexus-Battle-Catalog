<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 📚 Nexus Battles VI — Catalog

**El catálogo del juego: héroes, armas, habilidades y épicas, y las herramientas para administrarlos.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/MongoDB-datos-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB datos" />
<img src="https://img.shields.io/badge/Amazon%20SQS-eventos-FF4F8B?style=for-the-badge" alt="Amazon SQS eventos" />
<img src="https://img.shields.io/badge/Pruebas-57%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 57 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Biblioteca visual de productos y asistente para crear uno nuevo" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [📨 Eventos](#-un-cambio-tres-efectos) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Catalog define **qué existe en Nexus Battles VI**. Cada héroe, arma, armadura, ítem, habilidad y épica es un producto con sus atributos de juego y su precio. Los demás servicios lo consultan; solo un administrador lo cambia.

|                      |                                                                |
| -------------------- | -------------------------------------------------------------- |
| 🗂️ **Productos**     | Seis tipos: héroe, arma, armadura, ítem, habilidad y épica     |
| 🔄 **Ciclo de vida** | Borrador, publicado, archivado y de vuelta a borrador          |
| 🛍️ **Vitrina**       | Filtros por tipo y 16 productos por página                     |
| 💎 **Premium**       | Productos con precio en dinero real, en COP, USD o EUR         |
| 🖼️ **Imágenes**      | Hasta 5 MB y entre 256 y 4096 píxeles, con subida directa a S3 |
| 📦 **Existencias**   | Reservas para que dos compras no se lleven la última unidad    |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/vitrina.webp" alt="Vitrina de productos en tema oscuro" /><br /><sub>La vitrina que alimenta este servicio</sub></td>
<td align="center" width="50%"><img src="docs/media/vitrina-claro.webp" alt="Vitrina de productos en tema claro" /><br /><sub>También en tema claro</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  otros["🛒 Commerce · 🎒 Player-Inventory<br/>⚔️ Combat · 🔨 Auction"] -->|"HTTP firmado (HMAC)"| entrada
  subgraph srv["📚 Catalog"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>producto, dinero, existencias"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("MongoDB")]
  salida -->|"segundo factor"| acc["🔐 Account"]
  salida -->|"eventos"| sqs["📨 Amazon SQS"]
  salida -->|"imágenes"| s3["🖼️ Amazon S3"]
```

- El dinero se guarda en **enteros y con su moneda**: nunca con decimales flotantes.
- Cambiar un producto exige ser administrador **y** haber entrado con segundo factor. Si no se puede comprobar, no se cambia nada.
- Producto, auditoría y evento se guardan **en la misma transacción**.

## 📨 Un cambio, tres efectos

Publicar un producto debe guardar el cambio, dejar constancia de quién lo hizo y avisar a los jugadores. Si se hiciera en tres pasos sueltos, un fallo a mitad dejaría el aviso sin producto, o al revés.

```mermaid
flowchart LR
  a["Administrador<br/>publica"] --> t
  subgraph t["Una transacción en MongoDB"]
    direction TB
    p["Producto"]
    h["Auditoría"]
    o["Evento pendiente"]
  end
  t --> d["Despachador"] --> q["Amazon SQS"] --> n["🔔 Notifications"]
```

Es el patrón _transactional outbox_: el evento sale después, y si el envío falla se reintenta sin repetir el cambio.

## 🔧 Cómo se hizo

A cargo de **Team Gama**. Es el servicio con más decisiones de arquitectura escritas: el contrato de producto, la atomicidad, las imágenes y los eventos tienen cada uno su registro en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure).

**Lo que se complicó**

- **Un campo opcional que apagó las batallas.** Se podía crear un arma sin probabilidad de caída. Al equiparla, el inventario rechazaba el perfil y Combat no podía empezar la pelea. Se corrigieron los 72 productos equipables y el campo pasó a ser obligatorio.
- **Un documento dañado tiraba la página entera.** Un solo producto con un atributo inválido hacía fallar todo el listado de administración. Ahora se aparta y el resto se muestra.
- **Filtrar después de paginar.** La vitrina quitaba los tipos no permitidos cuando la página ya estaba cortada, y salían páginas a medias. El filtro pasó a la consulta.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Catalog.git
cd Nexus-Battle-Catalog
npm ci
npm run build
npm start
```

|                            |                                                 |
| -------------------------- | ----------------------------------------------- |
| Documentación de la API    | <http://localhost:3003/api/docs>                |
| Estado del servicio        | <http://localhost:3003/api/health/ready>        |
| Vitrina (vacía al empezar) | <http://localhost:3003/api/v1/catalog/products> |

Arranca sin productos. Se crean desde la documentación interactiva o desde el panel de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web).

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # MongoDB real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Producto, dinero y ciclo de vida, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        HTTP, MongoDB, SQS, S3 y cliente de Account
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Contrato de la tienda](docs/ecommerce-contract.md)
- [Héroes para la máquina](docs/combat-bot-candidates-contract.md) · [Subastas oficiales](docs/official-auction-eligibility-contract.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | **Catalog** ← estás aquí                                                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/Richard117297"><img src="https://github.com/Richard117297.png?size=120" width="64" alt="Richard117297" /><br /><sub><b>Richard117297</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/GabrielSastoque"><img src="https://github.com/GabrielSastoque.png?size=120" width="64" alt="GabrielSastoque" /><br /><sub><b>GabrielSastoque</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Catalog** defines what exists in Nexus Battles VI: heroes, weapons, armor, items, skills and epics, with their game attributes and prices.

- **Transactional outbox:** product, audit record and event are stored in one MongoDB transaction, then delivered through Amazon SQS.
- **Integer money** with an explicit currency (COP, USD, EUR).
- **Protected back office:** every change needs an administrator who signed in with a second factor.
- **Stock reservations** so two buyers never get the last unit.
- **Clean + Hexagonal**, 57 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3003/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | **Catalog** ← you are here                                                 | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).

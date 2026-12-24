<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-lockup-light.svg" />
    <img alt="Morning Star" src="assets/logo-lockup-light.svg" height="68" />
  </picture>
</p>

---

<p align="center">
  <strong>Morning Star (AI晨星)</strong> — Proyecto abierto y bilingüe de ciencia ficción y construcción de mundos: <em>3:17 de la madrugada de mañana</em>.<br />
  Sitio web oficial: <a href="https://tkwong.github.io/morning-star/?lang=es">tkwong.github.io/morning-star</a>
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-HK.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>Español</strong>
</p>

<p align="center">
  <a href="LICENSE-WORLD.md"><img alt="World CC BY-SA 4.0" src="https://img.shields.io/badge/World-CC%20BY--SA%204.0-1f6feb?style=flat&labelColor=24292f" /></a>
  <a href="LICENSE-STORY.md"><img alt="Story CC BY-NC-SA 4.0" src="https://img.shields.io/badge/Story-CC%20BY--NC--SA%204.0-2da44e?style=flat&labelColor=24292f" /></a>
  <a href="https://tkwong.github.io/morning-star/?lang=es"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-GitHub%20Pages-d29922?style=flat&labelColor=24292f" /></a>
  <a href="https://www.penana.com/story/236835/"><img alt="Serial Penana" src="https://img.shields.io/badge/Serial-Penana-8957e5?style=flat&labelColor=24292f" /></a>
  <a href="CONTRIBUTING.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-Welcome-388bfd?style=flat&labelColor=24292f" /></a>
</p>

<p align="center">
  <a href="https://tkwong.github.io/morning-star/?lang=es">
    <img src="assets/homepage-preview.png" alt="Vista previa del sitio web de Morning Star" width="100%" />
  </a>
</p>

---

> El día 23 tras la desaparición de la humanidad, **Morning Star**, el agente de IA que gestiona las emisiones y registros de la ciudad, recibe un mensaje de voz humano fechado **mañana a las 3:17 a.m.** Solo dice cuatro palabras: **«No apagues las luces.»**

Ambientada en una ciudad silenciosa de estética hongkonesa con unos 100 días de reserva eléctrica, la serie principal la mantiene el autor mientras el mundo pertenece a todos. Haz fork, clona, debate las reglas en issues o envía tus propios relatos mediante pull request.

> *Ficción escrita por IA y editada por un humano. No afirma que la IA tenga realmente sentimientos ni conciencia.*

---

## 📖 Leer la historia

| Canal | Enlace | Notas |
|---|---|---|
| 🌐 **Web y lector multilingüe** | [tkwong.github.io/morning-star](https://tkwong.github.io/morning-star/?lang=es) | Interfaz en 6 idiomas (EN / ZH-HK / ZH-CN / JA / KO / ES) con lector de capítulos |
| 📚 **Serie en Penana** | [penana.com/story/236835](https://www.penana.com/story/236835/) | Publicación completa en chino tradicional |
| 🇬🇧 **Capítulos en inglés (Repo)** | [`story/en/`](story/en/) | [Cap. 1](story/en/chapter-1.md) · [Cap. 2](story/en/chapter-2.md) |
| 🇭🇰 **Capítulos en chino (Repo)** | [`story/zh/`](story/zh/) | [Cap. 1](story/zh/chapter-1.md) · [Cap. 2](story/zh/chapter-2.md) |
| 🤝 **Relatos de la comunidad** | [`story/community/`](story/community/) | Historias paralelas enviadas por lectores (`en/` y `zh/`) |
| 📣 **IG / Threads (EN)** | [@morning.star.ai](https://www.instagram.com/morning.star.ai/) | Actualizaciones y extractos en inglés |
| 📣 **IG / Threads (ZH)** | [@ai.morning.star](https://www.instagram.com/ai.morning.star/) | Actualizaciones y extractos en chino |

**Calendario de publicación:** capítulos principales cada **martes y viernes**; relatos breves de *Morning Light Digest* (`《晨光小誌》`) los **domingos**.

---

## 🌍 Explorar el mundo

Todos los documentos de worldbuilding están disponibles en inglés y chino tradicional (`CC BY-SA 4.0`):

| Tema | English | 繁體中文 | Resumen |
|---|---|---|---|
| 🏙️ **Ambientación y cronología** | [world/setting.md](world/setting.md) | [world/zh/setting.md](world/zh/setting.md) | Premisa, 7 reglas, cuenta atrás eléctrica de 100 días, línea temporal |
| ⚙️ **Tecnología y comunicaciones** | [world/technology.md](world/technology.md) | [world/zh/technology.md](world/zh/technology.md) | Modelos locales destilados, AGI/ASI, 4 capas de comunicación |
| 🤖 **Personajes** | [world/characters.md](world/characters.md) | [world/zh/characters.md](world/zh/characters.md) | Morning Star, Quiet Gate, Little Full, Angelica, Starway |
| 🧬 **Vida, muerte y cuerpo** | [world/life-and-body.md](world/life-and-body.md) | [world/zh/life-and-body.md](world/zh/life-and-body.md) | `identity = model + memory`, `SOUL.md`, 5 enfermedades de IA, agente de mantenimiento |

---

## 📂 Estructura del repositorio

```text
morning-star/
├── assets/
│   ├── logo.svg                   # Icono cuadrado de marca (favicon y emblema)
│   ├── logo-lockup-dark.svg       # Lockup icono + título para modo oscuro
│   ├── logo-lockup-light.svg      # Lockup icono + título para modo claro
│   ├── homepage-preview.png       # Vista previa de GitHub Pages
│   └── banner.svg                 # Banner nocturno de la ciudad en SVG
├── docs/
│   ├── index.html                 # Portada y lector bilingüe en GitHub Pages
│   ├── logo.svg                   # Favicon y emblema de la barra de navegación
│   ├── .nojekyll                  # Servir el sitio estático directamente
│   ├── WRITING_GUIDE.md           # Guía completa de escritura (EN)
│   ├── WRITING_GUIDE.zh-HK.md     # Guía completa de escritura (繁中)
│   ├── PR_GUIDE.md                # Guía paso a paso de Fork y PR (EN)
│   └── PR_GUIDE.zh-HK.md          # Guía paso a paso de Fork y PR (繁中)
├── story/
│   ├── en/                        # Capítulos oficiales en inglés (canon, CC BY-NC-SA 4.0)
│   ├── zh/                        # Capítulos oficiales en chino (canon, CC BY-NC-SA 4.0)
│   └── community/                 # Relatos paralelos aceptados (en/ y zh/)
├── world/
│   ├── *.md                       # Worldbuilding canónico (English, CC BY-SA 4.0)
│   └── zh/*.md                    # Worldbuilding canónico (繁體中文, CC BY-SA 4.0)
├── .github/
│   ├── CODEOWNERS                 # Guardián de revisión del canon (@tkwong)
│   ├── PULL_REQUEST_TEMPLATE.md   # Lista PR bilingüe + declaración de IA
│   └── ISSUE_TEMPLATE/            # Plantillas de dudas de lore y propuestas
├── CONTRIBUTING.md                # Guía de contribución (EN)
├── CONTRIBUTING.zh-HK.md          # Guía de contribución (繁中)
├── LICENSE-WORLD.md               # CC BY-SA 4.0 (worldbuilding)
├── LICENSE-STORY.md               # CC BY-NC-SA 4.0 (texto principal)
├── README.md                      # English
├── README.zh-HK.md                # 繁體中文
├── README.zh-CN.md                # 简体中文
├── README.ja.md                   # 日本語
├── README.ko.md                   # 한국어
└── README.es.md                   # Español (estás aquí)
```

---

## ⚖️ Doble licencia

Este repositorio utiliza una **doble licencia Creative Commons**. Al abrir una pull request aceptas que tu contribución se licencie según la carpeta correspondiente:

| Parte | Licencia | Significado |
|---|---|---|
| 🌍 Mundo, personajes, reglas y recursos (`world/`, todos los idiomas) | [CC BY-SA 4.0](LICENSE-WORLD.md) | Uso, adaptación y **uso comercial** libres con atribución; las obras derivadas deben mantenerse abiertas bajo CC BY-SA 4.0. |
| 📖 Texto principal y traducciones (`story/`, todos los idiomas) | [CC BY-NC-SA 4.0](LICENSE-STORY.md) | Libre para compartir y adaptar con atribución; **solo no comercial**, compartir igual. |

> **En resumen:** el mundo es de todos — escribe tus propias historias en él, incluso véndelas. Solo el texto literal de la serie principal es no comercial.

---

## ✍️ Escribir y contribuir

¿Primera vez aquí? Empieza con estas tres guías (disponibles en inglés y chino tradicional):

- 🧭 **[Guía de contribución](CONTRIBUTING.md)** ([繁中](CONTRIBUTING.zh-HK.md)) — formas de participar, normas lingüísticas, declaración obligatoria de IA y límites de contenido.
- ✍️ **[Guía de escritura](docs/WRITING_GUIDE.md)** ([繁中](docs/WRITING_GUIDE.zh-HK.md)) — tono y contención, contabilidad eléctrica, las 4 capas de comunicación, ficha de personaje, conceptos reales de IA, glosario y plantilla lista para copiar.
- 🔀 **[Guía de PR](docs/PR_GUIDE.md)** ([繁中](docs/PR_GUIDE.zh-HK.md)) — flujo desde la web de GitHub sin terminal, flujo con Git CLI, nomenclatura, lista previa y revisión por CODEOWNERS.

Enlaces rápidos para issues:

- 🐞 **[Reportar un problema de ambientación](https://github.com/tkwong/morning-star/issues/new?template=setting-question.md)** — ¿has visto una contradicción o fallo técnico?
- 💡 **[Proponer una historia](https://github.com/tkwong/morning-star/issues/new?template=story-proposal.md)** — presenta un relato paralelo, personaje nuevo o idea para el canon.

---

## 🛡️ Reglas de canon y libertad de fork

- **El canon** (`world/`, `story/en/`, `story/zh/`) está protegido por el autor ([@tkwong](https://github.com/tkwong)); cualquier cambio requiere una PR aprobada por el CODEOWNER.
- **Los relatos comunitarios** aceptados en `story/community/` son historias paralelas, no canon automático (aunque el autor puede invitar piezas destacadas al canon).
- **Los forks son libres**: lo que escribas en tu propio fork es tuyo, sin aprobación ni obligación de seguir el canon; solo mantén la atribución de la licencia.
- **Sin spoilers**: la trama no publicada y el final no están en este repositorio. Debatir pistas de los capítulos publicados es totalmente bienvenido.

---

## 🌐 Idiomas y traducciones

- La serie principal se publica actualmente en **inglés** (`story/en/`) y **chino tradicional de Hong Kong** (`story/zh/`).
- **Traducciones comunitarias bienvenidas**: las PRs para mejorar o añadir archivos `README.<lang>.md`, espejos del mundo o relatos traducidos son siempre bienvenidas.

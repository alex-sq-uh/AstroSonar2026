# AstroSonar 2026 — guía del Sónar (sábado 20 de junio)

App **pública pero independiente** de la suite AstroTools. Guía de bolsillo, solo
visualización, para moverse por el **Sónar 2026** el **sábado 20 de junio** (Fira Gran Via).

## Qué es / qué NO es
- **Standalone.** Vive aparte, **fuera** del repo de AstroTools. **No** está en
  `shared/brand.js`, ni en el hub, ni en el `sitemap.xml` de la suite. No carga `../shared/*`.
- **Reutiliza el look & feel** de la suite (tokens navy+dorado, planeta del design system,
  tono "en cristiano") pero con **cabecera propia** (sin conmutador de apps) y **sin**
  `<astro-feedback>`.
- **Single `index.html` autocontenido** (CSS y JS dentro). **Solo castellano**.
- Distinta de la *otra* AstroSonar (la calculadora privada de dosis): otra carpeta, otro
  propósito. No se mezclan ni se enlazan.

## Estructura
```
AstroSonar2026/
├── index.html      ← toda la app (autocontenida)
├── og.jpg          ← preview 1200×630 (compartir por WhatsApp/redes)
├── robots.txt      ← indexable (es pública)
├── sitemap.xml     ← su propio sitemap
└── README.md       ← este archivo
```

## Secciones (pestañas)
**Hoy** (estado abre/en marcha/terminado) · **Horario** (toggle ⭐ Nuestra selección /
🎚️ Todo el cartel) · **Mapa** (SVG esquemático de los 6 escenarios + Sónar District) ·
**Artistas** (fichas de los 6 favoritos) · **Llegar** (Fira Gran Via + Google Maps +
transporte) · **Teléfonos** (112, taxi, Fira, TMB + WhatsApp).

## Datos editables (al principio del `<script>` de `index.html`)
- **`LINEUP`** — array de actuaciones (`name, stage, t, end, fav, role, tag`). Ya tiene el
  **horario OFICIAL del sábado** (set times de la app de Sónar). `t`=inicio, `end`=fin
  ("HH:MM"). El orden de madrugada (00:00–07:00) se calcula solo (función `mins`).
- **`BREAKS`** — descansos del plan (**21:30 y 01:30**); aparecen en las dos vistas,
  intercalados por hora.
- **`ARTISTS`** — fichas de los 6 (The Prodigy, Amelie Lens, Dom Dolla, WhoMadeWho,
  Modeselektor, Gerd Janson b2b Marcel Dettmann).
- **`GRUPO_WHATSAPP`** — vacío. Pon el número internacional sin signos (ej. `"34611223344"`)
  y aparece el botón directo al chat del grupo.

Las dos vistas van **ordenadas por hora** (una sola línea temporal) con los **descansos**
intercalados: **⭐ Nuestra selección** = solo los 6; **🎚️ Todo el cartel** = todas las
actuaciones del sábado, cada una con su escenario.

## Datos confirmados (junio 2026, fuentes oficiales + prensa)
- Sónar 2026 = **18, 19 y 20 jun** en Fira Gran Via. Sábado **17:00 → 07:00**.
- 7 "escenarios" en el timetable: SonarClub, SonarVillage, SonarHall, SonarLab (x Rinse),
  SonarPark, SonarCar (STOOR Live) e Instalaciones. **Sónar District** (Parc del Fòrum) NO
  está en el horario que dio el dueño → queda solo como **contexto en la pestaña Mapa**.
- **Horario oficial del sábado cargado** (incluye The Prodigy 22:00 SonarClub, WhoMadeWho
  23:15, Dom Dolla 00:50, Modeselektor 02:15, Gerd Janson b2b Dettmann 03:45, Amelie Lens
  AURA 04:00). Solo sábado 20 (otros días fuera de alcance).

## Desarrollo / verificación
- Servir en local: config **`astrosonar2026`** de `.claude/launch.json` →
  `.claude/serve-sonar.ps1` (puerto 3000). Abrir `http://localhost:3000/`.
- Verificado: sin errores de consola; pestañas, toggle y enlaces `tel:`/Maps/WhatsApp OK;
  `og.jpg`/`robots.txt`/`sitemap.xml` sirven 200.

## OG image
Generador (no vive en esta carpeta): **`.claude/gen-og-sonar.ps1`** (GDI+ desde PowerShell,
1200×630, JPEG calidad 82). Mismo estilo que las OG de la suite. ⚠️ Windows PowerShell 5.1
lee los `.ps1` como ANSI: los textos con tildes se construyen con códigos `[char]` para que
no salgan mal.

## Despliegue (pendiente de decisión del dueño)
URL base usada en el SEO/OG: **`https://alex-sq-uh.github.io/AstroSonar2026/`** (constante
en el `<head>` y en `robots.txt`/`sitemap.xml`). Si el repo se llama distinto, cambiarla.
**No hacer `git push` sin confirmación.**

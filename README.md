# Crystal — Tema para Kino TV (`v1.5.0`)

Tema visual de vidrio líquido translúcido y esquinas continuas inspirado en **Liquid Glass** diseñado para **Kino TV** en **Móvil** y **Android TV**.

> **Aviso:** Este tema es una creación independiente inspirada en la estética de Liquid Glass. No es un producto oficial ni está afiliado a Apple Inc.

---

## Características principales

- **Estética Liquid Glass & Refracción Cristalina:** Fondo degradado azul nocturno a índigo (`#061424` → `#0E213D` → `#1B1D4A`), alto brillo especular (`gloss: 0.92`), acento azul cristalino (`#0B6FE0`, ratio `5.11:1` sobre blanco) y texto secundario nítido (`#D9E4F5`).
- **Logotipo `kino` con lente de cristal:** Marco redondeado con lente translúcida `#8AC4FF` y reflejo superior junto a la palabra `kino`, además del isotipo `mark` para el riel lateral contraído.
- **Optimizado para Móvil y Android TV (`apiVersion: 26`):** Paridad completa entre `tv.surfaces` (`button`, `buttonGhost`, `focus`, `rail`, `navActive`, `hero`, `cardFocus`) y `phone.surfaces` (`navActive` incluido), con esquinas redondeadas (`cardRadius: 22`, `heroRadius: 30`).
- **Personalización segura (`adjustable`):** Permite elegir paletas de acento (`#0B6FE0`, `#1A73E8`, `#0277BD`, `#006E99`), ajustar el radio de tarjetas (`10` a `24`), la escala tipográfica (`0.9` a `1.12`) y el fondo.

---

## Instalación en Kino TV

1. Abre **Kino TV** en tu teléfono o Android TV.
2. Ve a **Plugins** → **Instalar desde URL / GitHub** (o pega el enlace del manifiesto).
3. Introduce la URL del repositorio o del archivo `kino-plugin.json`:
   ```text
   https://raw.githubusercontent.com/ElCompitaDanny/kino-theme-crystal/main/kino-plugin.json
   ```
4. Activa **Crystal** dentro de **Ajustes → Apariencia / Temas**.

---

## Archivos del repositorio

- `kino-plugin.json` — Manifiesto completo del tema (`apiVersion: 26`).
- `plugin.js` — Punto de entrada del plugin.
- `icon.png` — Ícono del tema en `256×256 px`.
- `README.md` — Documentación e instrucciones de instalación.

---

**Autor:** [ElCompitaDanny](https://github.com/ElCompitaDanny)

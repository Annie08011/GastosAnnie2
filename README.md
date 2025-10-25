# Gastos — iPhone App (HTML)

Aplicación 100% front‑end (HTML/CSS/JS) lista para subir a GitHub y usar en iPhone. 
Guarda los datos en **localStorage** del dispositivo y ofrece **exportación/importación**.

## Qué hace
- 4 pantallas: **Añadir**, **Config**, **Historial**, **Dashboard**.
- **Persistencia local** (localStorage): gastos, categorías, métodos, ajustes y foto de avatar (base64).
- **Gastos recurrentes** (semanal/mensual) con expansión automática.
- **Exportar CSV/JSON** e **importar JSON**.
- **KPIs + 3 gráficas** (Chart.js vía CDN).
- UX móvil tipo iOS (safe areas, tabs fijas, sombras y radios cuidados).

## Cómo probar en local
1. Abre `index.html` en tu navegador (Safari/iPhone o escritorio).
2. Asegúrate de tener conexión a Internet la primera vez (usa Chart.js desde CDN).

> **Privacidad**: toda la info se queda en tu dispositivo (localStorage).

## Despliegue en GitHub Pages
1. Crea un repositorio vacío y **sube estos archivos**.
2. En **Settings → Pages**, elige **Deploy from a branch** → `main` (root).
3. Guarda. Cuando termine el build, abre la URL que te da GitHub Pages.

## Estructura
```
/
├─ index.html      # La app completa
├─ README.md
├─ LICENSE
└─ .gitignore
```

## Notas rápidas de iPhone
- Para usarla como “app”, entra con Safari y usa **Compartir → Añadir a pantalla de inicio**.
- Los datos se guardan incluso si cierras Safari o apagas el móvil (se guardan en el propio dispositivo).

---
© 2025 Néstor Guerra. MIT License.

[readme_qa_prep_studio_offline.md](https://github.com/user-attachments/files/36769305/readme_qa_prep_studio_offline.md)
# 🐛 QA Prep Studio (Offline · Sin API)

**QA Prep Studio Offline** es una aplicación web interactiva y gamificada en un solo archivo (`qa_prep_studio_offline.html` o renombrado a `index.html`), diseñada para estudiar y practicar para entrevistas técnicas de **QA Engineer (Junior / Intermedio)** **sin necesidad de API Key ni conexión a servicios externos de IA**.

Funciona 100% en el navegador, guardando tu progreso de forma local en `localStorage`.

## ✨ Características principales

* **📚 Guía de Estudio Interactiva (9 módulos con definiciones "Qué es y para qué se usa"):**
  1. **Flujo Ágil, DoR, DoD y Pesaje de HDU** (Scrum, Shift-Left Testing, escala Fibonacci).
  2. **Gestión de Pruebas en Jira + Xray** (Trazabilidad, estados `PASSED` / `FAILED` / `BLOCKED` y estructura de un Bug profesional).
  3. **Pruebas de API REST / JSON y Newman** (Métodos HTTP, códigos de estado, aserciones en Postman y CLI para CI/CD).
  4. **SQL para QA** (`INNER JOIN`, `LEFT JOIN` para huérfanos y `GROUP BY` + `HAVING` para duplicados).
  5. **SAP FI** (Partidas abiertas vs. compensadas, conciliación bancaria, abonos, `FB08` vs. `FBRA`, T-Codes y *edge cases*).
  6. **TypeScript para QA** (`interface`, *Union Types*, `any` vs. `unknown` vs. `void`, `async/await` y promesas).
  7. **Playwright** (*Locators* resilientes como `getByRole`/`getByLabel`, *auto-waiting*, aserciones *web-first*, *Page Object Model* y pruebas de API con `request`).
  8. **Git & CI/CD básico para QA** (Ramas, *Pull Requests*, conflictos y flujos en GitHub Actions).
  9. **Tácticas y Técnicas de Prueba QA** (Partición de Equivalencia, Valores Límite, *Smoke* / *Sanity* / Regresión y Severidad vs. Prioridad).

* **🃏 Flashcards (36 tarjetas):** 4 tarjetas por cada uno de los 9 módulos, con efecto 3D giratorio, filtro por categoría y botón **Barajar tarjetas**.
* **🏆 Quiz Interactivo (36 preguntas):** Retroalimentación inmediata, opción de **Ronda rápida (8)** o **Quiz completo (36)**.
* **💻 Simulador Práctico (100% Local):**
  * **Constructor de Bug en Jira:** Evalúa tu redacción (título objetivo, resultado esperado y resultado obtenido) y ofrece un *Ejemplo Pro*.
  * **Roleplay Guiado (18 escenarios):** 2 escenarios de entrevista por cada módulo, filtrables por tema, con pistas, autoevaluación automática por palabras clave y respuesta modelo recomendada.
* **🎮 Gamificación y UX:** Sistema de **XP**, **racha**, barra de **progreso** en `localStorage` y selector de **modo claro / oscuro**.

## 🚀 Cómo usar la app

### Opción 1: GitHub Pages (Recomendado)
1. Sube `qa_prep_studio_offline.html` (puedes renombrarlo a `index.html`) y este `README.md` a tu repositorio en GitHub.
2. Ve a **Settings** → **Pages**.
3. En **Branch**, selecciona `main` y la carpeta `/ (root)`, luego haz clic en **Save**.
4. Abre tu enlace público (`https://TU-USUARIO.github.io/tu-repositorio/`).

### Opción 2: En local (Sin instalar nada)
Simplemente haz doble clic sobre el archivo `qa_prep_studio_offline.html` en tu computador y se abrirá en tu navegador favorito. *(No requiere Live Server ni API Keys).*

## 🛠️ Tecnologías utilizadas

* **HTML5** y **JavaScript (Vanilla)**
* **Tailwind CSS** (CDN)
* **Font Awesome** & **Google Fonts** (`Inter` y `JetBrains Mono`)
* **LocalStorage** para persistencia de progreso y tema

## 📱 Tip: Úsala como app en tu celular

* **iPhone (Safari):** Abre el enlace → **Compartir** → **Agregar a inicio**.
* **Android (Chrome):** Abre el enlace → menú de **3 puntos** → **Agregar a la pantalla principal**.

*Ideal para practicar a diario desde cualquier dispositivo sin preocuparte por claves API ni cuotas de uso.*

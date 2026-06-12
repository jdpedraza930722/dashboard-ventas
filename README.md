# Dashboard de Campaña - Bono Verde (Honey Whale) 🚀

Este es el panel de control oficial (Dashboard Analytics) para monitorear en tiempo real el rendimiento de la campaña promocional "Bono Verde". Diseñado con un enfoque *mobile-first*, estética premium de Glassmorphism (Modo Oscuro) y enfocado en el alto rendimiento sin frameworks pesados.

## 🌟 Características Principales

*   **Diseño Premium (Glassmorphism):** Interfaz inmersiva con fondos oscuros ahumados, transparencias y bordes de cristal que eleva la percepción de la marca usando la paleta oficial (Amarillo y Oscuro).
*   **Filtro Global Inteligente:** Motor de filtrado en tiempo real que recalcula todos los KPIs, gráficas y mapas de calor al instante (Hoy, 7 Días, Mes o Rango Personalizado).
*   **Selector de Rango de Fechas (Flatpickr):** Calendario tipo Modal flotante, estilizado nativamente con el diseño de la app, que permite cruzar datos de fechas exactas.
*   **KPIs Interactivos y Animados:** Los contadores numéricos realizan animaciones de cuenta ascendente al cargar, y las tarjetas presentan micro-interacciones de levitación (*hover-lift*) con sutiles sombras lumínicas.
*   **Datos en Tiempo Real (Webhook n8n):** Capacidad de consumir un flujo JSON en vivo y procesar cientos de registros en milisegundos directamente en el navegador.

## 🛠️ Stack Tecnológico

El proyecto se mantiene ágil e hiper-rápido, evitando frameworks pesados de frontend (No React/Angular). Todo sucede directamente en el cliente.

*   **HTML5 / Vanilla JavaScript:** Lógica central y manipulación del DOM nativa.
*   **TailwindCSS (v3 via CDN):** Motor de estilos y utilidades para diseño responsivo y efectos Glassmorphism.
*   **Chart.js:** Motor gráfico para renderizar evolución temporal, distribución de pastel y diagramas de barras horizontales.
*   **Flatpickr:** Calendario avanzado y ultraligero para el selector de rangos de fechas personalizados.
*   **Feather Icons / Lucide:** Iconografía minimalista embebida como SVGs nativos para cero tiempos de carga extra.

## 📂 Estructura de Archivos

```text
dashboard-ventas/
├── index.html          # Vista principal y esqueleto de la aplicación
├── README.md           # Documentación del proyecto
├── css/
│   └── styles.css      # Reglas CSS puras, overrides de Flatpickr y animaciones
└── js/
    ├── app.js          # Cerebro del dashboard: Fetching, parseo, filtros y renderizado (Chart.js)
    ├── config.js       # Variables de configuración (URL del webhook, intervalo de refresh)
    └── mockData.js     # Datos generados aleatoriamente para pruebas sin servidor
```

## ⚙️ Configuración y Despliegue

Este dashboard es **100% estático**. No requiere Node.js, compilación ni servidores backend.

1.  **Ajustar Configuración:**
    Abre `js/config.js` y asegúrate de apuntar a tu Webhook de n8n o tu API:
    ```javascript
    const CONFIG = {
      webhookUrl: "TU_URL_DE_N8N_AQUI", // Dejar vacío para usar datos de prueba
      campañaNombre: "Bono Verde",
      refreshInterval: 300 // Autorecarga en segundos (0 para desactivar)
    };
    ```
2.  **Despliegue:**
    Sube la carpeta completa a cualquier servidor de archivos estáticos (GitHub Pages, Vercel, Netlify, o un simple Bucket S3/Apache).
3.  **Listo.** Solo abre `index.html` en el navegador y el panel cobrará vida.

---
*Diseñado con pasión analítica.*

# Dashboard de Campaña - Honey Whale

Herramienta web standalone para visualizar las métricas y el rendimiento de las campañas de captación de leads de Honey Whale a través de n8n.

## Arquitectura

Este proyecto está construido sin dependencias de build steps (No requiere Node.js, Vite, Webpack ni instalación de paquetes). 
Es puro HTML, CSS y JavaScript Vanilla.

- `index.html`: Esqueleto de la aplicación y la interfaz de usuario. Usa Tailwind CSS vía CDN.
- `styles.css`: Estilos personalizados, paleta de colores de Honey Whale (Neón), utilidades Glassmorphism y animaciones.
- `config.js`: Archivo de configuración global (URL del webhook, intervalo de refresco).
- `app.js`: Lógica de la aplicación, peticiones de red, manipulación de datos y renderizado de gráficas con Chart.js (vía CDN).

## Configuración

Para conectar el dashboard con los datos reales de la campaña, debes editar el archivo `config.js`:

```javascript
const CONFIG = {
  webhookUrl: "https://n8n.tudominio.com/webhook/campana-hw", // Reemplaza esto con tu URL de n8n
  campañaNombre: "Campaña Verano 2026",
  refreshInterval: 300, // Cada cuánto tiempo se recargan los datos (en segundos)
  sucursales: [],
};
```

> **Nota importante:** Si la variable `webhookUrl` se deja vacía (`""`) o la petición al servidor falla (por ejemplo por un error de CORS o de red), la aplicación generará automáticamente **Mock Data (Datos de Prueba)** para que puedas visualizar y probar el diseño completo de la interfaz sin necesidad de tener el backend listo.

## Estructura del Webhook (JSON)

La aplicación espera que el webhook de n8n devuelva un arreglo (`Array`) de objetos JSON con exactamente estas claves (nombres de columna de Google Sheets):

```json
[
  {
    "Marca temporal": "2026-06-11T14:30:00.000Z",
    "Nombre": "Juan Pérez",
    "Número de Celular": "5512345678",
    "Correo Electrónico": "juan@example.com",
    "¿Ya ruedas en eléctrico o aún no te subes al futuro?": "Sí",
    "¿Por qué medio prefieres recibir el Certificado de descuento de $1000?": "WhatsApp",
    "¿Te interesa información para emprender con Honey Whale?": "No",
    "¿En qué sucursal estás solicitando tu certificado de $1000?": "CDMX Centro",
    "¿Qué equipo Honey Whale vas a comprar?": "Scooter X1"
  }
]
```

## Despliegue

Ya que es un proyecto de archivos estáticos simples, puedes alojarlo en cualquier lugar:

1. **GitHub Pages:** Sube los archivos a un repositorio y habilita Pages apuntando a la rama `main`.
2. **Netlify:** Arrastra y suelta la carpeta `dashboard-ventas` en la consola de Netlify Drop.
3. **Servidor local / Google Drive:** Puedes incluso abrir el archivo `index.html` directamente haciendo doble clic en él en tu computadora.

## Notas sobre privacidad
En la tabla de últimos registros del dashboard, los correos electrónicos y teléfonos se ofuscan visualmente usando `***` para mantener la privacidad si el dashboard se visualiza en áreas públicas de la sucursal.

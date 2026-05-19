# 🐄 GanaControl PWA - Gestión Ganadera Offline

**GanaControl PWA** es una aplicación web progresiva (Progressive Web App) diseñada específicamente para la administración y control de fincas ganaderas dedicadas a la producción de **carne (ceba)** y **leche (ordeño)**. 

Al estar desarrollada bajo el estándar PWA, la aplicación está optimizada para funcionar **100% offline**, permitiendo a los vaqueros y administradores registrar datos directamente en los potreros donde no hay cobertura de red o internet.

---

## ✨ Características Principales

*   **📱 Experiencia de App Nativa:** Instalable en dispositivos Android, iOS y computadoras de escritorio sin pasar por las tiendas de aplicaciones.
*   **📶 Modo Completamente Offline:** Utiliza *Service Workers* para almacenar en caché los archivos de la app y `localStorage` para guardar de forma local y segura los datos del hato.
*   **📝 Registro de Bovinos:** Control de inventario individual mediante identificación por código o número de arete.
*   **🥛 Módulo de Leche:** Registro diario de producción en litros asociado a cada matriz.
*   **⚖️ Módulo de Carne:** Seguimiento y actualización del historial de pesaje para control de ganancia de peso (ceba).
*   **📋 Tabla de Inventario Dinámica:** Visualización en tiempo real del estado de todo el ganado de la finca.

---

## 🛠️ Tecnologías Utilizadas

*   **HTML5** - Estructura semántica de la aplicación.
*   **Tailwind CSS (v4)** - Estilo visual e interfaz moderna, responsiva y adaptada a dispositivos móviles bajo el sol del campo.
*   **JavaScript (Vanilla)** - Lógica de negocio nativa y manipulación del DOM sin dependencias pesadas.
*   **Service Workers** - Gestión de caché para funcionamiento sin conexión a internet.
*   **Web App Manifest** - Configuración que habilita la instalación en la pantalla de inicio del celular.

---

## 📂 Estructura del Proyecto

Para el correcto funcionamiento de la PWA, los siguientes archivos deben estar ubicados en la raíz del mismo directorio:

```text
├── index.html       # Interfaz de usuario, estilos y lógica principal.
├── manifest.json   # Configuración de instalación e íconos de la PWA.
└── sw.js           # Service Worker para el soporte fuera de línea (Offline).

# Bans-Toolbox

BansToolbox es una herramienta para Habbo, desarrollada en Java con integración para G-Earth. Está diseñada para usuarios avanzados y permite obtener información de usuarios, salas, furnis (muebles virtuales) y manejar datos del juego de manera automatizada.

## 🔗 Flujo de conexión y procesamiento

```text
Cliente Habbo → G-Earth → BansToolbox
       │               │
       │               ├─ Detecta host → Determina hotel
       │               │   (Cada hotel tiene sus propios IDs de header)
       │               │
       │               ├─ Descarga furnidata JSON
       │               │   (Obtiene los IDs de los furnis de cada hotel y los parsea)
       │               │
       │               ├─ Detecta usuarios, salas y furnis en inventario en tiempo real
       │               │
       │               ├─ Funciones avanzadas
       │               │   ├─ Placas AFK (Arquitecto, Cotie, Caminar, Banzai, Freeze, Notas, Salas, etc.)
       │               │   └─ Automatización de acciones y análisis de salas/furnis
       │               │
       │               └─ UI y notificaciones
       │                   (Muestra información y permite ejecutar acciones de manera visual)
       │
       └─ Permite automatización segura sin interrumpir la experiencia del jugador

# 🥤 Modelado UML — Máquina Expendedora (Planta -2)

> **Repositorio:** `andreaanaya/26-27-idsw1` · **Rama:** `entrega-003`  
> **Autora:** Andrea Anaya (`entregas/anayaAndrea/`)

---

## 🗂️ Navegación rápida por secciones

Haz clic en cualquiera de las secciones para acceder directamente a su contenido dentro del repositorio:

| Sección | Descripción | Acceso directo |
| :--- | :--- | :---: |
| **1. Contexto y Actores** | Alcance del sistema en la planta -2, supuestos y definición de actores principales y secundarios. | [📄 Ver sección](./01-contexto-actores/README.md) |
| **2. Diagrama de Contexto** | Vista de caja negra y flujos de entrada/salida con usuarios y sistemas externos. | [📊 Ver diagrama](./02-diagrama-contexto/diagrama-contexto.md) |
| **3. Diagrama de Casos de Uso** | Mapa completo de funcionalidades, relaciones (`include`, `extend`, generalización) y fronteras del sistema. | [📊 Ver diagrama](./03-casos-de-uso/diagrama-casos-uso.md) |
| **4. Especificación de Casos de Uso** | Fichas detalladas de *Compra y Venta* y *Explotación y Mantenimiento* (flujos, alternativos y excepciones). | [📋 Ver especificación](./03-casos-de-uso/especificacion-casos-uso.md) |
| **5. Diagrama de Actividades** | Flujo paso a paso del proceso de compra (efectivo, tarjeta sin Wi-Fi, atascos y devolución de cambio). | [🔄 Ver diagrama](./04-diagrama-actividades/diagrama-actividades.md) |

---

## 📁 Estructura recomendada de la carpeta `entregas/anayaAndrea/`

Para que todos los enlaces anteriores funcionen con un clic en GitHub, organiza los archivos dentro de `entregas/anayaAndrea/` de la siguiente manera:

```text
entregas/anayaAndrea/
├── README.md                                  <-- Este archivo índice
├── 01-contexto-actores/
│   └── README.md                              <-- Sección 1: Contexto y tabla de actores
├── 02-diagrama-contexto/
│   ├── diagrama-contexto.md                   <-- Código PlantUML + explicación
│   └── diagrama-contexto.svg                  <-- Imagen exportada (opcional)
├── 03-casos-de-uso/
│   ├── diagrama-casos-uso.md                  <-- Código PlantUML del diagrama
│   ├── especificacion-casos-uso.md            <-- Fichas detalladas de todos los casos
│   └── diagrama-casos-uso.svg                 <-- Imagen exportada (opcional)
└── 04-diagrama-actividades/
    ├── diagrama-actividades.md                <-- Código PlantUML del flujo de compra
    └── diagrama-actividades.svg               <-- Imagen exportada (opcional)
```

> **💡 Nota para GitHub:** Al llamarse `README.md` y estar ubicado en `entregas/anayaAndrea/README.md`, GitHub lo renderizará automáticamente debajo de la lista de archivos cuando entres a tu carpeta en la rama `entrega-003`.
# SEIBE Online — Geovisor de Instituciones EIB

Geovisor interactivo de instituciones del Sistema de Educación Intercultural Bilingüe (SEIBE), **clonado del aplicativo AMIE** con la misma arquitectura, diseño y lógica de filtros/popups, adaptado a las columnas del archivo `EIB_Data.csv`.

## 📋 Descripción

Sistema de visualización geográfica para el monitoreo de instituciones educativas EIB a nivel nacional: ubicación en mapa, filtros dinámicos, resumen estadístico y exportación.

## 📁 Estructura de Archivos

```
SEIBE-online/
│
├── index.html                      # Página principal
├── styles.css                      # Estilos (idénticos a AMIE)
├── app.js                          # Lógica principal (adaptada a EIB_Data.csv)
├── config.js                       # Configuración del sistema
├── EIB_Data.csv                    # Datos de instituciones EIB
├── logo.png                        # Logo institucional
├── provincias_simplificado.geojson # Límites provinciales
├── scripts/check_coords.js         # Validación/normalización de coordenadas (CI)
└── README.md                       # Este archivo
```

## 🚀 Instalación / Ejecución local

### Opción 1: Servidor Web Simple (Python)
```bash
python -m http.server 8000
```
Abre `http://localhost:8000`

### Opción 2: Live Server (VS Code)
Click derecho en `index.html` → "Open with Live Server"

## 📊 Formato de Datos (EIB_Data.csv)

Separador `;`. Columnas esperadas:

| Campo | Descripción |
|-------|-------------|
| Año lectivo | Periodo lectivo |
| AMIE | Código de la institución |
| longitud | Coordenada longitud (coma decimal) |
| Latitud | Coordenada latitud (coma decimal) |
| Nombre_Institución | Nombre de la institución |
| Zona | Zona administrativa |
| Provincia | Provincia |
| Cantón | Cantón |
| Parroquia | Parroquia |
| Dirección | Dirección / referencia |
| Territorio nacionalidad indígena | Nacionalidad |
| Pueblo indígena | Pueblo |
| Total estudiantes | Número de estudiantes |
| total docentes | Número de docentes |

## 🎯 Funcionalidades

- **Filtros**: Código AMIE / institución, Provincia, Cantón, Zona, Año Lectivo, Nacionalidad, Pueblo Indígena.
- **Mapa**: marcadores agrupados (clustering) con popup por institución al hacer clic — misma lógica visual que AMIE.
- **Resumen Global**: instituciones totales/filtradas, total de estudiantes y docentes, desglose por nacionalidad.
- **Limpieza de filtros** con un clic.

## 🔧 Diferencias respecto a AMIE

Este clon reutiliza el mismo layout, CSS y lógica de mapa/clustering/popup de AMIE. Los únicos cambios son:
1. **Título** de la aplicación → "Aplicativo SEIBE".
2. **Fuente de datos** → `EIB_Data.csv` (en vez de `data.csv`).
3. Los filtros "Régimen" y "Dotación" de AMIE (que no existen en este dataset) se reemplazaron por **Nacionalidad** y **Pueblo Indígena**, y se añadieron los totales de **estudiantes** y **docentes**, ya que esos son los campos disponibles en `EIB_Data.csv`.

---

**Desarrollado para:** Sistema SEIBE - Ecuador

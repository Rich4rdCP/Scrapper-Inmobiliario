# 🏠 Real Estate Scraper RD
### Plataforma de extracción, procesamiento y análisis de propiedades inmobiliarias de República Dominicana

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Requests](https://img.shields.io/badge/Requests-HTTP-2CA5E0)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-HTML%20Parsing-4B8BBE)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458?logo=pandas&logoColor=white)
![Parquet](https://img.shields.io/badge/Apache%20Parquet-Data%20Storage-50ABF1)
![GitHub](https://img.shields.io/badge/GitHub-Version%20Control-181717?logo=github)

---

## 📌 Descripción

**Real Estate Scraper RD** es una aplicación desarrollada en Python para automatizar la extracción, organización y análisis de información de propiedades inmobiliarias publicadas en plataformas digitales de República Dominicana.

El sistema reúne información de diferentes portales inmobiliarios mediante técnicas de *Web Scraping*, procesa los registros utilizando Pandas y permite exportar los resultados a formatos estructurados para su posterior consulta y análisis.

La aplicación integra tres fuentes inmobiliarias:

- **Plusval**
- **Corotos**
- **SuperCasas**

El objetivo académico original contempla recopilar hasta 200 propiedades por plataforma, con una meta de 600 registros en total.

El proyecto aplica conceptos de programación orientada a objetos, automatización de solicitudes HTTP, procesamiento de datos, almacenamiento estructurado y generación de reportes estadísticos.

## 🎯 Objetivos del proyecto

- Automatizar la recopilación de información inmobiliaria.
- Integrar diferentes fuentes de propiedades en un mismo flujo.
- Estandarizar los datos obtenidos de cada plataforma.
- Evitar registros duplicados cuando corresponda al proceso de extracción.
- Medir los tiempos de las solicitudes HTTP.
- Procesar los registros mediante DataFrames de Pandas.
- Generar reportes estadísticos y archivos reutilizables.
- Facilitar el análisis de características y precios de propiedades.

## 🌐 Fuentes de información

| Plataforma | Descripción |
|---|---|
| Plusval | Portal de propiedades inmobiliarias de República Dominicana. |
| Corotos | Plataforma de anuncios clasificados con publicaciones inmobiliarias. |
| SuperCasas | Portal especializado en bienes raíces. |

La aplicación permite seleccionar individualmente cada plataforma o ejecutar el flujo integrado desde el menú principal.

## 📊 Información recopilada

El modelo de propiedades contempla nueve campos principales:

| Campo | Descripción |
|---|---|
| Fuente | Portal del que procede el registro. |
| Nombre | Nombre o descripción de la propiedad. |
| Precio | Precio publicado. |
| Ubicación | Localización del inmueble. |
| Vendedor | Información del anunciante o asesor cuando está disponible. |
| Tamaño | Superficie o tamaño de la propiedad. |
| Habitaciones | Cantidad de habitaciones. |
| Baños | Cantidad de baños. |
| Parqueos | Cantidad de espacios de estacionamiento. |

Los campos que no estén disponibles en una publicación pueden conservarse como valores vacíos.

## ⚙️ Funcionalidades principales

### 1. Extracción automatizada

- Solicitudes HTTP mediante Requests.
- Análisis del contenido HTML con BeautifulSoup.
- Extracción de información mediante selectores CSS.
- Procesamiento de diferentes páginas de resultados.
- Reutilización de sesiones HTTP.
- Validación de información antes de crear los registros.
- Prevención de duplicados mediante los enlaces de propiedades cuando está implementada en el scraper correspondiente.

### 2. Arquitectura modular

El sistema utiliza una estructura basada en clases y módulos independientes.

- Clase base `BaseScraper`.
- Implementaciones específicas para cada plataforma.
- Modelo `Propiedad` para representar los inmuebles.
- `DataProcessor` para procesar los registros.
- `EstatusScraping` para registrar información de las ejecuciones.
- `Exportador` para generar los diferentes formatos.

### 3. Medición y seguimiento

El módulo de seguimiento registra información relacionada con:

- Fecha y hora de ejecución.
- Duración total del proceso.
- Cantidad de solicitudes HTTP.
- Tiempo individual de las solicitudes.
- Cantidad de propiedades recopiladas.
- Distribución de registros por fuente.
- Identificación de propiedades con precios máximos y mínimos cuando los datos permiten calcularlos.

### 4. Procesamiento y análisis de datos

Mediante Pandas, los registros se convierten en DataFrames para facilitar:

- Organización de propiedades.
- Consolidación de resultados.
- Consulta de registros.
- Identificación de datos faltantes.
- Detección de registros repetidos.
- Análisis de precios.
- Preparación de reportes.

### 5. Exportación de resultados

La aplicación incorpora cuatro formatos de salida:

| Archivo | Formato | Utilidad |
|---|---|---|
| `propiedades.xlsx` | Excel | Consulta y manipulación de datos tabulares. |
| `propiedades.parquet` | Parquet | Almacenamiento columnar de datos. |
| `reporte_datos.html` | HTML | Reporte estadístico generado con ydata-profiling. |
| `estatus_scraping.json` | JSON | Información de ejecución y estadísticas del proceso. |

Los archivos se guardan en la carpeta `resultados/`.

## 🛠️ Tecnologías utilizadas

### Lenguaje y procesamiento

| Tecnología | Aplicación |
|---|---|
| **Python** | Lenguaje principal de desarrollo. |
| **Pandas** | Manipulación, organización y análisis de datos. |
| **Requests** | Realización de solicitudes HTTP. |
| **BeautifulSoup4** | Análisis del HTML y extracción de información. |

### Almacenamiento y reportes

| Tecnología | Aplicación |
|---|---|
| **Apache Parquet** | Formato de almacenamiento columnar. |
| **PyArrow** | Compatibilidad y escritura de archivos Parquet. |
| **OpenPyXL** | Exportación y manejo de archivos Excel. |
| **ydata-profiling** | Generación de reportes exploratorios en HTML. |
| **JSON** | Almacenamiento de información estructurada de ejecución. |

### Bibliotecas estándar de Python

| Biblioteca | Aplicación |
|---|---|
| `time` | Medición de tiempos de ejecución y solicitudes. |
| `datetime` | Registro de fechas y horas. |
| `json` | Serialización de datos y reportes. |
| `os` | Operaciones con archivos y directorios. |
| `re` | Procesamiento de cadenas mediante expresiones regulares. |
| `urllib.parse` | Manipulación de URL y parámetros de paginación. |

### Herramientas de desarrollo

| Herramienta | Aplicación |
|---|---|
| Git | Control de versiones. |
| GitHub | Alojamiento y colaboración. |
| Visual Studio Code | Entorno de desarrollo. |
| PowerShell | Ejecución y administración del entorno en Windows. |
| pip | Instalación de dependencias. |
| venv | Aislamiento del entorno de Python. |

## 🏗️ Arquitectura del proyecto

El proyecto está organizado de manera modular para separar la extracción, representación, procesamiento y exportación de los datos.

```text
Real-Estate-Scraper-RD/
│
├── main.py
├── config.py
├── requirements.txt
├── .gitignore
│
├── scrapers/
│   ├── base_scraper.py
│   ├── plusval_scraper.py
│   ├── corotos_scraper.py
│   └── supercasas_scraper.py
│
├── models/
│   └── propiedades.py
│
├── utils/
│   ├── data_processor.py
│   └── reportes.py
│
└── resultados/
```

*Nota: la estructura representa los módulos principales identificados en el repositorio original. Los archivos adicionales deben comprobarse en la versión personal del proyecto.*

## 🔄 Flujo de funcionamiento

```text
          Selección de plataforma
                   |
                   v
          Scrapers especializados
                   |
                   v
             Requests HTTP
                   |
                   v
       BeautifulSoup procesa HTML
                   |
                   v
          Modelo de Propiedad
                   |
                   v
          DataProcessor
                   |
                   v
           DataFrame Pandas
                   |
                   v
          EstatusScraping
                   |
                   v
             Exportador
                   |
          +--------+---------+
          |        |         |
          v        v         v
        Excel   Parquet    HTML
                             
                   |
                   v
                  JSON
```

## 🚀 Instalación y ejecución

### Requisitos previos

- Python 3.12 recomendado para el entorno utilizado durante las pruebas de este proyecto.
- pip.
- Git.
- Conexión a Internet.

La versión exacta de Python y las dependencias deben confirmarse con el entorno y el archivo `requirements.txt` antes de instalar.

### 1. Clonar el repositorio

```bash
git clone https://github.com/Rich4rdCP/Real-Estate-Scraper-RD.git
```

### 2. Entrar en la carpeta

```bash
cd Real-Estate-Scraper-RD
```

### 3. Crear un entorno virtual

En Windows:

```powershell
py -3.12 -m venv .venv
```

### 4. Instalar las dependencias

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 5. Comprobar las dependencias

```powershell
.\.venv\Scripts\python.exe -m pip check
```

### 6. Ejecutar el programa

```powershell
.\.venv\Scripts\python.exe main.py
```

## 🖥️ Menú de la aplicación

El programa permite seleccionar la plataforma desde una interfaz de consola.

```text
========== SCRAPER INMOBILIARIO RD ==========

Selecciona dónde quieres buscar:

1. Plusval
2. Corotos
3. SuperCasas
4. Todas las páginas
0. Salir

Elige una opción:
```

Las opciones permiten ejecutar una fuente específica o integrar las tres en una misma ejecución.

## 📈 Estado del proyecto

| Componente | Estado documentado |
|---|---|
| Scraper de Plusval | Integrado y probado. |
| Scraper de Corotos | Integrado; prueba de ejecución realizada. |
| Scraper de SuperCasas | Integrado en el menú; pendiente completar la validación independiente. |
| Procesamiento mediante Pandas | Implementado. |
| Exportación a Excel | Generación comprobada. |
| Exportación a Parquet | Generación comprobada. |
| Reporte estadístico HTML | Generación comprobada después de corregir una dependencia. |
| Reporte de estado JSON | Generación comprobada. |
| Medición de solicitudes HTTP | Implementada. |

### Objetivo de recopilación

El planteamiento académico establece una meta de hasta 200 propiedades por plataforma:

- Plusval: hasta 200 registros.
- Corotos: hasta 200 registros.
- SuperCasas: hasta 200 registros.
- Objetivo global: hasta 600 registros.

La cantidad real obtenida depende de la disponibilidad de publicaciones, la respuesta de cada portal y las condiciones de acceso. La meta no representa una garantía de extracción en cada ejecución.

## 🔐 Consideraciones técnicas y de uso

- El proyecto tiene fines educativos y de análisis de información inmobiliaria.
- Se recomienda respetar las condiciones de uso de cada portal.
- Deben observarse las restricciones de acceso y políticas aplicables.
- Las solicitudes deben realizarse con pausas razonables.
- Los archivos generados localmente no deben incluirse innecesariamente en el control de versiones.
- La estructura de resultados debe mantenerse separada del código fuente.
- No deben almacenarse credenciales ni datos privados en el repositorio.

## 👨‍💻 Mi contribución

**Richard Cabrera Pennard — [@Rich4rdCP](https://github.com/Rich4rdCP)**

Mi contribución individual más relevante y documentada en este proyecto fue la implementación e integración del scraper de Plusval.

El trabajo incluyó:

- Desarrollo de la clase `PlusvalScraper`.
- Extracción de información de publicaciones inmobiliarias.
- Obtención de los nueve campos definidos para cada propiedad.
- Integración con `BaseScraper` y el modelo `Propiedad`.
- Recorrido de páginas de resultados.
- Registro del tiempo de las solicitudes HTTP.
- Integración con `main.py` y `DataProcessor`.
- Colaboración en el flujo de exportación a Excel, Parquet, HTML y JSON.

### Evidencia de contribución

La implementación fue presentada mediante un Pull Request fusionado en el repositorio original:

[PR #1 — Integrar scraper de Plusval con extracción de 200 propiedades](https://github.com/jhanseljazael0224-bit/Segundo-parcial/pull/1)

Esta referencia permite consultar los cambios, commits y descripción de la contribución.

## 🙌 Créditos y reconocimiento

Este proyecto se desarrolló a partir del trabajo colaborativo del equipo del repositorio original:

**[jhanseljazael0224-bit/Segundo-parcial](https://github.com/jhanseljazael0224-bit/Segundo-parcial)**

Se reconoce el trabajo del equipo y la estructura de integración que sirvieron como base para organizar los módulos de scraping, el procesamiento de datos y la generación de reportes.

Esta versión personal se presenta como parte de un portafolio de desarrollo, manteniendo la atribución correspondiente al proyecto académico original y destacando las contribuciones individuales verificables.

**Repositorio original:**  
https://github.com/jhanseljazael0224-bit/Segundo-parcial

**Contribución individual documentada:**  
https://github.com/jhanseljazael0224-bit/Segundo-parcial/pull/1

## 🚧 Posibles mejoras futuras

- Incorporar pruebas automatizadas para cada scraper.
- Añadir validaciones de calidad de datos.
- Mejorar la gestión de errores HTTP.
- Separar los resultados por plataforma para facilitar su análisis.
- Implementar registros estructurados de ejecución.
- Optimizar el proceso de paginación.
- Incorporar visualizaciones interactivas.
- Desarrollar un panel de consulta de propiedades.
- Automatizar la ejecución y actualización de los conjuntos de datos.

## 🎓 Contexto académico

Proyecto desarrollado como parte de una actividad académica de programación, con énfasis en:

- Programación orientada a objetos.
- Clases, herencia y encapsulamiento.
- Funciones y modularización.
- Solicitudes HTTP.
- Análisis y extracción de HTML.
- Procesamiento de datos.
- Exportación y almacenamiento.
- Trabajo colaborativo con Git y GitHub.

---

## 📬 Contacto

**Richard Cabrera Pennard**

GitHub: [@Rich4rdCP](https://github.com/Rich4rdCP)

Portafolio: [github.com/Rich4rdCP](https://github.com/Rich4rdCP)

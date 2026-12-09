istema de extracción, procesamiento y análisis de datos inmobiliarios para República Dominicana.

Este proyecto recopila información de diferentes portales inmobiliarios, consolida los resultados en un único conjunto de datos y genera reportes analíticos para facilitar el análisis del mercado inmobiliario.

📖 Acerca del proyecto
Este repositorio corresponde a mi versión personal de un proyecto desarrollado originalmente en equipo como parte de una asignación universitaria.

El objetivo de este repositorio es mantener, documentar y mejorar el proyecto original como parte de mi portafolio personal de desarrollo y análisis de datos.

Repositorio original del proyecto
Proyecto grupal original:

Repositorio original

Mi contribución
Desarrollo y mantenimiento de mi versión personal del proyecto.
Reorganización y documentación del código.
Mejora de la estructura del repositorio.
Adaptación para portafolio profesional.
Futuras mejoras y corrección de errores.
🚀 Características
Extracción automática de anuncios inmobiliarios.
Soporte para múltiples plataformas.
Procesamiento y limpieza de datos.
Exportación a Excel y Parquet.
Generación automática de reportes HTML.
Registro de tiempos de ejecución y métricas del scraping.
Arquitectura modular basada en Programación Orientada a Objetos.
🌐 Fuentes soportadas
Plataforma	Estado
Plusval	✅
Corotos	✅
SuperCasas	✅
🛠 Tecnologías utilizadas
Backend
Python 3
Programación Orientada a Objetos (POO)
Web Scraping
Requests
BeautifulSoup4
Procesamiento de Datos
Pandas
NumPy
Reportes y Análisis
YData Profiling
JSON
Desarrollo
Git
GitHub
VS Code
📊 Datos recopilados
Para cada propiedad el sistema intenta obtener:

Fuente de origen
Título de la propiedad
Precio
Ubicación
Vendedor
Tamaño
Habitaciones
Baños
Parqueos
Algunos datos pueden no estar disponibles dependiendo de la información proporcionada por cada plataforma.

🏗 Arquitectura del proyecto
scraper-inmobiliario-rd/
│
├── main.py
├── config.py
├── requirements.txt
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
⚙️ Flujo de trabajo
Selección de las plataformas a consultar.
Extracción automática de propiedades.
Consolidación de resultados.
Procesamiento mediante Pandas.
Generación de métricas y estadísticas.
Exportación de resultados.
📁 Archivos generados
El sistema genera automáticamente:

Archivo	Descripción
propiedades.xlsx	Base de datos en Excel
propiedades.parquet	Dataset optimizado
reporte_datos.html	Reporte estadístico
estatus_scraping.json	Métricas de ejecución
🚀 Instalación
Clonar el repositorio
git clone https://github.com/Rich4rdCP/scraper-inmobiliario-rd.git
Entrar al proyecto
cd scraper-inmobiliario-rd
Instalar dependencias
pip install -r requirements.txt
Ejecutar
python main.py
🎯 Habilidades demostradas
Este proyecto me permitió aplicar conocimientos de:

Web Scraping
Python
Programación Orientada a Objetos
Procesamiento de Datos
Automatización
Pandas
Generación de Reportes
Git y GitHub
🔮 Mejoras futuras
Optimización de la paginación.
Mayor cobertura de propiedades.
Dockerización.
Pruebas automatizadas.
CI/CD con GitHub Actions.
Exportación a bases de datos SQL.
⚠️ Aviso
Este proyecto tiene fines educativos y de aprendizaje. El uso de técnicas de scraping debe respetar las políticas y términos de servicio de cada plataforma consultada.

👨‍💻 Autor
Richard Cabrera

Repositorio de mantenimiento y evolución personal basado en un proyecto académico desarrollado originalmente en equipo.

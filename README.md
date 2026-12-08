# Real Estate Data Platform

**Plataforma de datos para el análisis y la gestión de reclamos inmobiliarios.**

Proyecto integral que combina ingeniería de datos, ciencia de datos e inteligencia artificial para transformar información en soluciones que faciliten la gestión y priorización de reclamos.

---

# 🇪🇸 Español

## 🎯 Descripción del proyecto

El proyecto aborda un problema de negocio relacionado con la gestión de reclamos urgentes en el sector inmobiliario, específicamente dentro del área de **Cuentas y Retención**.

El objetivo es desarrollar una solución que permita detectar, analizar y priorizar los reclamos que requieren atención, facilitando una respuesta oportuna y contribuyendo a preservar la relación comercial con las inmobiliarias.

Para abordar este desafío, se integran distintas disciplinas y tecnologías a lo largo del ciclo de vida de los datos: desde la ingesta y transformación de información hasta el desarrollo de modelos analíticos y aplicaciones basadas en inteligencia artificial generativa.

## 🏗️ Arquitectura de datos

La solución implementa una arquitectura de procesamiento basada en el enfoque **Medallion**, organizando los datos en tres capas:

- **Bronze:** ingesta y almacenamiento de los datos originales provenientes de distintas fuentes.
- **Silver:** limpieza, validación, transformación e integración de los datos, incorporando reglas de calidad y mecanismos de control.
- **Gold:** generación de conjuntos de datos estructurados y preparados para su explotación analítica.

Este enfoque permite organizar el procesamiento de datos, mantener su trazabilidad y facilitar su utilización en las etapas posteriores de análisis y desarrollo de soluciones inteligentes.

## 🧩 Componentes principales

### 1. Ingeniería de datos
- Ingesta e integración de datos provenientes de distintas fuentes.
- Implementación de procesos ETL.
- Arquitectura Medallion (Bronze, Silver y Gold).
- Limpieza, transformación y validación de datos.
- Reglas de calidad, controles de integridad y trazabilidad.
- Construcción de modelos dimensionales para análisis.

### 2. Ciencia de datos y Machine Learning
- Análisis exploratorio de datos (EDA).
- Ingeniería de características (*Feature Engineering*).
- Preparación de datos para modelos.
- Desarrollo y evaluación de modelos de Machine Learning.

### 3. Procesamiento de lenguaje natural (NLP)
- Procesamiento y análisis de información textual.
- Preparación y extracción de información relevante de los reclamos.
- Aplicación de técnicas de procesamiento de lenguaje natural.

### 4. Inteligencia artificial generativa
- **Text-to-SQL:** asistente para consultar datos estructurados mediante lenguaje natural, incorporando mecanismos de seguridad.
- **RAG (Retrieval-Augmented Generation):** recuperación de información sobre reclamos y protocolos para enriquecer las respuestas de modelos de lenguaje.
- **Agentes de IA:** desarrollo de un agente Copiloto de Retención para facilitar la consulta de información y asistir en la gestión de reclamos.
- **Chatbot web:** interfaz de interacción con el agente inteligente.

## 🗂️ Fuente de datos

La fuente principal es el **paquete de datos de Properati**, proporcionado para el desarrollo del proyecto.

Los datos se utilizan para trabajar con información relacionada con inmobiliarias, reclamos y consultas, permitiendo desarrollar los distintos procesos de integración, análisis y generación de soluciones inteligentes.

El paquete debe descargarse y ubicarse localmente en:

`data/raw/ProperatiData/`

> **Nota:** los datos internos incluidos en el paquete son ficticios. La carpeta `data/` está excluida del repositorio para evitar subir archivos de datos locales.

## 🗂️ Estructura del repositorio

El proyecto está organizado en módulos que separan el procesamiento de datos, los componentes analíticos y las aplicaciones de inteligencia artificial. Los notebooks y documentos se encuentran agrupados según las distintas etapas de desarrollo.

```text
.
├── data/                              # Datos locales, excluidos de Git
│   ├── raw/ProperatiData/             # Fuentes originales
│   ├── bronze/                        # Datos ingeridos
│   ├── silver/                        # Datos limpios e integrados
│   └── gold/                          # Datos preparados para análisis
│
├── notebooks/                         # Exploración y desarrollo por etapas
│   ├── E0-exploracion/
│   ├── E1-ingenieria-datos/
│   ├── E2-features-modelos/
│   ├── E3-nlp/
│   ├── E4-text-to-sql-rag/
│   └── E5-agentes/
│
├── src/                               # Código fuente y módulos reutilizables
│   ├── medallion/                     # Pipeline de ingeniería de datos
│   │   ├── bronze/                    # Ingesta de fuentes originales
│   │   ├── silver/                    # Limpieza, integración y calidad
│   │   ├── gold/                      # Construcción de dimensiones y hechos
│   │   └── pipeline.py                # Orquestación Bronze → Silver → Gold
│   │
│   ├── features/                      # Ingeniería de características
│   ├── models/                        # Modelos de Machine Learning
│   ├── nlp/                           # Procesamiento de lenguaje natural
│   ├── text_to_sql/                   # Asistente Text-to-SQL
│   ├── rag/                           # Recuperación aumentada de información
│   └── agents/                        # Agentes inteligentes y chatbot web
│
├── docs/                              # Documentación técnica
│   ├── bronze/
│   ├── silver/                        # Esquemas, reglas y cuarentenas
│   ├── gold/                          # Modelo dimensional, linaje y contratos
│   ├── e4/                            # Evaluaciones de Text-to-SQL y RAG
│   ├── e5/                            # Evaluación del agente
│   └── arquitectura_medallion.md      # Arquitectura, decisiones y escalabilidad
│
├── tests/                             # Pruebas automatizadas
│
├── .env.example                       # Plantilla de variables de entorno
├── .gitignore                         # Archivos y datos excluidos de Git
├── exportar_gold_local.py             # Exportación de Gold a SQLite local
├── iniciar_chatbot.py                 # Inicio del chatbot web
├── asistente.md                       # Documentación de Text-to-SQL y RAG
├── agente.md                          # Documentación del agente inteligente
├── ficha.md                           # Ficha general del proyecto
└── README.md                          # Documentación principal
```

### Etapas de desarrollo

| Etapa | Descripción |
|---|---|
| **E0 – Exploración** | Exploración inicial de los datos y comprensión del problema de negocio. |
| **E1 – Ingeniería de datos** | Ingesta, limpieza, integración y transformación mediante Arquitectura Medallion. |
| **E2 – Features y modelos** | Ingeniería de características, preparación de datos y desarrollo de modelos. |
| **E3 – NLP** | Procesamiento y análisis de información textual. |
| **E4 – Text-to-SQL y RAG** | Desarrollo de herramientas para consultar datos y recuperar información mediante lenguaje natural. |
| **E5 – Agentes** | Desarrollo de un agente inteligente para asistir en la gestión y priorización de reclamos. |

## 🚀 Puesta en marcha

### Requisitos previos

- Python 3.10 o superior.
- Visual Studio Code.
- Acceso a un workspace de Databricks para ejecutar los notebooks de ingeniería de datos.
- Paquete de datos de Properati.
- Extensión de Databricks para Visual Studio Code.

### Configuración inicial

1. Clonar el repositorio y abrirlo en Visual Studio Code.
2. Descargar el paquete de datos de Properati y ubicar sus fuentes en `data/raw/ProperatiData/`.
3. Configurar la extensión de Databricks con el workspace correspondiente y esperar a que finalice la sincronización.
4. Consultar la documentación específica de cada etapa antes de ejecutar sus notebooks.

### Ejecución de la ingeniería de datos

Para ejecutar el flujo completo de la primera etapa, utilizar:

`notebooks/E1-ingenieria-datos/04_pipeline_completo.py`

También es posible ejecutar cada capa de manera independiente:

- `01_bronze.py`: ingesta de datos originales.
- `02_silver.py`: limpieza, integración y validación.
- `03_gold.py`: construcción de los conjuntos de datos analíticos.

Para conocer los parámetros, requisitos y resultados esperados, consultar la [guía de Ingeniería de Datos (E1)](notebooks/E1-ingenieria-datos/README.md).

Documentación complementaria:

- [Arquitectura Medallion](docs/arquitectura_medallion.md)
- [Guía de la capa Silver](docs/silver/README.md)
- [Modelo dimensional Gold](docs/gold/modelo_gold.md)
- [Linaje de datos Gold](docs/gold/linaje_gold.md)

## 🤖 Ejecución del Agente Copiloto de Retención

La solución desarrollada en la quinta etapa incluye un agente inteligente con una interfaz web que permite interactuar con los datos de la capa Gold y consultar información relacionada con inmobiliarias, reclamos, consultas y protocolos.

El chatbot puede ejecutarse localmente utilizando Python 3.10 o superior y una clave API propia de Google Gemini.

### 1. Configuración de la API de Gemini

1. Ingresar a [Google AI Studio – API Keys](https://aistudio.google.com/apikey).
2. Iniciar sesión con una cuenta de Google.
3. Seleccionar **Create API key**.
4. Copiar la clave generada.
5. Configurarla localmente mediante alguna de las siguientes alternativas:

**Opción A – Configuración automática**

Ejecutar:

```bash
python iniciar_chatbot.py
```

Si no existe un archivo `.env`, el script solicita la clave API y la guarda localmente.

**Opción B – Configuración manual**

Copiar `.env.example` como `.env` en la raíz del proyecto y completar las variables:

```env
LLM_PROVIDER=gemini
GEMINI_API_KEY=tu_api_key
GEMINI_MODEL=gemini-3.1-flash-lite
```

> 🔒 **Seguridad:** el archivo `.env` está excluido mediante `.gitignore`. Nunca se deben subir credenciales, claves API o tokens al repositorio.

### 2. Conexión a los datos de Gold

Como la carpeta `data/` está excluida de Git, es necesario disponer de una copia local de la base de datos Gold para utilizar todas las funcionalidades del agente sin conectarse directamente a Databricks.

Se ofrecen tres alternativas:

**Opción 1 – Descargar la base SQLite**

1. Acceder a la [carpeta de Google Drive con los datos del proyecto](https://drive.google.com/drive/folders/1SbkBs0vCxuXbNzebdM6yYrvysPQT-Na0?usp=sharing).
2. Descargar el archivo `gold_local.sqlite`.
3. Ubicarlo en `data/gold/gold_local.sqlite`.
4. Ejecutar el chatbot:

```bash
python iniciar_chatbot.py
```

Esta alternativa permite utilizar la base completa sin necesidad de configurar Databricks localmente.

**Opción 2 – Exportar los datos desde Databricks**

Si se dispone de acceso al workspace de Databricks, es posible generar una copia local de Gold.

1. Configurar las variables `DATABRICKS_HOST` y `DATABRICKS_TOKEN` en `.env`.
2. Instalar las dependencias del proyecto utilizando `uv`:

```bash
python -m pip install --user uv
python -m uv sync --frozen
```

3. Ejecutar el exportador:

```bash
python exportar_gold_local.py
```

Para iniciar automáticamente el chatbot al finalizar la exportación:

```bash
python exportar_gold_local.py --iniciar
```

También es posible realizar la exportación desde el notebook `notebooks/E5-agentes/01_evaluacion_agente.py`, modificando el parámetro `Exportar snapshot SQLite`.

**Opción 3 – Conexión en vivo a Databricks Serverless**

Si se dispone de las credenciales y del entorno configurado, es posible conectar el agente directamente al workspace:

```bash
python iniciar_chatbot.py --databricks
```

### 3. Comandos disponibles

```bash
# Iniciar el chatbot y abrir el navegador
python iniciar_chatbot.py

# Iniciar utilizando un puerto específico
python iniciar_chatbot.py --port 8080

# Iniciar sin abrir el navegador automáticamente
python iniciar_chatbot.py --no-browser

# Exportar los datos Gold desde Databricks
python exportar_gold_local.py

# Exportar Gold e iniciar el chatbot
python exportar_gold_local.py --iniciar

# Conectarse directamente a Databricks Serverless
python iniciar_chatbot.py --databricks

# Ejecutar las pruebas automatizadas
python -m unittest discover -s tests
```

El servidor web se inicia por defecto en `http://127.0.0.1:8000`.

> **Modo de prueba:** si no se encuentra una base SQLite local ni se utiliza la conexión a Databricks, el chatbot puede iniciarse con una muestra mínima de prueba de 15 cuentas. Esta modalidad está destinada a pruebas de interfaz y tests unitarios, no a utilizar la base completa.

### Documentación adicional

Para conocer los detalles técnicos de las soluciones de inteligencia artificial, consultar:

- [asistente.md](asistente.md): documentación de Text-to-SQL y RAG (E4).
- [agente.md](agente.md): documentación del Agente Copiloto de Retención (E5).

---

## 🇬🇧 English

## 🎯 Project Overview

This project addresses a business challenge related to the management of urgent claims in the real estate sector, specifically within the **Accounts and Retention** department.

The goal is to develop a solution capable of detecting, analyzing, and prioritizing claims that require attention, helping teams respond promptly and maintain strong business relationships with real estate agencies.

To address this challenge, the project integrates different disciplines and technologies throughout the data lifecycle, from data ingestion and transformation to analytical modeling and generative AI applications.

## 🏗️ Data Architecture

The solution implements a data processing architecture based on the **Medallion Architecture**, organizing data into three layers:

- **Bronze:** ingestion and storage of raw data from different sources.
- **Silver:** data cleaning, validation, transformation, and integration, including quality rules and control mechanisms.
- **Gold:** creation of structured datasets ready for analytical consumption.

This approach provides an organized data processing workflow, improves traceability, and facilitates the use of data in subsequent analytical and intelligent applications.

## 🧩 Main Components

### 1. Data Engineering
- Data ingestion and integration from multiple sources.
- ETL processes.
- Medallion Architecture (Bronze, Silver, and Gold).
- Data cleaning, transformation, and validation.
- Data quality rules, integrity checks, and traceability.
- Dimensional modeling for analytical purposes.

### 2. Data Science and Machine Learning
- Exploratory Data Analysis (EDA).
- Feature Engineering.
- Data preparation for modeling.
- Machine Learning model development and evaluation.

### 3. Natural Language Processing (NLP)
- Text processing and analysis.
- Preparation and extraction of relevant information from claims.
- Application of Natural Language Processing techniques.

### 4. Generative Artificial Intelligence
- **Text-to-SQL:** an assistant for querying structured data using natural language, incorporating security mechanisms.
- **RAG (Retrieval-Augmented Generation):** information retrieval from claims and protocols to enhance language model responses.
- **AI Agents:** development of a Retention Copilot Agent to support information retrieval and claims management.
- **Web Chatbot:** an interactive interface for communicating with the intelligent agent.

## 🗂️ Data Sources

The primary data source is the **Properati dataset package** provided for the project.

It contains information related to real estate agencies, claims, and inquiries, supporting the development of data integration, analytical workflows, and intelligent applications.

The dataset must be downloaded and placed locally in:

`data/raw/ProperatiData/`

> **Note:** the internal data included in the package is fictitious. The `data/` directory is excluded from Git to prevent local data files from being uploaded to the repository.

## 🗂️ Repository Structure

The repository is organized into modules that separate data processing, analytical components, and artificial intelligence applications. Notebooks and documentation are grouped according to the different development stages.

```text
.
├── data/                              # Local data, excluded from Git
│   ├── raw/ProperatiData/             # Original data sources
│   ├── bronze/                        # Ingested data
│   ├── silver/                        # Cleaned and integrated data
│   └── gold/                          # Analytics-ready data
│
├── notebooks/                         # Exploration and development stages
│   ├── E0-exploracion/
│   ├── E1-ingenieria-datos/
│   ├── E2-features-modelos/
│   ├── E3-nlp/
│   ├── E4-text-to-sql-rag/
│   └── E5-agentes/
│
├── src/                               # Source code and reusable modules
│   ├── medallion/                     # Data engineering pipeline
│   │   ├── bronze/                    # Original data ingestion
│   │   ├── silver/                    # Data cleaning, integration and quality
│   │   ├── gold/                      # Fact and dimension tables
│   │   └── pipeline.py                # Bronze → Silver → Gold orchestration
│   │
│   ├── features/                      # Feature engineering
│   ├── models/                        # Machine Learning models
│   ├── nlp/                           # Natural Language Processing
│   ├── text_to_sql/                   # Text-to-SQL assistant
│   ├── rag/                           # Retrieval-Augmented Generation
│   └── agents/                        # Intelligent agents and web chatbot
│
├── docs/                              # Technical documentation
│   ├── bronze/
│   ├── silver/                        # Schemas, rules and quarantines
│   ├── gold/                          # Dimensional model, lineage and contracts
│   ├── e4/                            # Text-to-SQL and RAG evaluations
│   ├── e5/                            # Agent evaluation
│   └── arquitectura_medallion.md      # Architecture, design decisions and scalability
│
├── tests/                             # Automated tests
│
├── .env.example                       # Environment variables template
├── .gitignore                         # Files and data excluded from Git
├── exportar_gold_local.py             # Gold export to local SQLite
├── iniciar_chatbot.py                 # Web chatbot launcher
├── asistente.md                       # Text-to-SQL and RAG documentation
├── agente.md                          # Intelligent agent documentation
├── ficha.md                           # General project information
└── README.md                          # Main documentation
```

### Development Stages

| Stage | Description |
|---|---|
| **E0 – Exploration** | Initial data exploration and business problem understanding. |
| **E1 – Data Engineering** | Data ingestion, cleaning, integration, and transformation using Medallion Architecture. |
| **E2 – Features and Models** | Feature engineering, data preparation, and model development. |
| **E3 – NLP** | Text processing and analysis. |
| **E4 – Text-to-SQL and RAG** | Development of tools for querying data and retrieving information through natural language. |
| **E5 – Agents** | Development of an intelligent agent to assist with claims management and prioritization. |

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later.
- Visual Studio Code.
- Access to a Databricks workspace for running data engineering notebooks.
- Properati dataset package.
- Databricks extension for Visual Studio Code.

### Initial Setup

1. Clone the repository and open it in Visual Studio Code.
2. Download the Properati dataset package and place its source files in `data/raw/ProperatiData/`.
3. Configure the Databricks extension with the appropriate workspace and wait for synchronization to finish.
4. Refer to the documentation for each development stage before executing its notebooks.

### Running the Data Engineering Pipeline

To execute the complete workflow from the first stage, run:

`notebooks/E1-ingenieria-datos/04_pipeline_completo.py`

Each layer can also be executed independently:

- `01_bronze.py`: ingestion of original data.
- `02_silver.py`: data cleaning, integration, and validation.
- `03_gold.py`: creation of analytical datasets.

For configuration parameters, requirements, and expected results, refer to the [Data Engineering (E1) guide](notebooks/E1-ingenieria-datos/README.md).

Additional documentation:

- [Medallion Architecture](docs/arquitectura_medallion.md)
- [Silver Layer Guide](docs/silver/README.md)
- [Gold Dimensional Model](docs/gold/modelo_gold.md)
- [Gold Data Lineage](docs/gold/linaje_gold.md)

## 🤖 Running the Retention Copilot Agent

The solution developed in the fifth stage includes an intelligent agent with a web interface that allows users to interact with Gold layer data and retrieve information about real estate agencies, claims, inquiries, and protocols.

The chatbot can run locally using Python 3.10 or later and a personal Google Gemini API key.

### 1. Configuring the Gemini API

1. Visit [Google AI Studio – API Keys](https://aistudio.google.com/apikey).
2. Sign in with a Google account.
3. Select **Create API key**.
4. Copy the generated key.
5. Configure it locally using one of the following methods:

**Option A – Automatic configuration**

Run:

```bash
python iniciar_chatbot.py
```

If a `.env` file does not exist, the script prompts for the API key and saves it locally.

**Option B – Manual configuration**

Copy `.env.example` to `.env` in the project root and configure the variables:

```env
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_api_key
GEMINI_MODEL=gemini-3.1-flash-lite
```

> 🔒 **Security:** the `.env` file is excluded through `.gitignore`. API keys, credentials, and tokens must never be uploaded to the repository.

### 2. Connecting to Gold Data

Since the `data/` directory is excluded from Git, a local copy of the Gold database is required to use the complete agent functionality without connecting directly to Databricks.

Three alternatives are available:

**Option 1 – Download the SQLite database**

1. Access the [Google Drive folder containing the project data](https://drive.google.com/drive/folders/1SbkBs0vCxuXbNzebdM6yYrvysPQT-Na0?usp=sharing).
2. Download `gold_local.sqlite`.
3. Place it in `data/gold/gold_local.sqlite`.
4. Run the chatbot:

```bash
python iniciar_chatbot.py
```

This option allows the complete database to be used without configuring Databricks locally.

**Option 2 – Export data from Databricks**

If Databricks workspace access is available, a local Gold database can be generated.

1. Configure `DATABRICKS_HOST` and `DATABRICKS_TOKEN` in `.env`.
2. Install the project dependencies using `uv`:

```bash
python -m pip install --user uv
python -m uv sync --frozen
```

3. Run the export script:

```bash
python exportar_gold_local.py
```

To automatically start the chatbot after exporting:

```bash
python exportar_gold_local.py --iniciar
```

The export can also be performed from the `notebooks/E5-agentes/01_evaluacion_agente.py` notebook by changing the `Exportar snapshot SQLite` parameter.

**Option 3 – Live connection to Databricks Serverless**

If credentials and the environment are configured, the agent can connect directly to the workspace:

```bash
python iniciar_chatbot.py --databricks
```

### 3. Available Commands

```bash
# Start the chatbot and open the browser
python iniciar_chatbot.py

# Start using a custom port
python iniciar_chatbot.py --port 8080

# Start without automatically opening the browser
python iniciar_chatbot.py --no-browser

# Export Gold data from Databricks
python exportar_gold_local.py

# Export Gold and start the chatbot
python exportar_gold_local.py --iniciar

# Connect directly to Databricks Serverless
python iniciar_chatbot.py --databricks

# Run automated tests
python -m unittest discover -s tests
```

By default, the web server runs at `http://127.0.0.1:8000`.

> **Testing mode:** if no local SQLite database is available and the Databricks connection is not enabled, the chatbot can start with a minimal test dataset containing 15 accounts. This mode is intended for interface testing and offline unit tests, not for working with the complete database.

### Additional Documentation

For further technical details about the artificial intelligence solutions, refer to:

- [asistente.md](asistente.md): Text-to-SQL and RAG documentation (E4).
- [agente.md](agente.md): Retention Copilot Agent documentation (E5).

---

## 📚 Academic Context

Proyecto desarrollado en el marco de la cátedra de Ciencia de Datos de la carrera de Ingeniería en Sistemas de Información de la Universidad Tecnológica Nacional (UTN), Facultad Regional Resistencia, Argentina.

Project developed as part of the Data Science course within the Information Systems Engineering degree program at Universidad Tecnológica Nacional (UTN), Facultad Regional Resistencia, Argentina.

**Repositorio original / Original repository:** [CienciadeDatos2026/labintegrador-small-table](https://github.com/CienciadeDatos2026/labintegrador-small-table)

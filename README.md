# 🤖 RAG System con LangChain, LangGraph y PGVector

## 📋 Descripción General

Este proyecto implementa un sistema de Generación Aumentada por Recuperación (RAG) para responder preguntas usando documentos PDF como fuente de contexto. El flujo combina búsqueda vectorial, embeddings semánticos y un modelo de lenguaje local para generar respuestas útiles y contextualizadas.

### Características principales

- ✅ Ingesta automática de documentos PDF
- ✅ Segmentación inteligente de texto en chunks
- ✅ Embeddings semánticos con Sentence Transformers
- ✅ Búsqueda vectorial con PostgreSQL + PGVector
- ✅ Respuestas generadas con Ollama y Llama 3.2
- ✅ Flujo guiado con LangGraph

### 🛠️ Stack tecnológico

| Componente | Propósito |
| --- | --- |
| LangChain | Integración entre LLM, embeddings y vectores |
| LangGraph | Orquestación del flujo RAG |
| PostgreSQL + PGVector | Almacenamiento y búsqueda vectorial |
| Ollama (Llama 3.2) | Modelo de lenguaje local |
| Sentence Transformers | Generación de embeddings |

---

## 🚀 Inicio rápido

### 1️⃣ Iniciar la base de datos

```bash
docker compose up -d
```

> Este paso levanta PostgreSQL en local para guardar los embeddings.

### 2️⃣ Instalar dependencias

```bash
pip install -r requirements.txt
```

> Si es tu primera vez, este comando prepara todo lo necesario para ejecutar el proyecto.

### 3️⃣ Ingestar documentos

```bash
python app/ingestion.py
```

> Este comando lee los PDFs de la carpeta `data/` y los convierte en vectores.

### 4️⃣ Ejecutar el sistema RAG

```bash
python app/rag_graph.py
```

> Aquí puedes hacer preguntas en la terminal y recibir respuestas basadas en el contenido indexado.

---

## 💡 Ejemplos de uso

### Ejemplo 1: consulta sencilla

**Entrada:**

```text
¿Qué es una variable en Python?
```

**Salida esperada:**

```text
Una variable es un nombre que almacena un valor y puede cambiar durante la ejecución del programa.
```

### Ejemplo 2: consulta técnica

**Entrada:**

```text
¿Qué diferencia hay entre listas y tuplas?
```

**Salida esperada:**

```text
Las listas son mutables y pueden cambiar, mientras que las tuplas son inmutables.
```

### Ejemplo 3: respuesta no encontrada

**Entrada:**

```text
¿Cómo integrar esto con Kubernetes?
```

**Salida esperada:**

```text
No encontré información sobre ese tema en los documentos cargados.
```

---

## 📁 Estructura del proyecto

```text
rag-system-feature-initial_setup/
├── app/
│   ├── config.py              # Configuración central
│   ├── embeddings.py          # Creación de embeddings
│   ├── llm.py                 # Modelo LLM con Ollama
│   ├── vector_store.py        # Conexión al vector store
│   ├── ingestion.py           # Ingesta de documentos PDF
│   └── rag_graph.py           # Flujo principal del RAG
├── data/                      # Archivos PDF usados como contexto
├── docker-compose.yml         # Servicio de PostgreSQL
├── requirements.txt           # Dependencias Python
└── README.md                  # Documentación del proyecto
```

---

## ⚙️ Configuración

Puedes ajustar los valores principales en `app/config.py`:

```python
CONNECTION = "postgresql+psycopg://postgres:postgres@localhost:5432/ragdb"
EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"
LLM_MODEL = "llama3.2"
```

> Si quieres cambiar el modelo, edita ese archivo con cuidado.

---

## 🧠 Cómo funciona

```text
Usuario -> Busca contexto relevante -> Genera respuesta con LLM
```

El proceso es simple:

1. Se cargan los PDFs.
2. Se dividen en chunks.
3. Se convierten a embeddings.
4. Se almacenan en PGVector.
5. Se recupera contexto relevante.
6. Se genera la respuesta final con Ollama.

---

## 🧰 Comandos útiles

### Limpiar el vector store

```bash
python app/reset_vector_store.py
```

### Probar conexión a la base de datos

```bash
python test_connection.py
```

### Ver logs de Docker

```bash
docker compose logs -f postgres
```

---

## 🐛 Solución de problemas

### Error de conexión a PostgreSQL

```bash
docker compose ps
docker compose restart postgres
```

### Ollama no responde

Asegúrate de ejecutar:

```bash
ollama serve
ollama pull llama3.2
```

### Respuestas muy generales

- Revisa que el PDF haya sido indexado correctamente.
- Verifica que la base de datos esté corriendo.
- Prueba con una pregunta más específica.

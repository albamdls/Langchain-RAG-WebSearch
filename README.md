# 📚 LangChain + HuggingFace + RAG + WebSearch

Este proyecto muestra cómo crear un agente con **LangChain 1.x**, utilizando:
- Embeddings de **HuggingFace**
- **Text Splitters** para dividir documentos
- **ChromaDB** como vector store
- **Tavily WebSearch** para recuperar información en tiempo real
- Variables de entorno mediante `.env`

---

## 🗂 Estructura del proyecto

```bash
.
├── langchain_RAG_WebSearch.ipynb    # Notebook principal
├── .env.example                     # Ejemplo de credenciales
├── requirements.txt                 # Dependencias exactas
└── README.md                        
```

## 🚀 1. Requisitos

Antes de empezar, necesitas instalar:

- **Python 3.12** (recomendado; LangChain 1.x puede fallar en Windows con Python 3.13)
- **uv** para gestionar el entorno virtual

Instalar uv:

```bash
pip install uv
```


## 🧪 2. Crear y activar el entorno virtual

Desde la carpeta raíz del proyecto, crearemos el entorno virtual con el siguiente comando:

```bash
uv venv
```

Activamos el entorno:

```bash
# Windows
.venv\Scripts\activate
```

📦 3. Instalar dependencias

El archivo requirements.txt contiene las versiones exactas usadas para este proyecto. Instálalas con:

```bash
uv pip install -r requirements.txt --link-mode=copy
```

❗ Nota: --link-mode=copy evita problemas típicos de Windows con hardlinks, sobre todo si el proyecto.

Si te da error al ejecutar el comando anterior, prueba a borrar el entorno virtual y crearlo de nuevo. Una vez estés dentro del nuevo entorno virtual, ejecuta el siguiente comando:

```bash
pip install -r requirements.txt
```

## 🔐 4. Crear tu archivo .env

Crea un archivo .env siguiendo la estructura del archivo `.env.example`

Edita .env y añade tus claves, por ejemplo:

```bash
TAVILY_API_KEY=tu_api_key
HUGGINGFACE_API_KEY=tu_api_key
```

## 📓 5. Ejecutar el notebook en VS Code

- Abre el proyecto en VS Code
- Abre el archivo langchain_RAG_WebSearch.ipynb
- Arriba a la derecha → Select Kernel
- Elige: `.\.venv\Scripts\python.exe` (que es el entorno virtuual que acabas de crear)

Ejecuta las celdas 🚀

## 🤖 6. ¿Qué hace exactamente este notebook?

El notebook implementa:

✔ Embeddings con HuggingFace — Para convertir texto en vectores semánticos.  
✔ División de textos con Text Splitters — Para procesar documentos largos de forma eficiente.  
✔ ChromaDB — Para almacenar y recuperar los documentos relevantes.  
✔ Búsqueda Web con Tavily — El agente puede buscar información en internet en tiempo real.  
✔ Agente LangChain — Combina la búsqueda web + base vectorial para responder preguntas.

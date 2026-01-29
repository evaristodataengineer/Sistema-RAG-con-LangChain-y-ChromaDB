# 🚀 Sistema RAG con LangChain y ChromaDB

Sistema de Recuperación Aumentada por Generación (RAG) para consultas sobre documentación técnica de Data Engineering utilizando IA.

## 🎯 ¿Qué es este proyecto?

Un sistema RAG completo que permite hacer preguntas sobre documentos PDF técnicos y obtener respuestas contextualizadas generadas por IA. El sistema combina búsqueda semántica con modelos de lenguaje para proporcionar respuestas precisas basadas en la documentación.

## 🛠️ Stack Tecnológico

- **LangChain** - Orquestación del flujo RAG
- **ChromaDB** - Base de datos vectorial
- **Sentence Transformers** - Generación de embeddings
- **Google Gemini** - Modelo de lenguaje (LLM)
- **PyPDF** - Procesamiento de documentos PDF

## 📋 Requisitos

```bash
pip install langchain langchain-community langchain-core langchain-text-splitters
pip install langchain-google-genai langchain-huggingface
pip install chromadb pypdf sentence-transformers google-generativeai
```

## 🔑 Configuración

1. Obtén una API Key de Google Gemini en [Google AI Studio](https://aistudio.google.com/apikey)
2. Configura la variable de entorno o ingrésala cuando el notebook lo solicite

## 🏗️ Arquitectura del Sistema

```
📄 PDFs → 📝 Chunking → 🔢 Embeddings → 💾 ChromaDB
                                            ↓
❓ Query → 🔍 Retrieval → 📋 Context → 🤖 Gemini → 💬 Respuesta
```

## 🚀 Uso

El notebook está organizado en 15 secciones que cubren:

1. **Instalación** - Dependencias necesarias
2. **Configuración** - API Keys y credenciales
3. **Carga de documentos** - Procesamiento de PDFs
4. **Text Splitting** - División en chunks optimizados
5. **Embeddings** - Vectorización del contenido
6. **Vector Store** - Almacenamiento en ChromaDB
7. **Retriever** - Configuración de búsqueda
8. **LLM** - Integración con Gemini
9. **RAG Chain** - Construcción del pipeline completo
10. **Testing** - Pruebas del sistema
11. **Chat interactivo** - Interfaz de consultas
12. **Citaciones** - RAG con fuentes
13. **Evaluación** - Métricas de calidad

## 💡 Características Principales

- ✅ Procesamiento automático de PDFs
- ✅ Chunking inteligente con solapamiento
- ✅ Búsqueda por similitud semántica
- ✅ Respuestas contextualizadas con citaciones
- ✅ Sistema de evaluación básico
- ✅ Interfaz de chat interactivo

## 📊 Parámetros Configurables

- **chunk_size**: 1000 caracteres
- **chunk_overlap**: 200 caracteres
- **modelo embeddings**: all-MiniLM-L6-v2
- **LLM**: Gemini 1.5 Flash
- **temperatura**: 0.3
- **documentos recuperados**: 4

## 🎓 Aprendizajes Clave

Este proyecto demuestra:
- Implementación completa de un sistema RAG
- Integración de múltiples tecnologías de IA
- Optimización de chunking y retrieval
- Evaluación de sistemas de IA generativa
- Buenas prácticas en Data Engineering

## 🔮 Mejoras Futuras

- Chunking semántico avanzado
- Reranking con modelos especializados
- Hybrid Search (vectorial + BM25)
- Evaluación con RAGAS
- RAG conversacional con memoria
- Agentic RAG con LangGraph

## 📚 Recursos

- [LangChain Documentation](https://python.langchain.com/)
- [ChromaDB Documentation](https://docs.trychroma.com/)
- [Google AI Studio](https://aistudio.google.com/)

---

**Nota**: El notebook incluye explicaciones detalladas de cada paso. Consulta `rag_langchain_personalizado.ipynb` para el código completo y comentarios.

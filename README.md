# Sistema RAG Local Especializado en Ciberseguridad

Este repositorio contiene un sistema de **Generación Aumentada por Recuperación (RAG)** ejecutado completamente en local, desarrollado sobre la plataforma **Langflow**, orientado a funcionar como un analista experto en ciberseguridad.

El objetivo principal es permitir la interacción en lenguaje natural con guías de seguridad y manuales técnicos. El sistema recupera el contexto relevante desde los documentos proporcionados por el usuario y lo procesa mediante un modelo de lenguaje local, garantizando que las respuestas se basen exclusivamente en dicha documentación y preservando la privacidad total de los datos.

## Puesta en marcha

Para iniciar el prototipo y replicar el entorno, sigue estos pasos:

1. **Servicios locales:** Asegúrate de tener activos en tu equipo el motor de inferencia **Ollama** con los modelos necesarios ya descargados, y la base de datos vectorial **Qdrant**.
2. **Importar el flujo:** Carga el archivo `.json` de este repositorio en la interfaz local de **Langflow**.
3. **Carga e indexación de documentos:** En el componente de lectura *Read File*, selecciona tu propia documentación en formato Markdown, ya que se recomienda para estructurar y preservar la jerarquía de la información. Después, ejecuta el flujo una única vez para indexar toda la información en la base de datos local.
4. **Consulta en el playground:** Utiliza la interfaz de chat para realizar consultas sobre normativas, escenarios o incidentes de seguridad, obteniendo respuestas basadas exclusivamente en tus documentos.

## Componentes del flujo

La arquitectura está diseñada de manera modular conectando los siguientes nodos especializados:

- **Read File:** Carga documentos y extrae el contenido en bruto.
- **Split Text:** Divide el texto en fragmentos para facilitar su procesamiento por el modelo.
- **Ollama Embeddings:** Convierte el contenido en representaciones vectoriales para su análisis semántico.
- **Qdrant:** Almacena los vectores y permite búsquedas por similitud en tiempo real.
- **Advanced Parser:** Elimina metadatos y deja únicamente el texto relevante para el modelo.
- **Prompt Template:** Define el comportamiento del asistente y las reglas del sistema RAG.
- **Ollama (LLM) + Chat Input/Output:** Procesa las consultas del usuario y genera respuestas basadas en la información recuperada.

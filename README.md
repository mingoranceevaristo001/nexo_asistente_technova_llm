# NEXO — Asistente de TechNova

NEXO es un chat que permite conversar con un modelo de reglas o con un modelo de lenguaje. La interfaz web es la forma principal de usarlo.

## Requisitos

- Python 3.9 o posterior.
- Una clave de Groq y conexión a internet si quieres usar **NEXO · LLM**. **NEXO · Reglas** funciona sin clave.

## Instalar y arrancar

Desde la carpeta raíz del proyecto, instala las dependencias:

```bash
python -m pip install -r nexo/requirements.txt
```

Inicia la aplicación:

```bash
cd nexo
python main.py
```

Abre [http://127.0.0.1:5000](http://127.0.0.1:5000) en el navegador.

## Elegir el modelo

- **NEXO · Reglas** funciona sin conexión y responde a funciones básicas.
- **NEXO · LLM** permite hacer preguntas abiertas y requiere una clave de Groq.

Para configurar la clave, crea `nexo/.env` con este contenido:

```dotenv
GROQ_API_KEY=tu_clave_de_groq
```

Reemplaza el ejemplo por tu clave real. No la compartas ni subas el archivo `.env` a GitHub.

## Conversaciones

Usa **Nuevo chat** para empezar una conversación. Puedes volver a abrir chats anteriores desde la barra lateral o eliminarlos con el botón de papelera. Los chats se guardan en `nexo/datos/` en este equipo; evita incluir información confidencial.

Para usar la interfaz de consola en lugar de la web, ejecuta `python main.py --terminal` desde la carpeta `nexo/`.

Las respuestas de un modelo de lenguaje pueden contener errores; comprueba la información importante antes de utilizarla.


## Preguntas EXTRA
1. En el Tema 2 conectaréis un LLM real. ¿Qué clase o clases tendréis que crear y cuáles tendréis que
modificar? ¿Por qué?
En NEXO crearíamos ModeloLLM en modelo_llm.py. Hereda de Modelo y se encarga de conectar con la API de Groq, transmitir la respuesta por fragmentos y registrar el uso de tokens. También aprovecha ModeloReglas para detectar cuándo una petición debe ejecutar una herramienta.
Para poder elegirlo desde la aplicación, integraríamos la opción en las capas de presentación: chat_consola.py ofrece el comando /modelo llm, y web.py permite cambiar de modelo desde la interfaz web. No hace falta sustituir el modelo en main.py: NEXO puede arrancar con ModeloReglas y cambiar a ModeloLLM cuando se solicite. El agente y las herramientas siguen usando el mismo contrato responder(), así que no hay que rehacerlos.

2. ¿Por qué get_mensajes() devuelve una copia de la lista y no la lista original? ¿Qué podría pasar si
no?
Devuelve una copia para que otras partes del programa puedan consultar los mensajes, pero no cambiar directamente la lista original. Si devolviera la lista original, alguien podría añadir o borrar mensajes sin pasar por `agregar()`. En ese caso se podrían saltar algunas comprobaciones y el historial dejaría de estar bien controlado.

3. El modelo pide la herramienta, pero quien la ejecuta es el agente. ¿Por qué creéis que las APIs de IA
reales funcionan así? (Pensad en la seguridad.)
Nuestro `BuscadorFAQ` se parece a un RAG porque primero busca información relacionada con la pregunta y luego la usa para responder. La diferencia es que el nuestro busca palabras en común y devuelve una respuesta ya preparada; un RAG más completo suele buscar por significado y puede usar un LLM para redactar la respuesta. Por eso, si preguntamos por un «paquete» y la FAQ habla de «envíos», puede que no encuentre la relación. También puede fallar con sinónimos o erratas, sobre todo si hay muchos textos.

4. ¿En qué se parece vuestro BuscadorFAQ a un sistema RAG? ¿Qué limitaciones tiene buscar por
palabras en común?
Nuestro `BuscadorFAQ` se parece a un RAG porque primero busca información relacionada con la pregunta y luego la usa para responder. La diferencia es que el nuestro busca palabras en común y devuelve una respuesta ya preparada; un RAG más completo suele buscar por significado y puede usar un LLM para redactar la respuesta. Por eso, si preguntamos por un «paquete» y la FAQ habla de «envíos», puede que no encuentre la relación. También puede fallar con sinónimos o erratas, sobre todo si hay muchos textos.

5. Si mañana TechNova quiere el chat en una web con React, ¿qué carpetas del proyecto se quedarían
exactamente igual?
En principio, se podrían mantener `dominio/`, `servicios/` y `persistencia/`, además de los datos, porque contienen la lógica del proyecto y no dependen de la interfaz de consola. Lo que sí cambiaríamos sería `presentacion/`: en lugar del chat por terminal, crearíamos una interfaz web. También adaptaríamos `main.py` para iniciar esa nueva interfaz.

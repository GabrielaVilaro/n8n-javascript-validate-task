# n8n Workflow - Validate Task API

Este proyecto contiene un workflow simple de n8n que expone una API mediante webhook para validar el estado de una tarea, procesarla con lógica en JavaScript y devolver una respuesta JSON estructurada.

El proyecto está ejecutado localmente utilizando Docker.

---

## 🚀 Descripción general

El workflow realiza los siguientes pasos:

1. Recibe una petición POST mediante webhook (`/validate-task`)
2. Consume datos desde una API externa de ejemplo
3. Procesa la respuesta utilizando JavaScript (Code node de n8n)
4. Evalúa el estado de la tarea mediante una condición (IF node)
5. Devuelve una respuesta JSON según el resultado

---

## 📡 Endpoint del webhook

Modo test: POST http://localhost:5678/webhook-test/validate-task  
Modo producción: POST http://localhost:5678/webhook/validate-task  

---

## 🧠 Lógica del flujo

El nodo de JavaScript evalúa el campo:

completed

Si completed === true:
{
  "success": true,
  "message": "Task completed correctly",
  "data": {}
}

Si completed === false:
{
  "success": false,
  "message": "Task NOT completed",
  "data": {}
}

---

## ⚙️ Tecnologías utilizadas

- n8n  
- Docker  
- JavaScript (Code node)  
- Webhooks HTTP  
- JSON  

---

## 🐳 Ejecución con Docker

1. Levantar n8n:

docker run -it --rm -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n

2. Acceder a la interfaz:

http://localhost:5678

3. Importar workflow:

validate-task.workflow.json

---

## 🧪 Prueba del endpoint

curl -X POST http://localhost:5678/webhook-test/validate-task -H "Content-Type: application/json" -d '{"test": true}'

---

## ⚠️ Notas importantes

- En modo test, el workflow solo funciona después de “Execute Workflow”
- Cada ejecución en test es de un solo uso
- En producción usar /webhook/validate-task

---

## 📁 Estructura del proyecto

.
├── validate-task.workflow.json
└── README.md

---

## 🔥 Uso

Base para automatizaciones con n8n, APIs simples y workflows con lógica en JavaScript.

---

## 🧑‍💻 Autor

Workflow de automatización con n8n en Docker
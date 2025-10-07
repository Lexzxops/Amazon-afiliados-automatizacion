# 🛒 Automatización Amazon Afiliados con n8n

Automatización completa que publica productos de Amazon Afiliados en Facebook **de forma 100% automática**, generando imágenes y textos con inteligencia artificial 🤖

---

## ⚙️ ¿Qué hace este flujo?

Cada vez que agregás un nuevo enlace de producto en **Google Sheets**, el flujo se encarga de:

1. 🔍 **Extraer el ASIN** del link de Amazon.
2. 📦 **Obtener detalles del producto** (imagen, descripción, título) usando la API de [RapidAPI – Real Time Amazon Data](https://rapidapi.com/).
3. ✍️ **Generar una descripción atractiva** tipo *copywriter* para Facebook con ayuda de **Google Gemini**.
4. 🧠 **Crear una imagen profesional** del producto con IA (modelo de Gemini Image).
5. 📤 **Publicar automáticamente** la imagen y la descripción en **Facebook**.
6. ✅ **Actualizar el Google Sheets**, marcando la fila como “Publicado 😍👌”.

> Resultado: publicaciones automáticas, atractivas y con enlace de afiliado listo para generar comisiones 💰.

---

## 🧩 Nodos principales

| Nodo | Función |
|------|----------|
| `Google Sheets Trigger` | Detecta nuevas filas con productos. |
| `Langchain Agent (asin number)` | Extrae el código ASIN del enlace. |
| `HTTP Request (Amazon Product Details)` | Obtiene información del producto vía API. |
| `Langchain Agent (FB caption)` | Genera la caption en estilo vendedor natural. |
| `Langchain Agent (Image Prompt Generate)` | Crea el prompt para la IA de imagen. |
| `Gemini Image` | Genera la imagen realista del producto. |
| `Facebook Graph API` | Publica la imagen y el texto en Facebook. |
| `Google Sheets (Update)` | Marca el producto como publicado. |

---

## 🔑 Requisitos previos

Antes de ejecutar el flujo, necesitás configurar:

- ✅ Cuenta en **n8n** (local o cloud).  
- 🔑 **RapidAPI Key** para el endpoint `real-time-amazon-data`.  
- 🔐 **Credenciales de Google Sheets** (para el trigger y actualización).  
- 🧠 **Google Gemini API Key** (para los prompts e imágenes).  
- 📱 **Facebook Graph API Token** con permisos de publicación.

---

## 🧠 Flujo de trabajo (simplificado)

Google Sheets → ASIN → Amazon Data → Gemini Captions → Gemini Image → Facebook Post → Update Sheet ✅

yaml
Copiar código

---

## 🧰 Archivo incluido

- `Amazon afiliados automatizacion.json` → flujo completo exportado desde n8n listo para importar.

---

## 🚀 Cómo importar el flujo

1. Abrí tu panel de **n8n**.
2. Click en **Importar → Desde archivo**.
3. Seleccioná el archivo `.json`.
4. Conectá tus credenciales (RapidAPI, Google, Facebook, Gemini).
5. Activá el flujo y ¡listo! 🎉

---

## 👨‍💻 Autor

**Lexz (LexzOps)**  
🔹 Automatizaciones | IA | Growth Systems  
🌐 [github.com/Lexzxops](https://github.com/Lexzxops)  
💬 *“Automatizá tus ideas, no tu pasión.”*

---

### 🌟 Si te gusta este proyecto...
Dejá una ⭐ en el repo o seguime para más flujos y automatizaciones con IA.

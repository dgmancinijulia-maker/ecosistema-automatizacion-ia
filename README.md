# 🚀 Entrega Final: Ecosistema de Automatización IA Autónomo para Negocios

Este repositorio contiene la documentación técnica, diagramas y lógica de flujo para la automatización del proceso de generación de propuestas comerciales personalizadas utilizando inteligencia artificial.

## 🔗 Enlaces Obligatorios del Proyecto

* **📽️ Video Demo en Vivo (Loom):** https://www.loom.com/share/0150dba12cb54473bb02fd0fffdcba55

* **📊 Base de Datos Central (Airtable - Modo Lectura):** https://airtable.com/invite/l?inviteId=invL2pQW9puAuud5V&inviteToken=394a8784b377abe3b3413bfb606689ab555f2cce70099b97e42b6bcde72e2097&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts

---

## 🛠️ Stack Tecnológico Utilizado
* **Orquestador:** n8n (Schedule Trigger, Filtro If, AI Agent, Update Record).
* **Base de Datos / Memoria:** Airtable DB.
* **Motor de IA:** Google Gemini (LLM Agent con prompts dinámicos).
* **Canal de Salida:** Gmail API / Integración multicanal.

---

## 🛡️ Arquitectura y Puntos Clave de Control

1. **Filtro Anti-Bucles Infinitos:** El nodo `If` filtra únicamente los registros con estado `Pendiente`. Al ser procesados por la IA, el estado cambia inmediatamente a `Procesado por IA` para evitar ejecuciones repetidas.
2. **Resiliencia y Manejo de Errores:** Configuración de rutas de salida `Success` y `Error` en el nodo de Inteligencia Artificial.
3. **Human-In-The-Loop (HITL):** La automatización genera la propuesta y actualiza Airtable en un estado de revisión previa (`Procesado por IA`), requiriendo aprobación antes del despacho definitivo.
4. **Variables Dinámicas:** Uso exclusivo de referencias contextuales sin datos hardcodeados.

---

## 📄 Archivos en este Repositorio
* `Arquitectura_Ecosistema_IA.pdf` — Diagrama de arquitectura técnica oficial.
* `ecosistema-automatizacion-comercial.json.json` — Blueprint/Exportación lógica del flujo de n8n.
* `N8N-Resuleto.png` — Captura de pantalla del flujo ejecutado con éxito.

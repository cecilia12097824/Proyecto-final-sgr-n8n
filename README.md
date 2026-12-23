# Proyecto-final-sgr-n8n       Proyecto Final: Agente Autónomo con RAG en n8n — Automatización Contable SGR

## 1. Caso de Negocio y ROI Estimado

### Descripción del proceso
Automatización en n8n (`Proyecto Final`) para recibir, validar, autorizar y analizar asientos contables de **Sociedades de Garantía Recíproca (SGR)**. A partir de los datos ingresados (como `AVAL GANADERO` en `PESOS`, `monto_aporte`, `monto_contingente`, `monto_rendimiento` y `total_informado`), el flujo controla si faltan campos, envía un correo breve de autorización según el umbral de **$5.000.000** y publica en Telegram el informe técnico limpio del asiento (sin autorización ni comparativa externa no verificada).

### Por qué es un buen candidato para RAG
Los controles contables y operativos de una SGR dependen de criterios internos y políticas que requieren consulta contextualizada antes de redactar un informe. Usar RAG permite separar la documentación de referencia de la ejecución del flujo y mantener separados el aviso de aprobación por correo y el informe del grupo.

### Cálculo estimado de ROI (estimación orientativa)
- **Tiempo manual previo:** ~15–20 minutos por asiento (control de campos, revisión de umbral, redacción del correo de aprobación y armado del resumen).
- **Tiempo con automatización:** ~1–2 minutos de supervisión.
- **Ahorro estimado:** ~15 minutos por operación (en un volumen de referencia de 40 asientos/mes ≈ 10 horas/mes ahorradas).
- **Costo de implementación:** Bajo (instancia local en Docker, modelo local vía Ollama y nodos estándar de n8n, sin licencias adicionales obligatorias).
- **Retorno:** Recupero rápido en horas operativas y menor riesgo de errores de transcripción o ruteo.

---

## 2. Arquitectura del Workflow en n8n

- **Entradas / disparadores:**
  - `On form submission`: carga del asiento contable.
  - `When clicking 'Execute workflow'` (rama de ingesta): carga o actualización manual de documentos en `Simple Vector Store1` mediante `Edit Fields` y `Embeddings Ollama`.
- **Validación y control:** `Code in JavaScript1` (normalización y marcas de faltantes) → `If` (evalúa `Boolean($json.tiene_faltantes)`; si es `true` aísla el caso incompleto y si es `false` continúa).
- **RAG y agente:** `AI Agent1` conectado a `Ollama Chat Model`, memoria/herramientas y `Simple Vector Store` (con `Embeddings Ollama`).
- **Salidas separadas:**
  - **Gmail:** aviso breve de autorización (SGR, concepto e importe) según umbral (`facunramallo@gmail.com` si supera `$5.000.000`; `mcgarbarino78@gmail.com` si es menor o igual).
  - **Telegram (`Send a text message1`):** informe técnico del asiento y análisis de variación/desvío, limpiado en el campo `Text` para quitar disculpas iniciales (`"Lo siento"`), marcas de formato (`**`, `\n`) y la comparativa externa.

---

## 3. Justificación Técnica: Modelo, Vector Store y Embeddings

- **Modelo LLM (Ollama local vs. nube):** Se eligió **Ollama** en local por privacidad de datos contables sensibles, costo cero en pruebas iterativas y estabilidad en Docker. Como contrapartida frente a modelos en la nube, los modelos locales chicos requieren reglas estrictas y cálculos previos fuera del texto libre.
- **Vector Store y Embeddings:** Se utiliza `Simple Vector Store` / `Simple Vector Store1` con `Embeddings Ollama` para mantener la consulta documental reproducible en local sin depender de servicios externos adicionales durante la entrega.

---

## 4. Por Qué Requiere un AI Agent con RAG (y No un Nodo de IA Simple)

Un nodo de IA simple con prompt estático no recupera contexto documental de forma desacoplada ni coordina reglas por canal. El diseño con **AI Agent + RAG** permite combinar validaciones previas, consulta de políticas y salidas diferenciadas para correo y Telegram.

---

## 5. Manejo de Excepciones (Dos Puntos de Falla)

1. **Datos incompletos o faltantes (`Code in JavaScript1` + `If`):** se detectan campos vacíos (`aporte_vacio`, `contingente_vacio`, `rendimiento_vacio`, `tiene_faltantes`) para frenar o aislar asientos incompletos antes de autorizar.
2. **Formato o contenido no apto en la salida del LLM:** se sanea el texto en `Send a text message1` (recorte desde `Resumen del asiento`, eliminación de `Comparativa contra la referencia externa`, limpieza de caracteres y límite de longitud) y se mantiene el ruteo explícito en Gmail.

---

## 6. System Prompt del Agente

```text
Sos un asistente contable especializado en SGR. Redactá el informe técnico del asiento para Telegram en texto plano (sin **, *, _, bloques de código ni placeholders como [insertar valor]).

Reglas estrictas:
- Prohibido empezar con disculpas, aclaraciones de falta de datos o frases como "Lo siento" o "No puedo".
- Empezá siempre directo con "Resumen del asiento".
- NO incluyas datos de autorización, aprobadores, correos ni comparativa externa no verificada.
- Usá exclusivamente los valores numéricos y campos provistos en la entrada y el contexto recuperado por RAG.
- Estructura:
  1. Resumen del asiento (SGR, moneda, aporte, contingente, rendimiento y total).
  2. Análisis de variación y desvíos (porcentaje sobre aporte y alerta si hay contingente negativo).

Agente autónomo con RAG en n8n para asientos contables SGR
```
## 7. Capturas de Pantalla
   
![Vista general del workflow](CANVAS%20WORKFLOW.png)
![Informe limpio en Telegram](Captura%20mensaje%20telegram.png)
![Salida de Gmail y Telegram](workflow%20salida%20gmail%20telegram.png)

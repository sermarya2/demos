<div align="center">

# ⛰️ Cúspide — soluciones a medida para pymes

**Una web de demostración donde cada problema real de un negocio tiene su solución, y se puede *tocar* funcionando.**
Automatización hecha a medida para que un negocio atienda, venda y no pierda clientes.

<br>

![En vivo](https://img.shields.io/badge/estado-en_vivo-success?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222?style=for-the-badge&logo=github&logoColor=white)
![Sin dependencias](https://img.shields.io/badge/dependencias-0-success?style=for-the-badge)

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_vanilla-F7DF1E?logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/responsive-móvil_y_desktop-0A66C2)
![Un archivo](https://img.shields.io/badge/1_archivo-index.html-6E5494)

<br>

### 🔗 [Ver la web en vivo → sermarya2.github.io/demos](https://sermarya2.github.io/demos/)

</div>

---

## 🌟 Qué es esto

Cúspide ayuda a pymes a resolver los agujeros por los que se les escapan clientes: una llamada que no entra, una cita que se olvida, una cotización sin seguimiento, un cobro que nadie persiguió.

Esta web no *cuenta* las soluciones: las **demuestra**. Cada una tiene una **demo interactiva** con datos de muestra para que el dueño del negocio la vea funcionando antes de decidir nada. Incluye además un **diagnóstico gratis** que, según el tipo de negocio y lo que le pasa hoy, arma un **plan a medida** al momento.

> **Honestidad por encima de todo.** Los ejemplos son demostraciones con datos de muestra; no representan a ningún negocio real. Si no hay un dato, no se inventa.

---

## 🗺️ Cómo está construida la página

```mermaid
flowchart TB
  H["🏔️ Portada<br/>(demo viva rotando)"] --> S["📊 Stats reales del sector"]
  S --> CAMBIO["🔁 Hoy vs. con Cúspide"]
  CAMBIO --> SOL["🧩 12 soluciones<br/>cada una con demo interactiva"]
  SOL --> DIAG["🩺 Diagnóstico a medida<br/>(tipo de negocio + qué le pasa → plan)"]
  DIAG --> PROC["🛠️ Cómo trabajamos (3 pasos)"]
  PROC --> FAQ["❓ Preguntas frecuentes"]
  FAQ --> CTA["💬 Contacto (WhatsApp / correo)"]
```

Todo vive en un **único `index.html`** (HTML + CSS + JS *vanilla*, sin frameworks ni dependencias), servido por **GitHub Pages**. Ligero, rápido y fácil de mantener.

---

## 🧩 Las 12 soluciones (ordenadas por demanda real)

El orden no es al azar: sale de minar un dataset de **~6.500 pymes** (qué fallos de web y qué problemas aparecen más).

| # | Solución | Qué resuelve |
|---|---|---|
| 1 | **Agenda y recordatorios** | Citas que se olvidan y huecos vacíos; recordatorios y lista de espera. |
| 2 | **Recepcionista por WhatsApp 24/7** | Mensajes a cualquier hora sin que nadie se quede sin respuesta. |
| 3 | **Precios e información claros** | "¿Cuánto cuesta?" respondido al momento, igual para todos, 24/7. |
| 4 | **Más reseñas, menos malas** | Pide reseñas tras cada servicio y filtra las quejas en privado. |
| 5 | **Cotización y seguimiento** | La cotización sale sola y el seguimiento no se enfría. |
| 6 | **Rescate de llamadas perdidas** | WhatsApp automático al que no se pudo atender. |
| 7 | **Pedidos y pagos por WhatsApp** | El cliente pide y paga por un enlace seguro. |
| 8 | **Pre-admisión digital** | Ficha y documentos listos antes de que el cliente llegue. |
| 9 | **Panel del dueño** | Un resumen diario de todo lo que el negocio resolvió solo. |
| 10 | **Cobranza automática** | Recordatorios y enlaces de pago sin perseguir a nadie. |
| 11 | **Reactivación de clientes** | Campañas a quien no vuelve hace tiempo. |
| 12 | **Tarjeta de fidelización digital** | Puntos/visitas en Apple o Google Wallet, sin apps. |

Cada fila de la web abre una **demo real** (chat que agenda, cobranza que avanza sola, QR de fidelización, panel con métricas…).

---

## ✨ Detalles que la hacen convertir

<details>
<summary><b>🩺 Diagnóstico a medida</b> (clic para desplegar)</summary>

<br>

El visitante elige su **tipo de negocio** y marca **qué le pasa hoy**; la web genera un **plan**: por cada problema, qué pierde hoy (con un dato real), con qué solución se arregla y un enlace a su demo — y un CTA a WhatsApp con el plan ya escrito.

</details>

<details>
<summary><b>🎯 Personalización por enlace <code>?n=</code></b> (clic para desplegar)</summary>

<br>

Si se abre la web con `?n=Nombre+del+Negocio`, el titular y los CTA **saludan a ese negocio por su nombre**. Pensado para enlazar desde una invitación personalizada.

</details>

<details>
<summary><b>📈 CRO y datos reales</b> (clic para desplegar)</summary>

<br>

Las estadísticas de la portada salen del análisis real del sector (**75%** de las webs sin reserva online, **69%** sin precios, **39%** sin WhatsApp). El contacto (WhatsApp) está **siempre visible** —cabecera fija, CTA intermedio y barra inferior en móvil— con un único objetivo claro.

</details>

---

## 🛠️ Stack y despliegue

- **Frontend:** HTML + CSS + JavaScript *vanilla*. **Cero dependencias**, cero build.
- **Peso:** un solo archivo (`index.html`, ~97 KB).
- **Hosting:** GitHub Pages (rama `main`). Cada push a `main` publica.
- **Accesibilidad:** navegación por teclado, `prefers-reduced-motion`, contraste cuidado.

```
demos/
└── index.html   ← toda la web (estructura + estilos + demos interactivas)
```

---

## 🚀 Desarrollo

No hay build: se edita `index.html` y se abre en el navegador. Para validar el JavaScript antes de publicar:

```bash
# extrae el <script> y comprueba la sintaxis
node --check <(sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d')
```

Al fusionar en `main`, GitHub Pages publica en segundos.

---

<div align="center">

*Cúspide · automatización a medida para que su negocio no pierda clientes.*

</div>

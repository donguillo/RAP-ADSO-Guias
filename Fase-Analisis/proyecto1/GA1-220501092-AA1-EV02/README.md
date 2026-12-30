# 🧩 Actividad 2: Identificación de Procesos Organizacionales (TGS)
**Código de Evidencia:** `GA1-220501092-AA1-EV02`  
**Proyecto:** Muebles No Te Sientes  
**Base para:** EV03 (Mapa de Procesos)

## 🎯 Objetivo
Identificar los **elementos que intervienen** en el software "Muebles No Te Sientes" (actores, relaciones, entradas, procesos, salidas, retroalimentación y entorno) aplicando la **Teoría General de Sistemas (TGS)** y representarlo visualmente mediante un **Diagrama de Contexto**.

---

## 💡 1. CÓMO COMPRENDER (El Contexto)
La TGS nos dice que todo sistema tiene elementos interconectados. Para esta actividad, debemos mostrar cómo interactúan en un **Diagrama de Contexto**:

| Elemento TGS | ¿Qué es? | Ejemplo en "Muebles No Te Sientes" |
|--------------|----------|------------------------------------|
| 📥 **Entradas** | Lo que ingresa al sistema | Solicitud del cliente, dinero, datos personales |
| ⚙️ **Proceso** | Lo que transforma las entradas | Registro, evaluación de crédito, facturación |
| 📤 **Salidas** | Lo que sale del sistema | Factura, mueble entregado, cronograma de cuotas |
| 🔄 **Retroalimentación** | Info que regresa para mejorar | Pago de cuotas, quejas, encuestas de satisfacción |
| 🌍 **Entorno** | Lo externo que afecta al sistema | Leyes de la DIAN, proveedores, competencia |
| 👥 **Actores** | Quienes interactúan con el sistema | Cliente, vendedor, analista de crédito, etc. |

---

## ⚠️ 2. DÓNDE TODOS SE CONFUNDEN (¡Evita estos errores!)
1. **Entregar solo texto sin diagrama:** Un Diagrama de Contexto es la forma más profesional de mostrar las fronteras del sistema.
2. **Olvidar la Retroalimentación:** El 70% olvida la flecha que regresa del actor al sistema. *Sin retroalimentación, el sistema no mejora.*
3. **No definir las fronteras:** Debes dejar claro qué hace el software y qué NO hace (ej: no fabricamos los muebles, solo los vendemos).

---

## 🎨 3. DIAGRAMA DE CONTEXTO (Renderizado en GitHub)
*Este diagrama está escrito en **Mermaid**, por lo que GitHub lo dibuja automáticamente aquí:*

@startuml Contexto_TGS_Muebles
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam shadowing false

title 🧩 Diagrama de Contexto TGS - Muebles No Te Sientes

rectangle "🌍 ENTORNO" as ENV #FFEBEE {
    component [Ley Proteccion\nDatos (1581/2012)] as ENV1
    component [DIAN - Facturacion\nElectronica] as ENV2
    component [Proveedores\nMadera/Telas] as ENV3
}

rectangle "⚙️ SISTEMA: Muebles No Te Sientes" as SYS #E8EAF6 {
    component [Registro de\nClientes] as S1
    component [Venta\nContado/Credito] as S2
    component [Evaluacion\nde Credito] as S3
    component [Control de\nInventario] as S4
    component [Cobranza y\nCuotas] as S5
    
    S1 -right-> S2
    S2 -right-> S3
    S2 -down-> S4
    S3 -down-> S5
}

rectangle "👥 ACTORES" as ACT #FFF9C4 {
    actor "Cliente" as A1
    actor "Vendedor" as A2
    actor "Analista\nCredito" as A3
    actor "Contador" as A4
}

A1 --> S1 : Solicita\nmueble
A2 --> S2 : Registra\nventa
A3 --> S3 : Evalua\ncredito
A4 --> S2 : Genera\nfactura

S2 --> ENV2 : Reporta\nfacturacion
S4 --> ENV3 : Compra\nmateria prima
S1 --> ENV1 : Protege\ndatos

A1 --> S5 : Paga cuotas\n(Quejas/Encuestas)
S5 --> A1 : Cronograma\npagos

note right of SYS
  🔄 **RETROALIMENTACION**
  Pagos, quejas, encuestas
  de satisfaccion
end note

note bottom of ENV
  🚧 **FRONTERAS DEL SISTEMA**
  INCLUYE: Ventas, credito,
  inventario, cobranza
  EXCLUYE: Fabricacion propia
end note
@enduml

# 🤖 Guía Paso a Paso: Diagrama de Contexto con IA + PlantUML
**Proyecto:** Muebles No Te Sientes  
**Actividad:** GA1-220501092-AA1-EV02

## 🎯 ¿Qué vas a lograr?
Usar Inteligencia Artificial para escribir el código de un diagrama profesional en 2 minutos, sin saber dibujar.

---

## 🚀 PASO A PASO (3 Minutos)

### 🔹 PASO 1: Copia el "Prompt Maestro" para la IA
Abre ChatGPT, Claude, Gemini o Microsoft Copilot y pega **exactamente** este texto:

> "Actúa como un Analista de Sistemas Senior del SENA. Genera el código en sintaxis PlantUML para un 'Diagrama de Contexto' basado en la Teoría General de Sistemas (TGS) para una empresa llamada 'Muebles No Te Sientes', que vende muebles de contado y a crédito.
> 
> El diagrama debe tener 3 bloques rectangulares:
> 1. ENTORNO: DIAN (Facturación Electrónica), Ley de Protección de Datos y Proveedores.
> 2. SISTEMA (en el centro): Registro de Clientes, Venta Contado/Crédito, Evaluación de Crédito, Control de Inventario y Cobranza.
> 3. ACTORES: Cliente, Vendedor, Analista de Crédito y Contador.
> 
> Dibuja flechas que muestren las relaciones. Es OBLIGATORIO incluir una flecha de RETROALIMENTACIÓN que vaya del 'Cliente' a 'Cobranza' (pagos de cuotas y quejas), y una respuesta del sistema al cliente.
> 
> Usa `skinparam backgroundColor #FEFEFE`, colores suaves para los bloques (#FFEBEE para entorno, #E8EAF6 para sistema, #FFF9C4 para actores) y añade una nota al final que diga 'FRONTERAS DEL SISTEMA: Incluye ventas y crédito, excluye fabricación propia'. Dame solo el código, sin explicaciones."

### 🔹 PASO 2: Copia el Código
La IA te dará un bloque que empieza con `@startuml` y termina con `@enduml`. Cópialo completo.

### 🔹 PASO 3: La Magia en PlantText
1. Abre tu navegador y entra a: **[https://www.planttext.com](https://www.planttext.com)** (Es 100% gratis).
2. Borra el código de ejemplo que aparece a la izquierda.
3. **Pega** el código que te dio la IA.
4. Haz clic en el botón verde **"Generate Diagram"**.
5. ¡Listo! Verás tu diagrama profesional a la derecha.

### 🔹 PASO 4: Descarga e Inserta
1. Haz clic en **"Download as PNG"** debajo del diagrama.
2. Abre la **[Plantilla de Entregable EV02](./Plantilla_Entregable_EV02.docx)**.
3. Pega la imagen en la sección "6. DESARROLLO DE LA EVIDENCIA".
4. Completa las descripciones con tus propias palabras, guarda como PDF y ¡entrega al instructor Yarumo!

---

## 💡 ¿Por qué esto es mejor que dibujar a mano?
- **Se ve profesional:** Parece hecho por un ingeniero de software real.
- **Fácil de corregir:** Si el instructor te pide "agrega un actor Bodeguero", solo le dices a la IA: *"Agrega un actor Bodeguero conectado a Control de Inventario"* y te actualiza el código en 5 segundos.



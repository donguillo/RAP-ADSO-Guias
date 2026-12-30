# 🧩 Actividad 2: Identificación de Procesos Organizacionales (TGS)
**Código de Evidencia:** `GA1-220501092-AA1-EV02`  
**Proyecto:** Muebles No Te Sientes  
**Base para:** EV03 (Mapa de Procesos)

## 🎯 Objetivo
Identificar los **elementos que intervienen** en el software "Muebles No Te Sientes" (actores, relaciones, entradas, procesos, salidas, retroalimentación y entorno) aplicando la **Teoría General de Sistemas (TGS)**.

## 💡 Contexto del Proyecto
"Muebles No Te Sientes" vende muebles de **contado y a crédito**. Antes de hacer un mapa de procesos (EV03), debemos **identificar qué elementos componen el sistema**. La TGS nos da el marco teórico para hacerlo.

### ¿Qué es la TGS aplicada al software?
La Teoría General de Sistemas (Ludwig von Bertalanffy, 1968) dice que todo sistema tiene:

| Elemento | ¿Qué es? | Ejemplo en Muebles No Te Sientes |
|----------|----------|----------------------------------|
| 📥 **Entradas** | Lo que ingresa al sistema | Solicitud del cliente, dinero, datos |
| ⚙️ **Proceso** | Lo que transforma las entradas | Registro, evaluación de crédito, facturación |
| 📤 **Salidas** | Lo que sale del sistema | Factura, mueble entregado, cronograma |
| 🔄 **Retroalimentación** | Información que regresa para mejorar | Pago de cuotas, quejas, encuestas |
| 🌍 **Entorno** | Lo externo que afecta al sistema | Leyes, proveedores, competencia |
| 👥 **Actores** | Quienes interactúan con el sistema | Cliente, vendedor, analista de crédito |
| 🔗 **Relaciones** | Cómo se conectan los elementos | Vendedor → Sistema → Crédito |
| 🚧 **Fronteras** | Qué incluye y qué NO incluye el sistema | Incluye ventas, excluye fabricación |

## ⚠️ ¡DONDE TODOS SE CONFUNDEN! (Lee esto ANTES de empezar)

1. **Confundir EV02 con EV03:**
   - ❌ **MAL:** Hacer un mapa visual con flechas (eso es EV03).
   - ✅ **BIEN:** Hacer un documento descriptivo que LISTE y DESCRIBA los elementos.

2. **Olvidar la Retroalimentación:**
   - El 70% de los aprendices pone Entradas → Proceso → Salidas y se olvida del Feedback.
   - **Sin retroalimentación, el sistema no mejora.** En "Muebles No Te Sientes", la retroalimentación es el pago de cuotas, las quejas, las encuestas.

3. **No identificar actores:**
   - La guía pide explícitamente "actores responsables". Debes listarlos con su rol.

4. **No definir fronteras:**
   - ¿Qué hace el software y qué NO? Esto es crítico. Si no lo defines, el proyecto crece sin control (scope creep).

5. **Copiar definiciones de Wikipedia:**
   - El SENA usa detectores de plagio. Aplica los conceptos al proyecto real.

6. **No mostrar las relaciones:**
   - No basta con listar actores. Debes explicar CÓMO se relacionan entre sí.

## 🛠️ Herramientas Recomendadas
- **Google Docs o Word:** Para redactar el documento.
- **draw.io (Diagrams.net):** Si quieres incluir un diagrama de contexto (opcional pero recomendado).
- **Canva:** Para darle un diseño profesional al documento.

## 📝 Paso a Paso para el Aprendiz

### Paso 1: Lee el material de formación
Revisa el componente "Caracterización de procesos" en el LMS del SENA.

### Paso 2: Describe el software
Escribe 1 párrafo explicando qué hará el software "Muebles No Te Sientes".

### Paso 3: Identifica los elementos de la TGS
Lista y describe:
- Entradas (mínimo 5)
- Proceso (mínimo 5 pasos)
- Salidas (mínimo 5)
- Retroalimentación (mínimo 3)
- Entorno (mínimo 4 elementos externos)

### Paso 4: Identifica los actores
Crea una tabla con al menos 6 actores y su rol.

### Paso 5: Describe las relaciones
Explica cómo se conectan los actores entre sí y con el sistema.

### Paso 6: Define las fronteras
Indica claramente qué INCLUYE y qué EXCLUYE el software.

### Paso 7: Estructura el documento
- Portada
- Introducción
- Desarrollo (los puntos anteriores)
- Conclusiones
- Bibliografía

### Paso 8: Convierte a PDF y entrega
Usa la plantilla de entrega disponible en este repositorio.

## 🎨 Diagrama de Contexto (Opcional pero Recomendado)

```mermaid
graph TB
    subgraph ENTORNO["🌍 ENTORNO"]
        E1[Ley Protección Datos]
        E2[DIAN - Facturación Electrónica]
        E3[Proveedores]
        E4[Competencia]
    end

    subgraph SISTEMA["⚙️ SISTEMA: Muebles No Te Sientes"]
        S1[Registro Cliente]
        S2[Venta Contado/Crédito]
        S3[Evaluación Crédito]
        S4[Control Inventario]
        S5[Facturación]
        S6[Cobranza]
    end

    subgraph ACTORES["👥 ACTORES"]
        A1[Cliente]
        A2[Vendedor]
        A3[Analista Crédito]
        A4[Bodeguero]
        A5[Contador]
        A6[Administrador]
    end

    %% Relaciones actores-sistema
    A1 -->|Solicita mueble| S1
    A2 -->|Registra venta| S2
    A3 -->|Evalúa crédito| S3
    A4 -->|Gestiona inventario| S4
    A5 -->|Genera factura| S5
    A6 -->|Ve reportes| S6

    %% Relaciones sistema-entorno
    S5 -->|Reporta| E2
    S4 -->|Compra materia prima| E3
    S1 -->|Protege datos| E1

    %% Retroalimentación
    A1 -->|Paga cuotas / Quejas| S6
    S6 -->|Cronograma pagos| A1

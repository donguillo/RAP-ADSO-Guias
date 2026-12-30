# 🧩 Actividad 2: Identificación de Procesos Organizacionales (TGS)
**Código de Evidencia:** `GA1-220501092-AA1-EV02`  
**Proyecto:** Muebles No Te Sientes  
**Base para:** EV03 (Mapa de Procesos)

## 🎯 Objetivo
Identificar los **elementos que intervienen** en el software "Muebles No Te Sientes" (actores, relaciones, entradas, procesos, salidas, retroalimentación y entorno) aplicando la **Teoría General de Sistemas (TGS)** y representarlo visualmente mediante un **Diagrama de Contexto**.

---

## 💡 1. CÓMO COMPRENDER (El Contexto)
La TGS nos dice que todo sistema tiene elementos interconectados. Para esta actividad, no solo debes listarlos, sino mostrar cómo interactúan. 

| Elemento TGS | ¿Qué es? | Ejemplo en "Muebles No Te Sientes" |
|--------------|----------|------------------------------------|
| 📥 **Entradas** | Lo que ingresa al sistema | Solicitud del cliente, dinero, datos personales |
| ⚙️ **Proceso** | Lo que transforma las entradas | Registro, evaluación de crédito, facturación |
| 📤 **Salidas** | Lo que sale del sistema | Factura, mueble entregado, cronograma de cuotas |
| 🔄 **Retroalimentación** | Info que regresa para mejorar | Pago de cuotas, quejas, encuestas de satisfacción |
| 🌍 **Entorno** | Lo externo que afecta al sistema | Leyes de la DIAN, proveedores, competencia |
| 👥 **Actores** | Quienes interactúan con el sistema | Cliente, vendedor, analista de crédito, etc. |

---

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

    ----

## 🚀 2. LA HERRAMIENTA SECRETA: PlantUML + IA
Olvídate de pasar horas arrastrando cajitas y alineando flechas en draw.io o Word. Vamos a usar **PlantUML**, una herramienta que convierte **texto en diagramas profesionales**. 

**¿Por qué es mejor?**
1. **Velocidad:** La Inteligencia Artificial escribe el código por ti en 10 segundos.
2. **Fácil de modificar:** Si el instructor te pide "agrega un actor Bodeguero", solo se lo pides a la IA, actualiza el código y el diagrama se redibuja solo.
3. **Se ve profesional:** Estándar real de la industria del software.

### 🎨 Ejemplo de Diagrama de Contexto en PlantUML
*Así se ve el código que la IA te dará y el resultado que obtendrás:*

```plantuml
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

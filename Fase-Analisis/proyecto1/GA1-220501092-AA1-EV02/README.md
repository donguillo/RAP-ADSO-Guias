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

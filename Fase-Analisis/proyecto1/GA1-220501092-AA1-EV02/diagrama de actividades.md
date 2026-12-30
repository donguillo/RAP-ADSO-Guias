# 🧩 Actividad 2: Identificación de Procesos Organizacionales (TGS)  Otras Herramientas
**Código de Evidencia:** `GA1-220501092-AA1-EV02`  
**Proyecto:** Muebles No Te Sientes  

### 🛠️ Otras Herramientas. CÓMO RESOLVER (Paso a Paso con IA + PlantUML)
¡No necesitas dibujar a mano ni mover cajitas por horas! Usaremos **Inteligencia Artificial + PlantUML** para generar un diagrama profesional en 2 minutos.

### Paso A: Pide el código a la IA
Usa el **Prompt Maestro**
Actúa como un Analista de Sistemas Senior del SENA experto en Ingeniería de Requisitos. Tu tarea es generar el código en sintaxis PlantUML para un "Diagrama de Contexto" basado en la Teoría General de Sistemas (TGS) para una empresa ficticia llamada "Muebles No Te Sientes", la cual se dedica a la venta de muebles de contado y a crédito.

El diagrama debe tener exactamente 3 bloques rectangulares principales con los siguientes componentes:

1. ENTORNO (color #FFEBEE): Debe incluir a la DIAN (Facturación Electrónica), Ley de Protección de Datos (1581 de 2012) y Proveedores de madera/telas.
2. SISTEMA (en el centro, color #E8EAF6): Debe incluir los módulos de Registro de Clientes, Venta Contado/Crédito, Evaluación de Crédito, Control de Inventario y Cobranza y Cuotas. Dibuja flechas internas simples que muestren el flujo básico entre estos módulos.
3. ACTORES (color #FFF9C4): Debe incluir al Cliente, Vendedor, Analista de Crédito y Contador.

Reglas de relaciones OBLIGATORIAS:
- El Cliente solicita el mueble al sistema de Registro.
- El Vendedor registra la venta en el sistema.
- El Analista de Crédito evalúa el crédito en el sistema.
- El Contador genera la factura desde el sistema.
- El Sistema reporta la facturación a la DIAN y protege los datos según la Ley.
- RETROALIMENTACIÓN (Feedback): Es OBLIGATORIO dibujar una flecha que vaya del actor "Cliente" al módulo de "Cobranza y Cuotas" etiquetada como "Paga cuotas / Quejas / Encuestas", y una flecha de respuesta del sistema al cliente etiquetada como "Cronograma de pagos / Confirmación".

Estilos obligatorios:
- Usa `skinparam backgroundColor #FEFEFE`
- Usa `skinparam defaultFontName Arial`
- Usa `skinparam shadowing false`
- Añade una nota al final del diagrama (note bottom) que diga textualmente: "FRONTERAS DEL SISTEMA:\nINCLUYE: Ventas, credito,\ninventario, cobranza\nEXCLUYE: Fabricacion propia".

IMPORTANTE: Dame ÚNICAMENTE el bloque de código PlantUML (desde @startuml hasta @enduml). No incluyas 

### Paso B: Visualiza el Diagrama
1. Copia el código que te dio la IA.
2. Pégalo en el editor en vivo gratuito: **[PlantUML.com]([https://www.planttext.com](https://www.plantuml.com/plantuml/uml/]))**.
3. Haz clic en "Generate Diagram" y descarga la imagen en **PNG**.

### Paso C: Redacta el Documento
Usa la **[Plantilla de Entregable](./Plantilla_Entregable_EV02.docx)** de este repositorio. Pega tu diagrama y describe cada elemento con tus propias palabras.

---

## 🎨 Ejemplo de Diagrama de Contexto TGS (PlantUML)
*Así se verá el diagrama que la IA te ayudará a generar:*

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


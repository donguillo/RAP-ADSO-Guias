# 🧩 Actividad 2: Identificación de Procesos Organizacionales (TGS)  Otras Herramientas
**Código de Evidencia:** `GA1-220501092-AA1-EV02`  
**Proyecto:** Muebles No Te Sientes  

### 🛠️ Otras Herramientas. CÓMO RESOLVER (Paso a Paso con IA + PlantUML)
¡No necesitas dibujar a mano ni mover cajitas por horas! Usaremos **Inteligencia Artificial + PlantUML** para generar un diagrama profesional en 2 minutos.

### Paso A: Pide el código a la IA
Usa el **Prompt Maestro** que te dejamos en la [📄 Guía de Prompt para IA](./GUIA_PROM_IA_PLANTUML.md).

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


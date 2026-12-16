---
description: Resumen de categorías de reportes de impuestos incluídos en ContaPortable. 
---

# **Reportes de impuestos**

Esta página reúne el detalle de los reportes incluídos en la categoría de impuestos en el sistema **ContaPortable**.

!!! note "Eventos de Retorno"
    Los Libros de IVA de esta categoría descuentan automáticamente los montos de los documentos que tengan un **Evento de Retorno** aplicado en el periodo consultado. Ver [Eventos de Retorno en reportes](../../modulos/Informes_anexos/F07/eventos_retorno_en_reportes.md).

<!-- Se agrega el código mermaid para diagramar las subcategorías de impuestos -->
!!! tip "Diagrama de las subcategorías contenidas en **Reportes de impuestos**"
    ``` mermaid
    graph TD
      A[Reportes de impuestos]:::root

      subgraph "Subcategorías"
        B[1. Libros de IVA]
        C[2. Otros reportes de IVA]
        D[3. Reportes de renta]
        E[4. Libros de IVA DTE's Tamaño Carta]
        F[5. Libros de IVA DTE's Tamaño Oficio]
        G[6. Libros de IVA DTE's agrupados por establecimiento, punto de venta y departamento]
        H[7. Libros de IVA DTE's con contribuciones especiales]
        I[8. Donaciones]
      end

      A --> B
      A --> C
      A --> D
      A --> E
      A --> F
      A --> G
      A --> H
      A --> I
    
    click B "#1-libros-de-iva" "Ir a Libros de IVA"
    click C "#2-otros-reportes-de-iva" "Ir a otros reportes de IVA"
    click D "#3-reportes-de-renta" "Ir a reportes de renta"
    click E "#4-libros-de-iva-dtes-tamano-carta" "Ir a Libros de IVA DTE's Tamaño Carta"
    click F "#5-libros-de-iva-dtes-tamano-oficio" "Ir a Libros de IVA DTE's Tamaño Oficio"
    click G "#6-libros-de-iva-dtes-agrupados-por-establecimiento-punto-de-venta-y-departamento" "Ir a Libros de IVA DTE's agrupados por establecimiento, punto de venta y departamento"
    click H "#7-libros-de-iva-dtes-con-contribuciones-especiales" "Ir a Libros de IVA DTE's con contribuciones especiales"
    click I "#8-donaciones" "Ir a Donaciones"
    ```
---

## 📚 **1. Libros de IVA**

!!! note "Priorizar NRC en libros"
    En **Anexos**, la casilla **Priorizar NRC en libros** (apagada por defecto) hace que la columna «Número de identificación» de los libros de compras y de contribuyentes muestre el NRC con guion (por ejemplo 193-7) cuando el contribuyente lo tiene registrado; si no lo tiene, se mantiene el NIT o DUI. Aplica a la vista, la impresión y el Excel del libro, y a los consolidados de Anexos y de Planilla Única. El libro de consumidores y los archivos CSV para Hacienda no cambian.

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Libros de IVA -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Libros de IVA**"
    ``` mermaid
    graph LR
      A[Libros de IVA]:::root

      subgraph "Listado de reportes:"
        B[1.1 Libro de ventas consumidor]
        C[1.2 Libro de ventas al contribuyente]
        D[1.3 Libro de compras]
        E[1.4 Listado de facturas de IVA]
        F[1.5 Resumen de liquidación de IVA]
      end

      A --> B
      A --> C
      A --> D
      A --> E
      A --> F

    click B "#11-libros-de-ventas-consumidor" "Ir a Libro de ventas consumidor"
    click C "#12-libro-de-ventas-al-contribuyente" "Ir a Libro de ventas a contribuyente"
    click D "#13-libro-de-compras" "Ir a Libro de compras"
    click E "#14-listado-de-facturas-de-iva" "Ir a listado de facturas de IVA"
    click F "#15-resumen-de-liquidacion-de-iva" "Ir a resumen de liquidación de IVA"
    ```
---

### **1.1  Libros de ventas consumidor**

!!! info "Descripción del reporte"
    Este reporte muestra un formato de libro de ventas al consumidor para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de reporte listado de cotizaciones emitidas](../../assets/reportes/impuestos/1.11-IVA-11-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al consumidor](../../assets/reportes/impuestos/IVA11.png){ align=center }**

??? abstract "1.1 Libro de ventas al consumidor - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA11.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA11_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA11_PLN.xlsx){ .md-button }**

---

### **1.2  Libro de ventas al contribuyente**

!!! info "Descripción del reporte"
    Este reporte muestra un formato de libro de ventas al contribuyente para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al](../../assets/reportes/impuestos/1.12-IVA-12-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al contribuyente](../../assets/reportes/impuestos/IVA12.png){ align=center }**

??? abstract "1.2 Libro de ventas al contribuyente - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA12.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA12_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA12_PLN.xlsx){ .md-button }**

---

### **1.3 Libro de compras**

!!! info "Descripción del reporte"
    Este reporte muestra un formato de libro de compras para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)
    - Imprimir un periodo vacío
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al](../../assets/reportes/impuestos/1.13-IVA-13-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

!!! note "Sujetos excluidos sin duplicar"
    Si una Factura de Sujeto Excluido (FSE, DTE 14) importada en una Orden de Gasto existe también en facturación, el libro la muestra una sola vez, con la fila de la factura clasificada como **No sujetos del IVA**. Esto aplica también a las versiones del libro de compras de tamaño carta, oficio y por departamento.

!!! note "Versión 3: percepción 1% y retenciones en el mismo libro"
    La versión 3 del libro de compras (F07_21 v3) muestra la **percepción 1%** en la columna **Per. 1%**.

    ![Vista previa de la versión 3 con la columna Per. 1%](../../assets/reportes/impuestos/LIBRO_COMPRAS_V3_PERCEPCION.png){ align=center }


Vista previa del reporte **![Libro de compras](../../assets/reportes/impuestos/LIBRO_COMPRAS_ISSUE.png){ align=center }**

??? abstract "1.3 Libro de compras - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA13.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA13_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA13_PLN.xlsx){ .md-button }**

---

### **1.4 Listado de facturas de IVA**

!!! info "Descripción del reporte"
    Este reporte muestra un formato de listado de facturas tomadas desde los libros de IVA, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de listad](../../assets/reportes/impuestos/1.14-IVA-14-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Reporte de listado de Facturas de IVA](../../assets/reportes/impuestos/IVA14.png){ align=center }**

??? abstract "1.4 Listado de facturas de IVA - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA14.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA14_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA14_PLN.xlsx){ .md-button }**

---

### **1.5  Resumen de liquidación de IVA**

!!! info "Descripción del reporte"
    Este reporte genera un resumen consolidado de la liquidación del Impuesto al Valor Agregado (IVA) para un periodo determinado. Su propósito es presentar de forma clara los **débitos fiscales** (ventas) y los **créditos fiscales** (compras), calcular el impuesto resultante y determinar si existe un **saldo a pagar** o un **remanente** trasladable al siguiente periodo.

    El reporte puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)
    - Remanente del periodo anterior (SI APLICA. Calculada desde la liquidación de IVA anterior)

    <!-- filtros del reporte -->
    **![Filtros del resumen de liquidación de IVA](../../assets/reportes/impuestos/1.15-IVA-15-FILTER.png){ align=center }**

### 🗂️ Estructura del reporte

El resumen se divide en tres secciones principales:

=== "Sección de Ventas (Débito Fiscal)"

    !!! note "VENTAS — Débito Fiscal"
        Detalla todos los montos de IVA generados por las ventas del periodo:

        | Campo | Descripción |
        |-------|-------------|
        | **Ventas con crédito fiscal** | Ventas realizadas a contribuyentes (facturas de crédito fiscal). |
        | **Ventas consumidor final** | Ventas realizadas a consumidores finales. |
        | **Ventas con facturas de exportación** | Ventas de exportación registradas en el periodo. |
        | **Notas de crédito (ventas)** | Notas de crédito emitidas — se **restan** del total de ventas. |
        | **Total Débito Fiscal** | Suma neta del IVA generado por ventas. |

    <!-- Sección de ventas del resumen de liquidación de IVA -->
    **![Sección de ventas del resumen de liquidación de IVA](../../assets/reportes/impuestos/1.15-IVA-15-SALES.png){ align=center }**

=== "Sección de Compras (Crédito Fiscal)"

    !!! note "COMPRAS — Crédito Fiscal"
        Detalla todos los montos de IVA acreditables provenientes de las compras del periodo:

        | Campo | Descripción |
        |-------|-------------|
        | **Compras internas** | Compras realizadas a proveedores nacionales. |
        | **Compras al exterior** | Importaciones y adquisiciones internacionales. |
        | **Compras a sujetos excluidos** | Compras realizadas a sujetos excluidos del IVA. |
        | **Notas de crédito (compras)** | Notas de crédito recibidas — se **restan** del total de compras. |
        | **Total Crédito Fiscal** | Suma neta del IVA acreditable por compras. |

    <!-- Sección de compras del resumen de liquidación de IVA -->
    **![Sección de compras del resumen de liquidación de IVA](../../assets/reportes/impuestos/1.15-IVA-15-PURCHASES.png){ align=center }**

=== "Resumen de Liquidación"

    !!! note "RESUMEN DE LIQUIDACIÓN"
        Calcula el resultado final de la liquidación del IVA para el periodo:

        | Campo | Descripción |
        |-------|-------------|
        | **Total Débito Fiscal** | IVA total generado por ventas. |
        | **Total Crédito Fiscal** | IVA total acreditable por compras. |
        | **Remanente del periodo anterior** | Campo editable para ingresar el remanente (excedente de crédito fiscal) del periodo anterior. El sistema **guarda automáticamente** el último valor ingresado. |
        | **TOTAL A PAGAR IVA** | Monto final a pagar en concepto de IVA. 
        | **Remanente para el próximo periodo** | Si el crédito fiscal excede al débito fiscal, el excedente se traslada al siguiente periodo. También se muestra al final del resumen. |

    <!-- Resumen de liquidación del reporte -->
    **![Resumen de liquidación de IVA](../../assets/reportes/impuestos/1.15-IVA-15-SUMMARY.png){ align=center }**

### 🧮 Fórmula de cálculo

```
Liquidación = Total Débito Fiscal − Total Crédito Fiscal − Remanente Periodo Anterior

Si Liquidación > 0 → TOTAL A PAGAR IVA = Liquidación
Si Liquidación ≤ 0 → Remanente para el próximo periodo = |Liquidación|
```

### 🖥️ Vista previa del reporte

Vista previa del reporte **![Resumen de liquidación de IVA — Vista completa](../../assets/reportes/impuestos/1.15-IVA-15-SUMMARY.png){ align=center }**

??? abstract "1.5 Resumen de liquidación de IVA - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA15.PDF){ .md-button }**
    - **[Descargar versión Excel :material-microsoft-excel:](../../assets/reportes/impuestos/IVA15_CON.XLS){ .md-button }**

---

## 🧾 **3. Reportes de renta**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Reportes de renta -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Reportes de renta**"
    ``` mermaid
    graph LR
      A[Reportes de renta]:::root

      subgraph "Listado de reportes:"
        B[3.1 Reporte de renta]
        C[3.2 Reporte de renta por NIT]
        D[3.3 Constancias de renta]
      end

      A --> B
      A --> C
      A --> D

    click B "#31-reporte-de-renta" "Ir a Reporte de renta"
    click C "#32-reporte-de-renta-por-nit" "Ir a Reporte de renta por NIT"
    click D "#33-constancias-de-renta" "Ir a Constancias de renta"
    ```
---

### **3.1  Reporte de renta**

!!! info "Descripción del reporte"
    Este reporte muestra un formato de retenciones de renta para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)

    **![Filtros de reporte de renta](../../assets/reportes/impuestos/3.11-IVA-31-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Reporte de renta](../../assets/reportes/impuestos/IVA31.png){ align=center }**

??? abstract "3.1 Reporte de renta - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA31.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA31_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA31_PLN.xlsx){ .md-button }**

---

### **3.2  Reporte de renta por NIT**

!!! info "Descripción del reporte"
    Este reporte muestra un formato de retenciones de renta por NIT para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)

    **![Filtros de reporte de renta por NIT](../../assets/reportes/impuestos/3.12-IVA-32-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Reporte de renta](../../assets/reportes/impuestos/IVA32.png){ align=center }**

??? abstract "3.2 Reporte de renta por NIT - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA32.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA32_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA32_PLN.xlsx){ .md-button }**

---

### **3.3  Constancias de renta**

!!! info "Descripción del reporte"
    Este reporte muestra un formato de constancias de renta para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)

    **![Filtros de reporte de renta](../../assets/reportes/impuestos/3.13-IVA-33-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Constancias de renta](../../assets/reportes/impuestos/IVA33.png){ align=center }**

??? abstract "3.3 Constancia de renta - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA33.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA33_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA33_PLN.xlsx){ .md-button }**

---

## 📚 **4. Libros de IVA DTE's Tamaño Carta**
<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Libros de IVA DTE's Tamaño Carta -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Libros de IVA DTE's Tamaño Carta**"
    ``` mermaid
    graph LR
      A[Libros de IVA DTE's Tamaño Carta]:::root

      subgraph "Listado de reportes:"
        B[4.1 Libro de ventas al consumidor DTE's Tamaño Carta]
        C[4.2 Libro de ventas al contribuyente DTE's Tamaño Carta]
        D[4.3 Libro de compras DTE's Tamaño Carta]
      end

      A --> B
      A --> C
      A --> D

    click B "#41-libro-de-ventas-al-consumidor-dtes-tamano-carta" "Ir a libro de ventas al consumidor DTE's tamaño carta"
    click C "#42-libro-de-ventas-al-contribuyente-dtes-tamano-carta" "Ir a Libro de ventas al contribuyente DTE's tamaño carta"
    click D "#43-libro-de-compras-dtes-tamano-carta" "Ir a libro de compras DTE's tamaño carta"
    ```
---

### **4.1  Libro de ventas al consumidor DTE's Tamaño Carta**

!!! info "Descripción del reporte"
    Este reporte muestra un formato en tamaño carta del libro de ventas al consumidor orientado a DTE's para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al consumidor](../../assets/reportes/impuestos/4.11-IVA-41-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al consumidor DTE's Tamaño Carta](../../assets/reportes/impuestos/IVA41.png){ align=center }**

??? abstract "4.1 Libro de ventas al consumidor DTE's Tamaño Carta - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA41.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA41_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA41_PLN.xlsx){ .md-button }**

---

### **4.2  Libro de ventas al contribuyente DTE's Tamaño Carta**

!!! info "Descripción del reporte"
    Este reporte muestra un formato en tamaño carta del libro de ventas al contribuyente orientado a DTE's para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al contribuyente](../../assets/reportes/impuestos/4.12-IVA-42-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al contribuyente DTE's Tamaño Carta](../../assets/reportes/impuestos/IVA42.png){ align=center }**

??? abstract "4.2 Libro de ventas al contribuyente DTE's Tamaño Carta - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA42.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA42_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA42_PLN.xlsx){ .md-button }**

---

### **4.3  Libro de compras DTE's Tamaño Carta**

!!! info "Descripción del reporte"
    Este reporte muestra un formato en tamaño carta del libro de compras orientado a DTE's para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)

    **![Filtros de libro de compras](../../assets/reportes/impuestos/4.13-IVA-43-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de compras DTE's Tamaño Carta](../../assets/reportes/impuestos/IVA43.png){ align=center }**

??? abstract "4.3 Libro de compras DTE's Tamaño Carta - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA43.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA43_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA43_PLN.xlsx){ .md-button }**

---

## 📚 **5. Libros de IVA DTE's Tamaño Oficio**
<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Libros de IVA DTE's Tamaño Oficio -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Libros de IVA DTE's Tamaño Oficio**"
    ``` mermaid
    graph LR
      A[Libros de IVA DTE's Tamaño Oficio]:::root

      subgraph "Listado de reportes:"
        B[5.1 Libro de ventas al consumidor DTE's Tamaño Oficio]
        C[5.2 Libro de ventas al contribuyente DTE's Tamaño Oficio]
        D[5.3 Libro de compras DTE's Tamaño Oficio]
      end

      A --> B
      A --> C
      A --> D

    click B "#51-libro-de-ventas-al-consumidor-dtes-tamano-oficio" "Ir a libro de ventas al consumidor DTE's tamaño oficio"
    click C "#52-libro-de-ventas-al-contribuyente-dtes-tamano-oficio" "Ir a Libro de ventas al contribuyente DTE's tamaño oficio"
    click D "#53-libro-de-compras-dtes-tamano-oficio" "Ir a libro de compras DTE's tamaño oficio"
    ```
---

### **5.1  Libro de ventas al consumidor DTE's Tamaño oficio**

!!! info "Descripción del reporte"
    Este reporte muestra un formato en tamaño oficio del libro de ventas al consumidor orientado a DTE's para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al consumidor](../../assets/reportes/impuestos/5.11-IVA-51-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al consumidor DTE's Tamaño Oficio](../../assets/reportes/impuestos/IVA51.png){ align=center }**

??? abstract "5.1 Libro de ventas al consumidor DTE's Tamaño Oficio - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA51.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA51_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA51_PLN.xlsx){ .md-button }**

---

### **5.2  Libro de ventas al contribuyente DTE's Tamaño Oficio**

!!! info "Descripción del reporte"
    Este reporte muestra un formato en tamaño oficio del libro de ventas al contribuyente orientado a DTE's para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al contribuyente](../../assets/reportes/impuestos/5.12-IVA-52-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al contribuyente DTE's Tamaño Oficio](../../assets/reportes/impuestos/IVA52.png){ align=center }**

??? abstract "5.2 Libro de ventas al contribuyente DTE's Tamaño Oficio - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA52.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA52_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA52_PLN.xlsx){ .md-button }**

---

### **5.3  Libro de compras DTE's Tamaño Oficio**

!!! info "Descripción del reporte"
    Este reporte muestra un formato en tamaño oficio del libro de compras orientado a DTE's para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)

    **![Filtros de libro de compras](../../assets/reportes/impuestos/5.13-IVA-53-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de compras DTE's Tamaño Oficio](../../assets/reportes/impuestos/IVA53.png){ align=center }**

??? abstract "5.3 Libro de compras DTE's Tamaño Oficio - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA53.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA53_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA53_PLN.xlsx){ .md-button }**

---

## 📚 **6. Libros de IVA DTE's agrupados por establecimiento, punto de venta y departamento**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Libros de IVA DTE's agrupados por establecimiento, punto de venta y departamento -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Libros de IVA DTE's agrupados por establecimiento, punto de venta y departamento**"
    ``` mermaid
    graph LR
      A[Libros de IVA DTE's agrupados por establecimiento, punto de venta y departamento]:::root

      subgraph "Listado de reportes:"
        B[6.1 Libro de ventas al consumidor DTE's por establecimiento y punto de venta]
        C[6.2 Libro de ventas al contribuyente DTE's por establecimiento y punto de venta]
        D[6.3 Libro de compras DTE's por departamento]
      end

      A --> B
      A --> C
      A --> D

    click B "#61-libro-de-ventas-al-consumidor-dtes-por-establecimiento-y-punto-de-venta" "Ir a libro de ventas al consumidor DTE's por establecimiento y punto de venta"
    click C "#62-libro-de-ventas-al-contribuyente-dtes-por-establecimiento-y-punto-de-venta" "Ir a Libro de ventas al contribuyente DTE's por establecimiento y punto de venta"
    click D "#63-libro-de-compras-dtes-por-departamento" "Ir a libro de compras DTE's por departamento"
    ```
---

### **6.1  Libro de ventas al consumidor DTE's por establecimiento y punto de venta**

!!! info "Descripción del reporte"
    Este reporte muestra un formato del libro de ventas al consumidor orientado a DTE's agrupado por departamento y puntoo de venta para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al consumidor](../../assets/reportes/impuestos/6.11-IVA-61-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al consumidor DTE's por establecimiento y punto de venta](../../assets/reportes/impuestos/IVA61.png){ align=center }**

??? abstract "6.1 Libro de ventas al consumidor DTE's por establecimiento y punto de venta - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA61.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA61_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA61_PLN.xlsx){ .md-button }**

---

### **6.2  Libro de ventas al contribuyente DTE's por establecimiento y punto de venta**

!!! info "Descripción del reporte"
    Este reporte muestra un formato del libro de ventas al contribuyente orientado a DTE's agrupado por establecimiento y punto de venta para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al contribuyente](../../assets/reportes/impuestos/6.12-IVA-62-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al contribuyente DTE's Tamaño Oficio](../../assets/reportes/impuestos/IVA62.png){ align=center }**

??? abstract "6.2 Libro de ventas al contribuyente DTE's por establecimiento y punto de venta - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA62.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA62_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA62_PLN.xlsx){ .md-button }**

---

### **6.3  Libro de compras DTE's por departamento**

!!! info "Descripción del reporte"
    Este reporte muestra un formato del libro de compras orientado a DTE's agrupado por departamento para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Periodo (Mes - Año)

    **![Filtros de libro de compras](../../assets/reportes/impuestos/6.13-IVA-63-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de compras DTE's por departamento](../../assets/reportes/impuestos/IVA63.png){ align=center }**

??? abstract "6.3 Libro de compras DTE's por departamento - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA63.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA63_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA63_PLN.xlsx){ .md-button }**

---

## 📚 **7. Libros de IVA DTE's con contribuciones especiales**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Libros de IVA DTE's con contribuciones especiales -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Libros de IVA DTE's con contribuciones especiales**"
    ``` mermaid
    graph LR
      A[Libros de IVA DTE's con contribuciones especiales]:::root

      subgraph "Listado de reportes:"
        B[7.1 Libro de ventas al consumidor Incluye Fovial y Cotrans]
        C[7.2 Libro de ventas al contribuyente Incluye Fovial y Cotrans]
        D[7.3 Libro de ventas al consumidor Incluye retención de renta y otros impuestos]
      end

      A --> B
      A --> C
      A --> D

    click B "#71-libro-de-ventas-al-consumidor-incluye-fovial-y-cotrans" "Ir a libro de ventas al consumidor incluye fovial y cotrans"
    click C "#72-libro-de-ventas-al-contribuyente-incluye-fovial-y-cotrans" "Ir a Libro de ventas al contribuyente incluye fovial y cotrans"
    click D "#73-libro-de-ventas-al-consumidor-incluye-retencion-de-renta-y-otros-impuestos" "Ir a libro de ventas al consumidor incluye retención de renta y otros impuestos"
    ```
---

### **7.1 Libro de ventas al consumidor Incluye Fovial y Cotrans**

!!! info "Descripción del reporte"
    Este reporte muestra un formato del libro de ventas al consumidor orientado a DTE's detallando las contribuciones de fovial y cotrans para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al consumidor](../../assets/reportes/impuestos/7.11-IVA-71-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al consumidor DTE's Incluye Fovial y Cotrans](../../assets/reportes/impuestos/IVA71.png){ align=center }**

??? abstract "7.1 Libro de ventas al consumidor DTE's (Incluye Fovial y Cotrans) - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA71.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA71_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA71_PLN.xlsx){ .md-button }**

---

### **7.2 Libro de ventas al contribuyente Incluye Fovial y Cotrans**

!!! info "Descripción del reporte"
    Este reporte muestra un formato del libro de ventas al contribuyente orientado a DTE's detallando las contribuciones de fovial y cotrans para declaración de impuestos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    **![Filtros de libro de ventas al contribuyente](../../assets/reportes/impuestos/7.12-IVA-72-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![Libro de ventas al contribuyente DTE's Incluye Fovial y Cotrans](../../assets/reportes/impuestos/IVA72.png){ align=center }**

??? abstract "7.2 Libro de ventas al contribuyente DTE's (Incluye Fovial y Cotrans) - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA72.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA72_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA72_PLN.xlsx){ .md-button }**

---

### **7.3 Libro de ventas al consumidor Incluye retención de renta y otros impuestos**

!!! info "Descripción del reporte"
    Este reporte muestra un formato del libro de ventas al consumidor orientado a DTE's, presentando **los otros impuestos y la retención de renta en columnas separadas**, para declaración de impuestos. Puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Departamento (Centro de costo)

    <!-- filtros del reporte -->
    **![TODO: Insertar Imagen - Filtros del libro de ventas al consumidor con retención de renta](../../assets/reportes/impuestos/7.3-IVA-73-FILTER.png){ align=center }**

    Es posible exportarlo a formato Excel, ya sea de forma consolidada o detallada (Plano).

Vista previa del reporte **![TODO: Insertar Imagen - Libro de ventas al consumidor incluye retención de renta y otros impuestos](../../assets/reportes/impuestos/IVA73.png){ align=center }**

??? abstract "7.3 Libro de ventas al consumidor Incluye retención de renta y otros impuestos - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/IVA73.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA73_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/impuestos/IVA73_PLN.xlsx){ .md-button }**

---

## 🎁 **8. Donaciones**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Donaciones -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Donaciones**"
    ``` mermaid
    graph LR
      A[Donaciones]:::root

      subgraph "Listado de reportes:"
        B[8.1 Informe F960 de Donaciones]
      end

      A --> B

    click B "#81-informe-f960-de-donaciones" "Ir al informe F960 de Donaciones"
    ```
---

### **8.1 Informe F960 de Donaciones**

!!! info "Descripción del reporte"
    Este reporte genera el informe **F960 de Donaciones** requerido por el Ministerio de Hacienda, a partir de los documentos de donación registrados en el período.

    <!-- filtros del reporte -->
    **![TODO: Insertar Imagen - Filtros del informe F960 de donaciones](../../assets/reportes/impuestos/8.1-F960-FILTER.png){ align=center }**

!!! warning "Disponibilidad"
    Este informe está disponible en el appset **INVFACT2 / ContaPortable PRO**.

Vista previa del reporte **![TODO: Insertar Imagen - Informe F960 de donaciones](../../assets/reportes/impuestos/F960.png){ align=center }**

??? abstract "8.1 Informe F960 de Donaciones - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/impuestos/F960.PDF){ .md-button }**

---

## 🔗 Módulos relacionados

- [Impuestos y Retenciones](/modulos/Impuestos/) — Gestión de liquidaciones de IVA y retenciones
- [Facturación](/modulos/Facturacion/) — Generación de comprobantes fiscales
- [Inventario](/modulos/Inventario/) — Información de movimientos de compras

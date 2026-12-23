---
description: Resumen de categorías de reportes de clientes incluídos en ContaPortable. 
---

# **Reportes de clientes**

Esta página reúne el detalle de los reportes incluídos en la categoría de clientes en el sistema **ContaPortable**.

!!! note "Eventos de Retorno"
    Los reportes de movimientos y documentos emitidos, de saldos por antigüedad y de resúmenes/estadísticas de venta de esta categoría descuentan automáticamente los montos de los documentos que tengan un **Evento de Retorno** aplicado en el periodo consultado. Ver [Eventos de Retorno en reportes](../../modulos/Informes_anexos/F07/eventos_retorno_en_reportes.md).

<!-- Se agrega el código mermaid para diagramar las subcategorías de clientes -->
!!! tip "Diagrama de las subcategorías contenidas en **Reportes de clientes**"
    ``` mermaid
    graph TD
      A[Reportes de clientes]:::root

      subgraph "Subcategorías"
        B[1. Movimientos]
        C[2. Saldos por antigüedad]
        D[3. Resúmenes y estadísticas de venta]
        E[4. Antigüedad de saldos por factura]
        F[5. Control de cobros y comisiones]
        G[6. Información de clientes]
      end

      A --> B
      A --> C
      A --> D
      A --> E
      A --> F
      A --> G

    click B "#1-movimientos" "Ir a movimientos"
    click C "#2-saldos-por-antiguedad" "Ir a saldos por antigüedad"
    click D "#3-resumenes-y-estadisticas-de-venta" "Ir a Resúmenes y estadísticas de venta"
    click E "#4-antiguedad-de-saldos-por-factura" "Ir a antigüedad de saldos por factura"
    click F "#5-control-de-cobros-y-comisiones" "Ir a control de cobros y comisiones"
    click G "#6-informacion-de-clientes" "Ir a control de información de clientes"
    ```
---

## 📋 **1. Movimientos**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de movimientos -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Movimientos**"
    ``` mermaid
    graph LR
      A[Movimientos]:::root

      subgraph "Listado de reportes:"

        B[1.1 Movimientos por cliente]
        C[1.2 Facturas pendientes por cliente]
        D[1.3 Facturas por cliente]
        E[1.4 Cobros por clientes]
        F[1.6 Cobros por departamento]
        G[1.7 Listado de documentos emitidos]
        N[1.8 Listado de facturas con retención]
        H[1.11 Reporte de productos vendidos]
        I[1.12 Listado de facturas de sujeto excluido]
        J[1.13 Listado de cotizaciones emitidas]
        K[1.14 Listado de comprobantes con documento relacionado]
        L[1.17 Gestión y envío de email de avisos de cobro]
        M[1.18 Productos vendidos agrupados por familia de inventario]
      end
      A --> B
      A --> C
      A --> D
      A --> E
      A --> F
      A --> G
      A --> H
      A --> I
      A --> J
      A --> K
      A --> L
      A --> M
      A --> N

    click B "#11-movimientos-por-cliente" "Ir a reporte de movimientos por cliente"
    click C "#12-facturas-pendientes-por-cliente" "Ir a reporte de facturas pendientes por cliente"
    click D "#13-facturas-por-clientes" "Ir a reporte de facturas por cliente"
    click E "#14-cobros-por-clientes" "Ir a reporte cobros por clientes"
    click F "#16-cobros-por-departamento" "Ir a reporte de cobros por departamento"
    click G "#17-listado-de-documentos-emitidos" "Ir a reporte de listado de documentos emitidos"
    click H "#111-reporte-de-productos-vendidos" "Ir a reporte de productos vendidos"
    click I "#112-listado-de-facturas-de-sujeto-excluido" "Ir a reporte de listado de facturas de sujeto excluido"
    click J "#113-listado-de-cotizaciones-emitidas" "Ir a reporte de listado de cotizaciones emitidas"
    click K "#114-listado-de-comprobantes-con-documento-relacionado" "Ir a reporte de listado de comprobantes con documentos relacionados"
    click L "#117-gestion-y-envio-de-email-de-avisos-de-cobro" "Ir a reporte de gestión y envío de email de avisos de cobro"
    click M "#118-productos-vendidos-agrupados-por-familia-de-inventario" "Ir a reporte de productos vendidos agrupados por familia de inventario"
    click N "#18-listado-de-facturas-con-retencion" "Ir a reporte de listado de facturas con retención"
    ```
---

### 1.1  Movimientos por cliente

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de movimientos por cliente realizados desde el módulo de facturación, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Clientes (Todos o bloques)
    - Afiliadas

    **![Filtros de reporte listado de movimientos ](../../assets/reportes/clientes/1.1-CLI11-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel, ya sea de forma agrupada (Esquematizado) o detallada (Plano).

Vista previa del reporte **![Reporte de listado de movimientos por cliente](../../assets/reportes/clientes/CLI11_ISSUE.png){ align=center }**

??? abstract "1.1 Movimientos por cliente - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI11.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI11_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI11_PLN.xlsx){ .md-button }**

!!! note "Invalidaciones de DTE fuera de periodo"
    Cuando un DTE se invalida en un periodo posterior al de su emisión, el reporte presenta el total en la columna de abono (Haber) del periodo en que ocurrió la invalidación.

---

### 1.2  Facturas pendientes de cobro por cliente

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de facturas pendientes por cliente con información de los días y saldos pendientes de las documentos emitidos que no han sido cobrados, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Clientes (Todos o bloques)
    - Permite seleccionar si se usará la fecha de quedan para el cálculo

    **![Filtros de reporte de facturas pendientes por cliente ](../../assets/reportes/clientes/1.2-CLI12-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel.

Vista previa del reporte **![Reporte de listado de facturas pendientes por cliente](../../assets/reportes/clientes/CLI12.png){ align = center }**

??? abstract "1.2 Facturas pendientes por cliente - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI12.PDF){ .md-button }**
    - **[Descargar versión Excel :material-microsoft-excel:](../../assets/reportes/clientes/CLI12.xlsx){ .md-button }**

!!! note "Qué registros incluye"
    El reporte lista únicamente los documentos con saldo pendiente: los que quedaron en $0 no aparecen en el listado.

!!! note "Documentos negativos (CCF y facturas)"
    Un documento en negativo resta del saldo de su documento original, una sola vez:

    - Un **CCF negativo** importado desde JSON resta del saldo de su CCF original.
    - Una **factura negativa** sin documento relacionado resta de la factura original del mismo cliente y número.
    - Si un documento tiene varios negativos, aparece una sola vez, con el total restado.

    Cuando el saldo del original queda en cero, deja de aparecer en el listado. La misma regla aplica al aviso de cobro (CLI1A).

!!! info "Reporte relacionado — CLI19"
    El reporte de facturas pendientes de cobro (CLI19) incluye las **notas de débito** relacionadas al calcular los saldos pendientes. Aplica la misma regla de documentos negativos que CLI12.

---

### 1.3 Facturas emitidas por cliente

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de facturas emitidas por cliente, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Clientes (Todos o bloques)
    - Permite seleccionar si se usará la fecha de quedan para el cálculo

    **![Filtros de reporte de facturas pendientes por cliente ](../../assets/reportes/clientes/1.2-CLI12-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel ya sea en formato plano o esquematizado.

Vista previa del reporte **![Reporte de facturas emitidas por cliente](../../assets/reportes/clientes/CLI13.png){ align = center }**

??? abstract "1.3 Facturas emitidas por cliente - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI13.PDF){ .md-button }**
     - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI13_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI13_PLN.xlsx){ .md-button }**

---

### 1.4 Cobros por clientes

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de cobros registrados agrupados por cliente. Puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Clientes (Todos o bloques)
    - Departamento

    **![Filtros de reporte de cobros por cliente ](../../assets/reportes/clientes/1.4-CLI14-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel en formato consolidado o plano.

Vista previa del reporte **![Reporte de cobros por cliente](../../assets/reportes/clientes/CLI14.png){ align = center }**

??? abstract "1.4 Cobros por clientes - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI14.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI14_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI14_PLN.xlsx){ .md-button }**

---

### 1.6 Cobros por departamento

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de cobros por departamento, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Clientes (Todos o bloques)
    - Departamentos (Todos o bloques)
    - Afiliados 

    **![Filtros de reporte de cobros por departamento ](../../assets/reportes/clientes/1.6-CLI16-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel en formato consolidado o plano.

Vista previa del reporte **![Reporte de cobros por departamento](../../assets/reportes/clientes/CLI16.png){ align = center }**

??? abstract "1.6 Cobros por departamento - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI16.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI16_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI16_PLN.xlsx){ .md-button }**

---

### 1.7 Listado de documentos emitidos

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de documentos emitidos, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Tipo de documento
    - Clientes (Todos o bloques)
    - Departamento
    - Mostrar los documentos invalidados/anulados.
    
    También permite ser ordenado por tipo de documento, fecha, cliente o documento.

    **![Filtros de reporte de listado de documentos emitidos ](../../assets/reportes/clientes/1.7-CLI17-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel.

Vista previa del reporte **![Reporte de listado de documentos emitidos](../../assets/reportes/clientes/CLI17.png){ align = center }**

??? abstract "1.7 Listado de documentos emitidos - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI17.PDF){ .md-button }**
    - **[Descargar versión Excel :material-microsoft-excel:](../../assets/reportes/clientes/CLI17_PLN.xlsx){ .md-button }**

!!! note "Correo electrónico mostrado"
    La columna de correo electrónico toma el dato del contacto marcado como **principal** del cliente. Si el cliente no tiene ninguno marcado, el sistema asigna uno automáticamente para que la columna no quede vacía.

    Puede revisar y ajustar los contactos desde la [gestión de clientes](../../modulos/facturacion/gestion_clientes.md#3-gestion-de-contactos).

!!! note "Filtro Estado del DTE"
    El filtro **Estado del DTE** reemplaza a **Facturas no impresas**. Permite listar solo los documentos en un estado: **Transmitido**, **Factura Generada**, **Sin Sello Recepción**, **Invalidación** o **Error al transmitir**, los mismos estados de la pantalla de Ventas. Con **Todos los estados** se listan también los eventos de retorno.

    El mismo filtro está en los listados de facturas con retención, por forma de pago y Ad Valorem/Específico.

---

### 1.8 Listado de facturas con retención

!!! info "Descripción del reporte"
    Este reporte lista las facturas con retención de IVA y el estado de su comprobante de retención. Puede filtrarse por:

    - Fecha
    - Tipo de documento
    - Clientes (Todos o bloques) y afiliadas
    - Departamento
    - **Estado del DTE**
    - **Comprobante de retención**: **Todas**, **Pendientes** (sin comprobante) o **Procesadas** (con comprobante)

    **![Filtro Estado del DTE del listado de facturas con retención](../../assets/reportes/clientes/1.8-CLI18-FILTER.png){ align= center }**

    **![Filtro Comprobante de retención con las opciones Todas, Pendientes y Procesadas](../../assets/reportes/clientes/1.8-CLI18-COMPROBANTE.png){ align= center }**

Vista previa del reporte **![Listado de documentos con retención con el comprobante, su fecha y su estado](../../assets/reportes/clientes/CLI18.png){ align = center }**

!!! note "De dónde sale el comprobante"
    El comprobante se toma del Libro de Compras: si se importó su JSON, se muestra su número de control, código de generación y fecha; si se capturó a mano, el número y la fecha escritos en la compra. Ver [Documentos relacionados del Comprobante de Retención](../../modulos/contabilidad/libro_compras_docs_relacionados.md).

??? note "Exportación a Excel"
    El Excel muestra el comprobante de retención, su código de generación, su fecha y su estado, y el estado del DTE.

    ![Excel del listado de facturas con retención con las columnas del comprobante](../../assets/reportes/clientes/CLI18-EXCEL.png){ align=center }

---

### 1.11 Reporte de productos vendidos

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de productos vendidos, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Tipo de documento
    - Clientes (Todos o bloques)
    - Departamento
    - Mostrar los documentos invalidados/anulados.

    También permite ser ordenado por tipo de documento, fecha, cliente o documento.

    **![Filtros de reporte de productos vendidos ](../../assets/reportes/clientes/1.11-CLI1B-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel.

Vista previa del reporte **![Reporte de productos vendidos](../../assets/reportes/clientes/CLI1B.png){ align = center }**

??? abstract "1.11 Reporte de productos vendidos - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI1B.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1B_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1B_PLN.xlsx){ .md-button }**

---

### 1.12  Listado de facturas de sujeto excluido

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de facturas de sujeto excluido emitidas desde el módulo de facturación, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Proveedor (Todos o bloques)
    - Permite incluir documentos invalidados

    **![Filtros de reporte listado de facturas de sujeto excluido emitidas](../../assets/reportes/clientes/1.12-CLI1C-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel, ya sea de forma agrupada (Esquematizado) o detallada (Plano).

Vista previa del reporte **![Reporte de listado de facturas de sujeto excluido emitidas](../../assets/reportes/clientes/CLI1C.png){ align = center }**

??? abstract "1.12 Listado de facturas de sujeto excluido emitidas - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI1C.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1C_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1C_PLN.xlsx){ .md-button }**

---

### 1.13  Listado de cotizaciones emitidas

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de cotizaciones emitidas desde el módulo de facturación, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha
    - Clientes (Todos o bloques)
    - Códigos de inventario (Todos o bloques)
    - Permite incluir servicios (Línea descriptivas sin código vinculado)
    - Departamento (Centro de costo)

    **![Filtros de reporte listado de cotizaciones emitidas](../../assets/reportes/clientes/1.13-COT-LIST-FILTER.png){ align=center }**

    El reporte de listado de cotizaciones puede ser ordenado por las siguientes columnas:

    - Fecha
    - Número de documento
    - Cliente
    - Código de inventario
    - Cantidad de unidades
    - Porcentaje de descuento
    - Monto de descuento
    - Monto total
    - Monto total con descuento

    **Nota: En el caso de la exportación a excel en modo esquematizado el orden seleccionado también hace que los registros se agrupen por la misma columna** 

    ![Formas de ordenamiento de reporte CLI1D](../../assets/reportes/clientes/1.13-COT-LIST-ORDER.png)

    Es posible exportarlo a formato Excel, ya sea de forma agrupada (Esquematizado) o detallada (Plano).

Vista previa del reporte **![Reporte de listado de cotizaciones emitidas](../../assets/reportes/clientes/1.13-COT-LIST.png){ align=center }**

??? abstract "1.13 Listado de cotizaciones emitidas - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/1.13-COT-LIST.pdf){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/1.13-COT-LIST-CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/1.13-COT-LIST-PLN.xlsx){ .md-button }**

---

### 1.14  Listado de comprobantes con documentos relacionados

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de comprobantes con documento relacionado, esto incluye notas de crédito, notas de débito, notas de remisión y comprobantes de retención, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Clientes (Todos o bloques)
    - Permite incluir documentos anulados/ invalidados o revertidos

    **![Filtros de reporte listado de comprobantes con documentos relacionados](../../assets/reportes/clientes/1.14-CLI1E-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel, ya sea de forma agrupada (Esquematizado) o detallada (Plano).

Vista previa del reporte **![Reporte de listado de comprobantes con documentos relacionados](../../assets/reportes/clientes/CLI1E.png){ align= center }**

??? abstract "1.14 Listado de comprobantes con documentos relacionados - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI1E.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1E_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1E_PLN.xlsx){ .md-button }**

---

### 1.17  Gestión y envío de email de avisos de cobro

!!! info "Descripción del reporte"
    Este reporte muestra un formato que contiene un listado de facturas pendientes por cliente con información de los días y saldos pendientes de las documentos emitidos que no han sido cobrados, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha de corte
    - Clientes (Todos o bloques)
    - Permite seleccionar si se usará la fecha de quedan para el cálculo
    - Cuentas bancarias a mostrar en el reporte para efectuar depósitos
    - Correo a mostrar en el reporte
    - Departamento (Centro de costo)

    **![Filtros de reporte de gestión y envío de email de avisos de cobro ](../../assets/reportes/clientes/1.17-CLI1H-FILTER.png){ align= center }**

    Es posible exportarlo a formato Excel y también a PDF directamente desde la interfaz.

    **Nota importante**: Este reporte además incluye una interfaz que permite gestionar el envío por correo de las notificaciones/avisos de cobro a los clientes. 
    Para más información, consulte:
    **[Interfaz de gestión y envío de avisos de cobro :material-arrow-right-bold-box-outline:](CLI1H.md){ .md-button}** 

    !!! info "Reporte tradicional de aviso de cobro (CLI1A)"
        El reporte tradicional de aviso de cobro (CLI1A) permite personalizar el **teléfono** y el **correo electrónico** que se muestran en el aviso y en el correo enviado al cliente.

Vista previa del reporte **![Reporte de gestión y envío de email de avisos de cobro](../../assets/reportes/clientes/CLI1H.png){ align = center }**

??? abstract "1.17 Gestión y envío de email de avisos de cobro - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI1H.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1H_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1H_PLN.xlsx){ .md-button }**

---

### 1.18 Productos vendidos agrupados por familia de inventario

!!! info "Descripción del reporte"
    Este reporte muestra un resumen de los productos vendidos en un rango de fechas específico, agrupado por familias de inventario. Puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Códigos de inventario (Todos o bloques)
    - Clientes (Todos o bloques)

    **![Reporte de productos vendidos agrupados por familia de inventario](../../assets/reportes/clientes/1.18-CLI1I-FILTER.png){ align= center }** 

    Es posible exportarlo a formato Excel ya sea de forma consolidada o detallada.

Vista previa del reporte **![Reporte Ventas por familia](../../assets/reportes/clientes/CLI1I.png){ align = center }**

??? abstract "1.18 Productos vendidos agrupados por familia de inventario - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI1I.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1I_CON.xlsx){ .md-button }**
    - **[Descargar versión Excel (Plano) :material-microsoft-excel:](../../assets/reportes/clientes/CLI1I_PLN.xlsx){ .md-button }**

!!! info "Disponibilidad del reporte"
    Este reporte (CLI1I) puede mostrarse u ocultarse del listado de reportes de clientes mediante un parámetro de configuración. Si no lo encuentra, consúltelo con su administrador.

---

## ⏳ **2. Saldos por antigüedad**

!!! info "Montos elevados"
    Los reportes de antigüedad de saldos admiten totales en millones sin truncar las cifras, por lo que pueden usarse en carteras de cualquier tamaño.

!!! note "Exportaciones invalidadas en un mes posterior (CLI21 a CLI25)"
    En los reportes de antigüedad de saldos a 30, 60, 90, 120 y 150 días (CLI21 a CLI25), cuando una factura de exportación se invalida en un mes posterior, el cargo original se conserva en el periodo en que se emitió y la reversión se muestra aparte. Antes el reporte solo mostraba el valor negativo. Además, el reporte a 30 días (CLI21) mostraba la lista sin ningún cargo; ya se corrigió.

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de saldos por antigüedad -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Saldos por antigüedad**"
    ``` mermaid
    graph LR
      A[Saldos por antigüedad]:::root

      subgraph "Listado de reportes:"

        B[2.1 Antigüedad de saldos a 30 días]
        C[2.2 Antigüedad de saldos - formato Infored]
      end

      A --> B
      A --> C

    click B "#21-antiguedad-de-saldos-a-30-dias" "Ir a antigüedad de saldos a 30 días"
    click C "#22-antiguedad-de-saldos-formato-infored" "Ir a antigüedad de saldos - formato Infored"
    ```
---

### 2.1 Antigüedad de saldos a 30 días

!!! info "Descripción del reporte"
    Este reporte muestra los saldos pendientes de cobro por cliente, agrupados en tres rangos de antigüedad (0-30, 30-60 y más de 60 días), puede ser filtrado por medio de los siguientes parámetros:

    - Fecha de corte
    - Clientes (Todos o bloques)

    Es posible exportarlo a formato Excel.

---

### 2.2 Antigüedad de saldos - formato Infored

!!! info "Descripción del reporte"
    Este reporte muestra los saldos pendientes de cobro por cliente en el formato requerido para el reporte a centrales de riesgo (Infored), puede ser filtrado por medio de los siguientes parámetros:

    - Fecha de corte
    - Clientes (Todos o bloques)
    - Departamento

    Es posible exportarlo a formato Excel.

---

## 📈 **3. Resúmenes y estadísticas de venta**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de estadísticas -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Resúmenes y estadísticas de venta**"
    ``` mermaid
    graph LR
      A[Estadísticas de venta]:::root

      subgraph "Listado de reportes:"

        B[3.1 Clientes con más facturación CLI31]
        C[3.2 Estadísticas CLI32]
        D[3.3 Ventas por cliente]
        E[3.4 Concepto en facturas]
        F[3.5 Ventas por departamento]
      end

      A --> B
      A --> C
      A --> D
      A --> E
      A --> F

    click B "#31-clientes-con-mas-facturacion-cli31" "Ir a Clientes con más facturación"
    click C "#32-estadisticas-cli32" "Ir a Estadísticas"
    click D "#33-ventas-por-cliente" "Ir a ventas por cliente"
    click E "#34-concepto-en-facturas" "Ir a concepto en facturas"
    click F "#35-ventas-por-departamento" "Ir a ventas por departamento"
    ```
---

### 3.1 Clientes con más facturación (CLI31)

!!! info "Descripción del reporte"
    Este reporte permite visualizar un top de los clientes con mayor facturación.
    Se ha habilitado la **Exportación a Excel**.


---

### 3.2 Estadísticas (CLI32)

!!! info "Descripción del reporte"
    Reporte complementario de estadísticas de venta.
    Se ha habilitado la **Exportación a Excel**.


---

### 3.3 Ventas por cliente

!!! info "Descripción del reporte"
    Este reporte muestra el total facturado agrupado por cliente y departamento en un rango de fechas, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Clientes (Todos o bloques)

    Es posible exportarlo a formato Excel.

---

### 3.4 Concepto en facturas

!!! info "Descripción del reporte"
    Este reporte muestra un resumen de los conceptos (productos o servicios) facturados en un rango de fechas, con la cantidad, precio promedio y monto total de cada concepto, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Clientes (Todos o bloques)

    Es posible exportarlo a formato Excel.

---

### 3.5 Ventas por departamento

!!! info "Descripción del reporte"
    Este reporte muestra en formato de gráfica el total de ventas agrupado por departamento (centro de costo) en un rango de fechas.

---

## ⏳ **4. Antigüedad de saldos por factura**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de antigüedad de saldos por factura -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Antigüedad de saldos por factura**"
    ``` mermaid
    graph LR
      A[Antigüedad de saldos por factura]:::root

      subgraph "Listado de reportes:"

        B[4.1 Antigüedad de saldos de clientes a 60 días]
      end

      A --> B

    click B "#41-antiguedad-de-saldos-de-clientes-a-60-dias" "Ir a antigüedad de saldos de clientes a 60 días"
    ```
---

### 4.1 Antigüedad de saldos de clientes a 60 días

!!! info "Descripción del reporte"
    Este reporte muestra el detalle, factura por factura, de los saldos pendientes de cobro por cliente, agrupados en seis rangos de antigüedad (al vencimiento, 0-15, 15-30, 30-45, 45-60 y más de 60 días). Incluye información del documento como número de control y código de generación, puede ser filtrado por medio de los siguientes parámetros:

    - Fecha de corte
    - Clientes (Todos o bloques)

    Es posible exportarlo a formato Excel.

---

## 💵 **5. Control de cobros y comisiones**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Control de cobros y comisiones -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Control de cobros y comisiones**"
    ``` mermaid
    graph LR
      A[Información de clientes]:::root

      subgraph "Listado de reportes:"

        B[5.1 Detalle de cobros y comisiones]
        C[5.2 Cobros y comisiones tabulados]
      end

      A --> B
      A --> C

    click B "#51-detalle-de-cobros-y-comisiones" "Ir a reporte de detalle de cobros y comisiones"
    click C "#52-cobros-y-comisiones-tabulados" "Ir a reporte de cobros y comisiones tabulados"
    ```
---

### 5.1 Detalle de cobros y comisiones

!!! info "Descripción del reporte"
    Este reporte muestra un detalle de cobros y comisiones para los productos vendidos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Días para el cálculo de la fecha de vencimiento (En el cuál aplica la comisión a partir del cobro de la factura)

    **![Filtros de reporte de detalle de cobros y comisiones](../../assets/reportes/clientes/5.11-CLI51-FILTER.png){ align= center }**

    De la misma forma es posible exportarlo a formato Excel.

Vista previa del reporte

**![Reporte de detalle de cobros y comisiones](../../assets/reportes/clientes/CLI51.png){ align = center }**

??? abstract "5.1 Detalle de cobros y comisiones - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI51.PDF){ .md-button }**
    - **[Descargar versión Excel (Detalle) :material-microsoft-excel:](../../assets/reportes/clientes/CLI51_EXCEL.xlsx){ .md-button }**

---

### 5.2 Cobros y comisiones tabulados

!!! info "Descripción del reporte"
    Este reporte muestra un archivo de excel con la tabulación de los cobros y comisiones para los productos vendidos, puede ser filtrado por medio de los siguientes parámetros:

    - Rango de fechas
    - Días para el cálculo de la fecha de vencimiento (En el cuál aplica la comisión a partir del cobro de la factura)

    **![Filtros de reporte de detalle de cobros y comisiones](../../assets/reportes/clientes/5.12-CLI52-FILTER.png){ align= center }**

    **Nota: Solamente se puede exportar a Excel**

Vista previa del reporte

**![Reporte de cobros y comisiones tabulados](../../assets/reportes/clientes/CLI52.png){ align = center }**

??? abstract "5.2 Cobros y comisiones tabulados - Descargas de ejemplo"
    - **[Descargar versión Excel (Tabulado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI52_EXCEL.xlsx){ .md-button }**

---

## 👥 **6. Información de clientes**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de Información de clientes -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Información de clientes**"
    ``` mermaid
    graph LR
      A[Información de clientes]:::root

      subgraph "Listado de reportes:"

        B[6.1 Listado de clientes]
        C[6.2 Listado de clientes con información de contactos y cuentas por cobrar]
        D[6.3 Listado de clientes con información de contactos]
      end

      A --> B
      A --> C
      A --> D

    click B "#61-listado-de-clientes" "Ir a reporte de Listado de clientes"
    click C "#62-listado-de-clientes-con-informacion-de-contactos-y-cuentas-por-cobrar" "Ir a reporte de listado de clientes con información de contactos y cuentas por cobrar"
    click D "#63-listado-de-clientes-con-informacion-de-contactos" "Ir a reporte de listado de clientes con información de contactos"
    ```
---

### 6.1 Listado de clientes

!!! info "Descripción del reporte"
    Este reporte muestra un listado de clientes existentes en el sistema con información de números de documentos (NRC y NIT), dirección y código de actividad, puede ser filtrado por medio de los siguientes parámetros:

    - Clientes (Todos o bloques)
    - Departamento (centro de costo)

    **![Filtros de reporte listado de cotizaciones emitidas](../../assets/reportes/clientes/6.11-CLI61-FILTER.png){ align=center }**

    El reporte de listado de clientes puede ser ordenado por las siguientes columnas:

    - Código de cliente
    - Nombre de cliente
    - Departamento de empresa
    - Municipio
    - Registro de IVA
    - NIT

    **![Filtros de reporte listado de clientes](../../assets/reportes/clientes/6.11-CLI61-ORDER.png){ align=center }**

    De la misma forma es posible exportarlo a formato Excel.

Vista previa del reporte

**![Reporte de listado de clientes](../../assets/reportes/clientes/CLI61.png){ align=center }**

??? abstract "6.1 Listado de clientes - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI61.PDF){ .md-button }**
    - **[Descargar versión Excel (Consolidado) :material-microsoft-excel:](../../assets/reportes/clientes/CLI61_EXCEL.xlsx){ .md-button }**

---

### 6.2 Listado de clientes con información de contactos y cuentas por cobrar

!!! info "Descripción del reporte"
    Este reporte muestra un formato con un listado de clientes con información de contactos y cuentas por cobrar, puede ser filtrado por medio de los siguientes parámetros:

    - Clientes (Todos o bloques)
    - Departamento (Centro de costo)

    **![Filtros de reporte listado de cotizaciones emitidas](../../assets/reportes/clientes/6.12-CLI62-FILTER.png){ align=center }**

    - Código de cliente
    - Nombre de cliente
    - Departamento de empresa
    - Municipio
    - Registro de IVA
    - NIT

    **![Filtros de reporte listado de clientes](../../assets/reportes/clientes/6.11-CLI61-ORDER.png){ align=center }**

    De la misma forma es posible exportarlo a formato Excel.

Vista previa del reporte **![Reporte de listado de clientes con información de contactos y cuentas por cobrar](../../assets/reportes/clientes/CLI62.png){ align= center }**

??? abstract "6.2 Listado de clientes con información de contactos y cuentas por cobrar - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI62.PDF){ .md-button }**
    - **[Descargar versión Excel (Puede usarse como plantilla de importación de clientes) :material-microsoft-excel:](../../assets/reportes/clientes/CLI62_EXCEL.xlsx){ .md-button }**

---

### 6.3 Listado de clientes con información de contactos

!!! info "Descripción del reporte"
    Este reporte muestra un formato con un listado de clientes con información de contactos, puede ser filtrado por medio de los siguientes parámetros:

    - Clientes (Todos o bloques)
    - Departamento (Centro de costo)

    **![Filtros de reporte listado de clientes con información de contactos](../../assets/reportes/clientes/6.13-CLI63-FILTER.png){ align=center }**

    - Código de cliente
    - Nombre de cliente
    - Departamento de empresa
    - Municipio
    - Registro de IVA
    - NIT

    **![Filtros de reporte listado de clientes](../../assets/reportes/clientes/6.11-CLI61-ORDER.png){ align=center }**

    De la misma forma es posible exportarlo a formato Excel.

Vista previa del reporte **![Reporte de listado de clientes con información de contactos](../../assets/reportes/clientes/CLI63.png){ align=center }**

??? abstract "6.3 Listado de clientes con información de contactos - Descargas de ejemplo"
    - **[Descargar versión PDF :fontawesome-regular-file-pdf:](../../assets/reportes/clientes/CLI63.PDF){ .md-button }**
    - **[Descargar versión Excel (Puede usarse como plantilla de importación de clientes) :material-microsoft-excel:](../../assets/reportes/clientes/CLI63_EXCEL.xlsx){ .md-button }**

---

## 🔗 Módulos relacionados

- [Facturación](/modulos/Facturacion/) — Generación de comprobantes de venta
- [Cobros](/modulos/Cobros/) — Gestión de pagos y comisiones
- [Inventario](/modulos/Inventario/) — Información de productos vendidos

---

## ❓ Preguntas frecuentes

??? question "¿Cuándo una factura aparece como Procesada en el listado de facturas con retención?"
    Cuando su comprobante de retención está en el Libro de Compras, importado desde JSON o capturado a mano. Si no tiene comprobante aparece como **Pendiente**; las facturas sin retención no llevan estado.

??? question "¿Por qué no salen los eventos de retorno?"
    Solo se listan con **Todos los estados**. Al elegir un estado concreto se muestran únicamente los documentos en ese estado.

??? question "¿Qué significa Error al transmitir?"
    Es el documento cuya transmisión a Hacienda falló. Es el mismo estado que se ve en la pantalla de Ventas.

??? question "¿Qué pasa con una factura que ya tenía anotado un número de comprobante?"
    Se muestra con ese número y cuenta como **Procesada**.


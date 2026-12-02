---
description: Resumen de categorías de reportes de proveedores incluídos en ContaPortable.
---

# **Reportes de proveedores**

Esta página reúne el detalle de los reportes incluidos en la categoría de proveedores en el sistema **ContaPortable**, enfocados en el control de movimientos y saldos con cada proveedor.

<!-- Se agrega el código mermaid para diagramar las subcategorías de proveedores -->
!!! tip "Diagrama de las subcategorías contenidas en **Reportes de proveedores**"
    ``` mermaid
    graph TD
      A[Reportes de proveedores]:::root

      subgraph "Subcategorías"
        B[1. Movimientos y saldos]
      end

      A --> B

    click B "#1-movimientos-y-saldos" "Ir a movimientos y saldos"
    ```
---

## 📋 **1. Movimientos y saldos**

<!-- Se agrega el código mermaid para diagramar el listado de reportes dentro de la subcategoría de movimientos y saldos -->
!!! tip "Diagrama de los reportes contenidos en la subcategoría **Movimientos y saldos**"
    ``` mermaid
    graph LR
      A[Movimientos y saldos]:::root

      subgraph "Listado de reportes:"
        B[1.1 Movimientos por proveedor - PROV11]
        C[1.2 Saldos por proveedor - PROV12]
      end

      A --> B
      A --> C

    click B "#11-movimientos-por-proveedor-prov11" "Ir al reporte de movimientos por proveedor"
    click C "#12-saldos-por-proveedor-prov12" "Ir al reporte de saldos por proveedor"
    ```
---

### **1.1 Movimientos por proveedor (PROV11)**

!!! info "Descripción del reporte"
    Este reporte muestra el movimiento registrado con cada proveedor —órdenes de compra, órdenes de gasto y quedans—, útil para revisar el detalle de lo comprado y lo pagado en un período.

    <!-- filtros del reporte -->
    Se puede consultar por rango de fechas, proveedor, tipo de movimiento y estatus de documento para afinar la revisión del período.

    Es posible exportarlo a formato Excel. En la fila **Subtotales** de cada proveedor, la columna **Saldo acumulado** muestra el saldo final, igual que en el PDF.

Vista previa del reporte: presenta el movimiento consolidado con cada proveedor, con detalle de compras, gastos y saldos asociados.

![Reporte PROV11 - Movimientos por proveedor](../../assets/reportes/proveedores/PROV11_ISSUE.png){ align=center }

![Excel de Movimientos por proveedor con el saldo final en la fila de subtotales](../../assets/reportes/proveedores/PROV11_excel_saldo_final.png){ align=center }

---

### **1.2 Saldos por proveedor (PROV12)**

!!! info "Descripción del reporte"
    Este reporte muestra los saldos pendientes de pago con cada proveedor a la fecha consultada.

    <!-- filtros del reporte -->
    Se puede consultar por fecha y proveedor para revisar el saldo pendiente de pago y la antigüedad de cada documento.

    Es posible exportarlo a formato Excel, incluyendo las fechas de cada documento y los totales por proveedor.

Vista previa del reporte: muestra el saldo vigente por proveedor, ordenado por antigüedad y monto pendiente.


---

## 🔗 **Módulos relacionados**

- [Gestión de Cuentas por Pagar (CXP)](../../modulos/compras/gestion_cuentas_por_pagar.md) — para registrar y consultar los abonos hechos a un proveedor.
- [Registro de Órdenes de Compra (OC) y Ajuste (OA)](../../modulos/compras/registro_ordenes_compra.md) — origen de los movimientos de compra de inventario.
- [Registro de Órdenes de Gasto (OG)](../../modulos/compras/registro_ordenes_gasto.md) — origen de los movimientos de gasto.
- [Reportes de clientes](clientes.md) — la contraparte de esta categoría del lado de facturación.
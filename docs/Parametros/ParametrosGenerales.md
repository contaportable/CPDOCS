<!---
description: Parametros en facturacion para activar funciones
---
-->
# Parámetros Generales en contaportable

## ⚙️ Configuración

!!! example "Listado de parámetros generales"
    ??? note "GRIDCNCTASICOS"
        | Campo | Detalle |
        | ----- | ------- |
        | **Valor Default** | `SI` |
        | **Valores posibles** | `SI` / `NO` |

        **Descripción:** Para instalaciones en SO Windows 7 y Windows 8 en los cuales algunos iconos recientes no son compatibles, al abrir los formularios de cuentas contables y clientes, se puede establecer el valor del parámetro en **NO** y se visualizarán iconos genéricos, permitiendo abrir los formularios sin problemas.

        **GRIDCNCTASICOS="SI" por default**

        **GRIDCNCTASICOS="NO" mostrara iconos genericos**

    ??? note "ACTIVATEMODLPRECIOS2INVFACT"
        | Campo | Detalle |
        | ----- | ------- |
        | **Valor Default** | `NO` |
        | **Valores posibles** | `SI` / `NO` |
        | **Appset** | INVFACT / INVFACT2 |

        **Descripción:** Determina si se habilita el módulo de **lista de precios** en los appset INVFACT e INVFACT2. Al activarlo (`SI`), la lista de precios queda disponible como opción configurable dentro de inventario.

    ??? note "Cheques configurables del reporte PRO11 (auxiliar de proyectos)"
        | Campo | Detalle |
        | ----- | ------- |
        | **Valor Default** | Desactivados |
        | **Appset** | Todos |

        **Descripción:** El reporte auxiliar de proyectos (PRO11) incorpora dos cheques (casillas) de configuración que el usuario puede activar según lo necesite. Aparecen desactivados por defecto.

    ??? note "Incluir cotizaciones en el historial de movimientos de inventario"
        **Descripción:** Cheque disponible en la pestaña "Historial" de la [Ficha de Inventario](../modulos/inventario/FichaInventario.md#4-pestana-historial) para incluir o no las cotizaciones dentro del listado de movimientos del producto.

    ??? note "Parámetros de inventario en Herramientas"
        Estos parámetros están en la pestaña **Herramientas**, sección **Inventario**.

        | Opción | Qué hace |
        | ------ | -------- |
        | **Incluir cotizaciones en movimientos de inventario** | Indica si las cotizaciones aparecen en los movimientos de inventario. El valor actual se muestra como **SI** o **NO**. |
        | **Respetar costo en OA kits y devoluciones sobre compra** | Indica si se respeta el costo en las órdenes de ajuste de kits y en las devoluciones sobre compra. El valor actual se muestra como **SI** o **NO**. |
        | **Método de costeo de inventario** | Elige la función con la que se calcula el costo de los productos. Al cambiarlo, el sistema pide confirmación. El nuevo método afecta el costeo de todo el inventario en el siguiente recálculo. |

    ??? note "Incluir aguinaldo y Quincena 25 proporcionales"
        **Descripción:** Cheque que determina si el cálculo de aguinaldo y de la [Quincena 25](../modulos/planillas/planillas_Q25.md) se realiza de forma proporcional.

    ??? note "Configuración de tablas de retención de renta (ContaPortable Pro)"
        | Campo | Detalle |
        | ----- | ------- |
        | **Appset** | INVFACT2 (ContaPortable Pro) |

        **Descripción:** En la versión ContaPortable Pro es posible configurar las **tablas de retención de renta** utilizadas para el cálculo de los reportes relacionados, en vez de depender únicamente de los valores generales del sistema.

    ??? note "DEP_VALIDAR_SALDO_CXC"
        | Campo | Detalle |
        | ----- | ------- |
        | **Valor Default** | `SI` |
        | **Valores posibles** | `SI` / `NO` |

        **Descripción:** Controla qué pasa cuando un abono o un cargo supera el saldo disponible de su documento. Aplica a los **depósitos bancarios** y a las validaciones de **CXC** (cuentas por cobrar), incluidos los avisos de documento que ya está saldado en otros depósitos.

        - **SI:** no se permite el sobreabono. El abono se ajusta al saldo disponible y, al guardar el depósito, el sistema no lo deja guardar y lista los documentos excedidos.
        - **NO:** se pide confirmación. Si el usuario acepta, el sobreabono se registra y la autorización queda en la bitácora.

        Vea el comportamiento de los depósitos en [Depósitos bancarios](../modulos/bancos/depositos_documentos_multiples.md).

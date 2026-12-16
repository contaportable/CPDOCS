# Facturación: correlativos centralizados y por establecimiento

Ahora puede elegir cómo se numeran los documentos: por punto de venta, por establecimiento o con una numeración centralizada para toda la empresa, según lo que define Hacienda en la Normativa 2.0.

---

## 📌 Introducción

!!! abstract "Tres tipos de numeración"
    | Tipo | Cómo numera |
    |------|-------------|
    | **Punto de venta** | Cada punto de venta lleva su propio consecutivo (como funcionaba antes). |
    | **Establecimiento** | Un consecutivo por establecimiento; los puntos de venta del mismo establecimiento lo comparten. |
    | **Centralizado** | Una sola numeración para toda la empresa; todos los puntos de venta y establecimientos continúan el mismo consecutivo. |

!!! note "Solo para correlativos nuevos"
    El tipo elegido se aplica a los correlativos nuevos (cambio de año, de punto de venta o de establecimiento, e **Insertar**). Los correlativos existentes conservan su tipo.

---

## ⚙️ Configuración

!!! example "Elegir el tipo de numeración"
    1. En Facturación, abra **Correlativos** y seleccione **Configuración general**.
    2. En **Tipo de correlativo para los correlativos nuevos** elija el tipo y presione **Guardar**.
    3. El sistema avisa que los correlativos nuevos se crearán con el tipo elegido.

    ![Configuración general de correlativos con los tres tipos de numeración](../../assets/Facturacion/correlativos_por_establecimiento/config_001.png){ .align=center }

    ![Aviso de configuración guardada con el tipo Centralizado](../../assets/Facturacion/correlativos_por_establecimiento/config_002.png){ .align=center }

!!! warning "Cierre la facturación mientras se crean los correlativos"
    Al guardar, el sistema crea los correlativos de todos los documentos con una sola confirmación y le avisa que debe cerrar la facturación mientras tanto.

---

## 🚀 Implementación

!!! info "Cambio de establecimiento o de punto de venta"
    Si cambia el establecimiento, el sistema detecta que faltan correlativos, los lista y pide una sola confirmación para crearlos para todos los documentos.

    ![Aviso de cambio de establecimiento](../../assets/Facturacion/correlativos_por_establecimiento/paso_01.png){ .align=center }

    ![Autorización para crear los nuevos correlativos](../../assets/Facturacion/correlativos_por_establecimiento/paso_02.png){ .align=center }

!!! info "Cada correlativo muestra su tipo"
    En la lista de correlativos la columna **Tipo** y el campo **Tipo Correlativo** indican cómo se numera. Puede indicar el **Último Generado** para continuar el mismo consecutivo.

    ![Lista de correlativos con la columna Tipo](../../assets/Facturacion/correlativos_por_establecimiento/config_003.png){ .align=center }

??? note "Casos y detalles"
    - Con numeración centralizada el número de control conserva el punto de venta, pero el consecutivo es compartido: una factura con el punto de venta P050 sale con el 2303, la siguiente con P051 sale con el 2304 y al volver a P050 sale con el 2305.
    - Al crear un establecimiento nuevo, su correlativo se crea con el tipo vigente.
    - Los eventos de retorno y de operaciones especiales no aparecen en la lista porque no generan número de control.
    - Si varios usuarios facturan a la vez, el sistema evita que se repita un número.

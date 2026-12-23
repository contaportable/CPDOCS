# Documentación - Planilla Quincena 25

!!! tip " **Planillas - Quincena 25**"
    ``` mermaid
    graph TD
      A[Índice de contenidos]:::root

      subgraph "Subcategorías"
        B[1. Menú Principal de Planilla Q25]
        C[2. Botones y Acciones]
        D[3. Reporte de Planilla Q25]
      end

      A --> B
      A --> C
      A --> D

    click B "#1-menu-principal-de-planilla-q25" "Ir a Menú Principal de Planilla Q25"
    click C "#2-botones-y-acciones" "Ir a Botones y Acciones"
    click D "#3-reporte-de-planilla-q25" "Ir a Reporte de Planilla Q25"
    ```
---

## 🖥️ 1. Menú Principal de Planilla Q25

!!! abstract "Menú Principal de Planilla Q25"

    La pantalla principal del módulo de Planilla Quincena 25 (Q25) permite gestionar los empleados y calcular la planilla correspondiente a la segunda quincena del mes.

    Si solo va a pagar la Quincena 25, no hace falta llenar la pestaña Planilla: vea [Planilla solo de vacaciones, aguinaldo o Quincena 25](planillas.md#6-vacaciones-y-aguinaldo) en la documentación del módulo de planillas.

    ![Menú Principal de Planilla Q25](../../assets/Planillas/PLNQ25-Main-page.png){ .align=center }

---

## 🔘 2. Botones y Acciones

!!! abstract "Botones y Acciones"

    El módulo cuenta con varios botones y acciones para gestionar la planilla:

    *   **+ Agregar Empleado**: Permite añadir un nuevo empleado a la planilla.
    *   **- Eliminar Empleado**: Elimina el empleado seleccionado de la planilla.
    *   **Eliminar todo** <span class="estado estado-nuevo" data-hasta="2027-01-31">Nuevo</span>: Vacía de una sola vez la pestaña Quincena 25. Antes de borrar, pide confirmación; la respuesta por defecto es **No**. Solo se eliminan los registros de la Quincena 25; la planilla, las vacaciones y el aguinaldo no cambian. Vea también la sección *Eliminar todos los registros de una pestaña* de la [documentación del módulo de planillas](planillas.md).
    *   **Incluir primer día para cálculo proporcional**: Un cheque que al ser marcado, incluye el primer día del período para realizar un cálculo proporcional del salario del empleado.
    *   **Calcular quincena 25**: Realiza el cálculo de la planilla para todos los empleados listados.
    *   **Imprimir Quincena 25**: Genera el reporte de la planilla Q25, el cual puede ser impreso.

---

## 🧾 3. Reporte de Planilla Q25

!!! abstract "Reporte de Planilla Q25"

    Al hacer clic en **Imprimir Quincena 25**, el sistema genera un reporte detallado de la planilla, mostrando los montos calculados para cada empleado.

    ![Reporte de Planilla Q25](../../assets/Planillas/PLNQ25-Report.png){ .align=center }

---

## 🔄 4. Recálculo de Valor Cal al cambiar las fechas <span class="estado estado-actualizado" data-hasta="2027-03-23">Actualizado</span>

!!! note "Valor Cal se recalcula solo"
    Al cambiar **Fecha 1** o **Fecha 2** de un empleado y salir de la celda, **Valor Cal** se recalcula solo; antes había que desmarcar y volver a marcar **Incluir primer día**. El cálculo es el mismo de antes: por ejemplo, $450.00 del 15/01/2026 al 16/12/2026 con el primer día incluido da 207.12.

    - Si solo pasa por la fecha sin cambiarla, se respeta el Valor Cal escrito a mano.
    - Si falta una de las dos fechas, Valor Cal no cambia.
    - El **Resumen por concepto** de Datos Generales y el contador de la pestaña **Quincena 25** se actualizan con el nuevo monto.

---

## ❓ Preguntas frecuentes

??? question "¿Por qué no cambió Valor Cal al pasar por la fecha?"
    Solo se recalcula si la fecha cambió. Si únicamente entra y sale de la celda, se conserva el Valor Cal que haya escrito a mano.

??? question "¿Qué pasa si un empleado no tiene Fecha 1 o Fecha 2?"
    Valor Cal no cambia hasta que estén las dos fechas.

??? question "¿Cambió la forma de calcular la Quincena 25?"
    No. Es el mismo cálculo; solo se ejecuta automáticamente al cambiar una fecha.

---

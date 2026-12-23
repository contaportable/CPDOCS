<!---
description: Documentación de la funcionalidad de importación de archivos JSON (DTE) en el módulo de Órdenes de Gasto, incluyendo asignación automática de cuenta de gasto, extensión de decimales, validación anti-duplicado y uso del documento de la firma electrónica cuando el JSON está incompleto.
--->

# Importación de JSON en Órdenes de Gasto

 En las ordenes de Gasto, se incorpora la capacidad de importar archivos JSON de Documentos Tributarios Electrónicos (DTE) directamente desde el formulario, vinculando automáticamente la información fiscal del proveedor al detalle de la orden.

---

## 📌 Introducción

!!! abstract "Importación de JSON en Órdenes de Gasto"
    Esta funcionalidad permite cargar un DTE en formato JSON directamente desde la Orden de Gasto (OG), evitando el flujo alternativo de importación desde el libro de compras que no vinculaba el documento a la orden. Al importar, el sistema asigna automáticamente la cuenta de gasto configurada en la ficha del contribuyente y aplica la precisión de 6 decimales para mantener la exactitud en los cálculos.

---

## 🎯 Objetivo

!!! info "Propósito"
    - Permitir la carga de JSON (DTE) directamente desde la Orden de Gasto, vinculando el documento al registro de la orden.
    - Asignar automáticamente la cuenta de gasto configurada en la ficha del contribuyente a todas las líneas del detalle.
    - Evitar la duplicidad de documentos en el libro de compras mediante validación al momento de importar.
    - Extender la precisión de decimales en OG a 6 cifras para eliminar descuadres al operar sobre los ítems.

---

## ✨ Solución Implementada

!!! abstract "Descripción de la solución"
    Se implementaron tres mejoras en el módulo de Órdenes de Gasto y una validación transversal que aplica también a Órdenes de Compra.

    ### 🗂️ Carga de JSON en Orden de Gasto

    !!! note "Importación de DTE desde la OG"
        Se agrega el botón de importación de JSON directamente en la interfaz de la Orden de Gasto, con el mismo comportamiento ya existente en Órdenes de Compra. El sistema procesa el archivo JSON del DTE y carga la información del proveedor, los ítems y los montos (incluyendo retención e IVA percepción cuando aplica).

        ![Import DTE CFE con retención y percepción — vista comparativa](../../assets/Compras/importJsonOG/test_import_01.png){ align=center }

        ![Vista adicional del proceso de importación CFE](../../assets/Compras/importJsonOG/test_import_03.png){ align=center }

    ### 💰 Cuenta de gasto desde ficha del contribuyente

    !!! note "Asignación automática de cuenta contable"
        Al importar el JSON, el sistema consulta la cuenta de gasto configurada en la ficha del contribuyente (proveedor) y la asigna automáticamente a todas las líneas del detalle de la Orden de Gasto. Esto elimina la necesidad de asignar la cuenta manualmente para cada ítem.

### 🛡️ Validación anti-duplicado al importar

!!! note "Detección de DTE ya importado"
    Se agrega una validación en el proceso de importación que detecta si el DTE que se intenta cargar ya fue importado previamente en otra Orden de Gasto u Orden de Compra. El sistema muestra un mensaje de alerta informando al usuario de la duplicidad antes de permitir el guardado.

    ![Alerta de DTE ya registrado al importar un CCF, con la orden y el período donde ya se declaró](../../assets/Compras/importJsonOG/bloqueo_activo_duplicado_02.png){ .align=center }

### ✍️ JSON incompleto: se usa el documento aceptado por Hacienda <span class="estado estado-actualizado" data-hasta="2027-03-23">Actualizado</span>

!!! note "Documento de la firma electrónica"
    Al importar, la Orden de Gasto (y también la Orden de Compra) usa el documento aceptado por Hacienda que viene en la firma electrónica del mismo archivo, aunque al JSON le falten datos en el resumen o en el detalle. Así se evitan errores por campos que el emisor omitió.

    Si la firma no se puede usar, el sistema importa con los datos del archivo y avisa el motivo: el archivo no trae firma electrónica, la firma está dañada o es de otro documento, o el componente que la lee no está instalado en el equipo.

### ⛽ FOVIAL y COTRANS en órdenes de combustible

!!! note "El total de la orden cuadra con el DTE"
    Los DTE de combustible traen, además del neto y el IVA, los tributos **FOVIAL** y **COTRANS**. Al importar un Comprobante de Crédito Fiscal, el sistema los registra en los campos **FOVIAL** y **COTRANS** de la Orden de Gasto (en la parte inferior de la pantalla, junto a los totales) y los suma al total de la orden:

    **Total = Neto + IVA + FOVIAL + COTRANS ± retención o percepción de IVA − retención de renta**

    Antes estos tributos se omitían y la orden quedaba descuadrada frente al total del DTE (por ejemplo, por $2.94). Los campos pueden editarse manualmente y se validan contra el monto máximo permitido, igual que los demás montos de la orden.

!!! info "Cantidad con hasta 6 decimales"
    La **cantidad** de cada línea del detalle conserva hasta **6 decimales**, para que cantidades como 9.7859 galones no se redondeen a 2 decimales y el total cuadre con el DTE.

!!! warning "Avisos al importar"
    Después de importar, el sistema muestra un aviso cuando:

    - El total del DTE es menor que el neto más el IVA.
    - El FOVIAL y COTRANS calculados no coinciden con los tributos que trae el DTE.
    - El DTE trae otros tributos distintos de FOVIAL, COTRANS e IVA: no se incluyen en la orden y el aviso indica sus códigos.

    En estos casos, revise los montos antes de guardar.

### 🧾 Sujeto Excluido importado en una Orden de Gasto

!!! note "Sin duplicados en el F07 de compras ni en el Libro de Compras"
    Cuando se importa en una Orden de Gasto una Factura de Sujeto Excluido (FSE, DTE 14), ese documento ya no se carga en el anexo **F07 Compras** con **Cargar DTE's generados**, ni se repite en el **Libro de Compras** si el mismo documento también existe en facturación. En el libro queda una sola fila, la de la factura, clasificada como **No sujetos del IVA**.

    Un FSE que solo existe como orden de gasto no se carga en el F07 ni se lleva automáticamente al anexo F14; en ese caso agréguelo manualmente en el F14. Las Notas de Débito, los CCF y las Notas de Crédito siguen cargándose igual que antes.

    Más detalle en [Anexos F07 - Generales](../Informes_anexos/F07/anexos_f07.md) y [Anexo F14](../Informes_anexos/F14/anexos_f14.md).

!!! note "Se conserva el tipo de documento del proveedor"
    Al importar el JSON de un Sujeto Excluido, por ejemplo en una orden de **Honorarios**, el proveedor conserva el tipo de documento que trae el DTE: un proveedor con **DUI** ya no queda cambiado a **NIT**, y se le puede volver a emitir una factura de Sujeto Excluido sin error.

### 🛫 Factura de Exportación (FEXE) <span class="estado estado-nuevo" data-hasta="2027-01-31">Nuevo</span>

!!! note "Importar FEXE en Órdenes de Gasto"
    La Orden de Gasto puede importar el JSON de una Factura de Exportación (FEXE, DTE 11), también en **Servicios Básicos**. Antes el sistema mostraba el aviso de que ese tipo de documento no se podía incluir.

    ![Aviso antes del cambio: el tipo de DTE FEXE no se puede incluir en la orden](../../assets/Compras/importJsonOG/bloqueo_activo_fexe_01.png){ .align=center }

    - La orden queda clasificada como **compra de exportación**, sin crédito fiscal ni retenciones.
    - El detalle toma la cantidad y el precio de la propia factura de exportación, y el total sale del **total a pagar** del JSON.
    - La clasificación se conserva al pasar por el panel de IVA.
    - Volver a importar el mismo JSON en el mismo período avisa de duplicado.

---

## ⚙️ Configuración Requerida

!!! note "Requisitos previos"
    | Requisito | Descripción |
    | --------- | ----------- |
    | **Cuenta de gasto en contribuyente** | Configurar la cuenta contable de gasto en la ficha del proveedor dentro de la tabla de contribuyentes. El sistema la asignará automáticamente al importar el JSON. |
    | **Archivo JSON del DTE** | El archivo debe corresponder a un DTE válido emitido por el proveedor (formato JSON estándar del Ministerio de Hacienda). |
    | **Tipo de DTE soportado** | Factura (01), Comprobante de Crédito Fiscal (CCF, 03) con retención e IVA percepción, Factura de Sujeto Excluido (14) y Factura de Exportación (11). |

---

## 🔄 Flujo Funcional

!!! example "Flujo de importación de JSON en Órdenes de Gasto"

    === "1️⃣ Importar DTE en OG"
        1. Abrir o crear una Orden de Gasto.
        2. Seleccionar la opción de importar JSON/DTE desde la interfaz de la OG.
        3. Seleccionar el archivo JSON del DTE proporcionado por el proveedor.
        4. El sistema valida si el DTE ya fue importado en otra OG u OC.
        5. Si existe duplicado: el sistema muestra una alerta informando el documento existente.
        6. Si no existe duplicado: el sistema carga los datos del DTE — proveedor, ítems, montos, retenciones.
        7. La cuenta de gasto del proveedor se asigna automáticamente a cada línea del detalle.
        8. Revisar y confirmar los datos importados.
        9. Guardar la Orden de Gasto.

    === "2️⃣ Validación de duplicidad"
        1. El sistema verifica el número de control o código de generación del DTE.
        2. Si el DTE ya existe en otra OG: alerta visible antes del guardado.
        3. Si el DTE ya existe en una OC: alerta también visible.
        4. El usuario puede decidir continuar o cancelar la importación.

---

## ❓ Preguntas frecuentes

??? question "¿Qué pasa si al JSON le faltan datos?"
    Se usa el documento aceptado por Hacienda que viene en la firma electrónica del mismo archivo. Si así tampoco está completo, aparece el aviso **JSON incompleto** con los campos faltantes y el motivo, y el documento no se importa: pida al proveedor un JSON corregido.

??? question "¿Por qué aparece el aviso Firma electrónica al importar?"
    El archivo trae todos los datos, pero su firma no se pudo usar (no trae firma, está dañada o es de otro documento). Se importa con los datos del archivo; conviene revisar el documento antes de guardar.

??? question "¿Al importar un Sujeto Excluido cambia el tipo de documento del proveedor?"
    No. Se conserva el tipo de documento que trae el DTE; un proveedor con **DUI** sigue con **DUI**.

---

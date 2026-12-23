---
description: Documentos relacionados del Comprobante de Retención en el Libro de Compras.
---

# Libro de Compras — Documentos relacionados del Comprobante de Retención <span class="estado estado-nuevo" data-hasta="2027-03-23">Nuevo</span>

## 📌 Introducción

!!! abstract "Documentos relacionados del Comprobante de Retención"
    Al importar el JSON de un **Comprobante de Retención** en el Libro de Compras, ContaPortable guarda todos los documentos que el comprobante relaciona y los muestra en la misma ventana. Así sabe qué facturas ya tienen su comprobante.

---

## ⚙️ Configuración

!!! note "Sin configuración adicional"
    No hay que activar nada. El botón **Ver docs. relacionados** aparece solo en los comprobantes en los que a su empresa le retuvieron el IVA (su empresa es la receptora del comprobante).

---

## 🚀 Implementación

!!! example "Importar el comprobante y ver sus documentos"
    1. Abra **Contabilidad ▸ Libro Compras** y elija el periodo.
    2. Con **Nuevo** o **Abrir**, use **Importar JSON** y seleccione el archivo del Comprobante de Retención.
    3. Junto a **C. Retencion** aparece **Ver docs. relacionados (N)**, donde N es la cantidad de documentos.

    ![Ventana del comprobante con el botón Ver docs. relacionados](../../assets/contabilidad/libro_compras_docs_relacionados/paso_01.png){ align=center }

!!! info "Lista de documentos relacionados"
    Al hacer clic en el botón se despliega la lista con **Tipo**, **Numero / Codigo de generacion**, **Fecha**, **Monto sujeto**, **IVA retenido** y **Total**. La casilla **Sistema** queda marcada en los documentos que se encontraron entre sus facturas.

    ![Lista de documentos relacionados desplegada debajo del comprobante](../../assets/contabilidad/libro_compras_docs_relacionados/paso_02.png){ align=center }

??? note "Comprobantes capturados a mano"
    En un comprobante sin JSON puede usar **Agregar** y **Eliminar**. **Agregar** pregunta si la factura fue emitida desde el sistema: con **Sí** la elige de la lista de facturas; con **No** agrega una línea para una factura externa o de papel. Los cambios se guardan con **Guardar**.

!!! tip "Relación con los reportes"
    Las facturas enlazadas con su comprobante aparecen como **Procesadas** en el listado de facturas con retención de los [reportes de clientes](../../Reports/categorias/clientes.md).

---

## ❓ Preguntas frecuentes

??? question "¿Por qué no veo el botón Ver docs. relacionados?"
    Solo aparece en los comprobantes en los que a su empresa le retuvieron el IVA (su empresa es la receptora). Si su empresa emitió el comprobante, el botón no se muestra.

??? question "¿Puedo agregar o quitar documentos de la lista?"
    Sí, en los comprobantes capturados a mano. En los importados desde JSON, **Agregar** y **Eliminar** quedan inhabilitados y la lista no se puede editar.

??? question "¿Qué pasa si elimino el JSON del comprobante?"
    Los documentos relacionados se conservan y pasan a ser editables, como en un comprobante capturado a mano.

??? question "¿Qué pasa si una factura ya estaba relacionada con otro comprobante?"
    Se conserva la relación anterior y el sistema avisa: «Estas facturas ya estaban relacionadas con otro documento y se conservaron».

??? question "¿Qué pasa si vuelvo a importar el JSON o borro la compra?"
    Al volver a importar, la lista anterior se reemplaza (no se duplica). Al borrar la compra se borran sus documentos relacionados y las facturas vuelven a quedar sin comprobante.

---

<!--- description: Documentación del modulo de anexos F07 ----->

# Anexos F07 - Generales <!-- Subtítulo de nivel 1 -->

## 📚 USO GENERAL

!!! Tip "Permite Generar los CSV de los distintos anexos correspondientes al informe F07 (Clasificarlos en proceso, presentados y eliminados), también permite generar los libros de IVA en base a los anexos y contabilizarlos"
    - Ingresar comprobantes al anexos manualmente
    - Importar Dte al anexo
    - Cargar Dte´s emitidos desde contaportable
    ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/anexosF07ScreenPrincipal.png){.align=center}
    ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/anexosF07.png){.align=center}

---

## ⚙️ Parámetros / Configuraciones

!!! Note "VALIDATEISRFIELDSANEXOS"

    En base al [Requerimiento en el Issues#109](https://github.com/YECAPP/CP2025/issues/109)
    Se ha creado el parámetro VALIDATEISRFIELDSANEXOS Para permitir guardar anexos sin configurar los campos de ISR 
    ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/parametro_VALIDATEISRFIELDSANEXOS.png){.align=center}
    
    **Valor default: SI**

    - Si esta activo (valor en SI) valida los campos de ISR para que sean necesarios llenarlos (de lo contrario no permite guardar)
    - Al desactivarse (valor en NO) permitirá guardar el anexo sin necesidad de configurar los campos de ISR, permitiendo exportar a excel
    - Los anexos vinculados a este parámetro son: **Compras, Ventas Contribuyentes, ventas Consumidor Final, Casilla #66**
    
    !!! example "Ejemplo con el valor default del parametro (activo), lo que impide guardar sin configurar los campos de ISR"
        ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/parametro_VALIDATEISRFIELDSANEXOS2.png){.align=center}
    
    !!! example "Ejemplo al desactivar el parametro, permitiendo guardar el anexo sin configurar los campos ISR (útil para guardar temporalmente, o para generar a excel y configurarlos los campos del ISR posteriormente)" 
        ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/parametro_VALIDATEISRFIELDSANEXOS3.png){.align=center}

    !!! Tip "Configuración contable"
        ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/ConfigContable.png){.align=center}    

        ??? Tip "Definir cuantas contables de ventas"
            ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/ConfigContableVentas.png){.align=center}

        ??? Tip "Definir cuantas contables de compras"
            ![parametro "VALIDATEISRFIELDSANEXOS"](../../../assets/Informes_anexos/F07/ConfigContableCompras.png){.align=center}
---

## 🛒 Anexo de compras: sujetos excluidos en órdenes de gasto

!!! note "Sin duplicados con «Cargar DTE's generados»"
    Una Factura de Sujeto Excluido (FSE, DTE 14) importada en una **Orden de Gasto** ya no se carga en el anexo **F07 Compras** al usar **Cargar DTE's generados**, porque el mismo documento ya se toma de facturación y quedaba repetido. Las Notas de Débito, los CCF y las Notas de Crédito de las órdenes de gasto se siguen cargando igual.

    Un FSE que solo existe como orden de gasto no se carga en el F07 ni se lleva automáticamente al F14; el usuario lo agrega manualmente en el [Anexo F14](../F14/anexos_f14.md). Ver también [Importar Json del DTE en OG](../../compras/importJsonOG.md).
---

## 🧾 Validación de campos ISR y creación automática de proveedores

!!! note "Nuevas opciones en el anexo de compras"
    - **Habilitar creación de proveedores automáticamente:** activa por defecto. Si la desactiva, el anexo no crea proveedores nuevos al cargar documentos.
    ![Casillas de creación automática de proveedores y validación ISR en el anexo de compras](../../../assets/Informes_anexos/F07/issues/f07_01_checkboxes_proveedores_isr.png){.align=center}
    - **Validar configuración de campos ISR al generar CSV:** si está marcada, el sistema no permite generar el CSV cuando los campos ISR de una línea están vacíos o no cumplen el manual del F07.
    ![Aviso de campos ISR vacíos al generar CSV](../../../assets/Informes_anexos/F07/issues/f07_09_aviso_campos_vacios_csv.png){.align=center}

!!! tip "Nombre y apellido al crear la ficha del NIT"
    Al crear la ficha de una persona natural desde el anexo, el sistema detecta si el nombre corresponde a una persona y lo separa en **Nombre** y **Apellido**. Si detecta una empresa, deja el nombre completo en la fila de **Nombre**. Además, asigna el tamaño de contribuyente por defecto.

!!! note "Validar configuración de ISR en la ficha del NIT y del contribuyente"
    En la ficha de personas naturales (NIT) y en la de contribuyentes existe la opción **Validar configuración de campos ISR**. Al activarla, el sistema revisa la configuración de ISR antes de heredarla al anexo con **Cargar DTE** o **Importar JSON**, para evitar que una configuración errónea pase al anexo.

    ![Opción "Validar configuración de campos ISR" en la ficha NIT](../../../assets/Informes_anexos/F07/issues/f07_03_ficha_nit_validar_isr.png){.align=center}
    ![Aviso con la configuración recomendada en la ficha NIT](../../../assets/Informes_anexos/F07/issues/f07_04_aviso_nit_configuracion.png){.align=center}
    ![Opción "Validar configuración de campos ISR" en la ficha de contribuyentes](../../../assets/Informes_anexos/F07/issues/f07_05_ficha_contribuyente_validar_isr.png){.align=center}
    ![Aviso con la configuración recomendada en la ficha de contribuyentes](../../../assets/Informes_anexos/F07/issues/f07_06_aviso_contribuyente_configuracion.png){.align=center}

    Si la configuración de ISR no es válida, el sistema muestra este aviso:

    ![Aviso de configuración de campos ISR no válida](../../../assets/Informes_anexos/F07/issues/f07_07_aviso_configuracion_isr_invalida.png){.align=center}

!!! example "Validación de la matriz de combinaciones ISR (manual F07)"
    Las combinaciones de **Tipo de operación**, **Clasificación**, **Sector** y **Tipo de costo/gasto** se validan con la matriz del manual del F07 también en el anexo de **Sujeto Excluido (casilla 66)**, no solo en compras. Si una línea incumple la matriz, el sistema muestra el aviso con la línea afectada y una configuración recomendada.

    ![Aviso de validación de renta F07 con configuración recomendada](../../../assets/Informes_anexos/F07/issues/f07_10_aviso_configuracion_recomendada.png){.align=center}

    - **Sí:** aplica la configuración recomendada a las líneas y actualiza la ficha del proveedor.
    - **No:** no cambia nada; el usuario debe corregir la línea manualmente.

    ![Aviso al elegir "No"](../../../assets/Informes_anexos/F07/issues/f07_11_aviso_combinacion_no_permitida.png){.align=center}

!!! tip "Actualizar la ficha desde el anexo"
    Si el parámetro del formulario está activo, al corregir la configuración ISR de un proveedor en el anexo se puede actualizar la ficha y, en el mismo paso, la fila o filas de ese proveedor en el anexo.

---

## 🔗 Páginas relacionadas

- [Anexos F07 — Reportes](reportes.md)
- [Eventos de Retorno en los reportes](eventos_retorno_en_reportes.md)
- [Agrupar CSV de anexo de ventas a consumidor final](agrupacionAnexoConsumidorFinal.md)

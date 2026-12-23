# <img src="assets/ContaPortable/logo.png" alt="ContaPortable Logo" style="height: 36px;"> ContaPortable - Documentación Oficial

!!! info "Próximamente: ContaPortable365"
    ContaPortable365, la nueva edición del sistema, tendrá su propio sitio de documentación. Conozca más en [la hoja de anuncio](contaportable365/proximamente.md).

    [![Vista previa de ContaPortable365: Resumen de facturas](assets/ContaPortable365/proximamente/captura_01.png){ width="360" }](contaportable365/proximamente.md)

## 👋 Bienvenido

Esta documentación reúne guías prácticas para ayudarte a operar ContaPortable de forma más rápida, ordenada y consistente en tu trabajo diario.

Aquí encontrarás información organizada por módulos, procesos, parámetros y reportes para apoyar la operación contable y administrativa de tu empresa o despacho.

## 📚 ¿Qué encontrarás aquí?

- Guías por módulo: facturación, compras, inventario, planillas, contabilidad y más.
- Procedimientos paso a paso para tareas frecuentes.
- Configuraciones funcionales y parámetros de uso.
- Reportes y material de apoyo para la operación diaria.

## 🆕 Lo más nuevo

Estas son las guías que más cambiaron este mes. Cada una explica una tarea completa.

=== "🆕 Todo lo nuevo"

    <div class="grid cards" markdown>

    - :material-file-link-outline: **Libro de Compras: documentos relacionados** <span class="estado estado-nuevo" data-hasta="2027-03-23">Nuevo</span>

        ---

        Al importar un Comprobante de Retención se guardan y se muestran los documentos que relaciona.

        [Ir a la guía](modulos/contabilidad/libro_compras_docs_relacionados.md)

    - :material-file-percent-outline: **Listado de facturas con retención** <span class="estado estado-nuevo" data-hasta="2027-03-23">Nuevo</span>

        ---

        Vea qué facturas siguen sin comprobante de retención: nuevo filtro del comprobante y filtro por estado del DTE.

        [Ir a la guía](Reports/categorias/clientes.md#18-listado-de-facturas-con-retencion)

    - :material-numeric: **Correlativos centralizados y por establecimiento** <span class="estado estado-nuevo" data-hasta="2027-03-16">Nuevo</span>

        ---

        Elija entre numeración por punto de venta, por establecimiento o centralizada para toda la empresa.

        [Ir a correlativos](modulos/facturacion/correlativos_por_establecimiento.md)

    - :material-calendar-refresh-outline: **Correlativos: reinicio al cambiar de año** <span class="estado estado-actualizado" data-hasta="2027-03-16">Actualizado</span>

        ---

        Al cambiar de año los correlativos se crean solos y la primera factura vuelve a ser la número 1.

        [Ir a correlativos automáticos](modulos/facturacion/correlativosAutomaticos.md)

    - :material-file-search-outline: **Verificación de invalidaciones en Hacienda** <span class="estado estado-nuevo" data-hasta="2027-03-16">Nuevo</span>

        ---

        Al importar el JSON de DTE emitidos, el sistema consulta en segundo plano si hay documentos invalidados y muestra el avance en vivo.

        [Ir a la verificación](modulos/facturacion/verificacion_invalidaciones_hacienda.md)

    - :material-cash-register: **Depósitos bancarios** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Registre cobros con POS, busque documentos más rápido y revise los saldos al guardar.

        [Ir a depósitos](modulos/bancos/depositos_documentos_multiples.md)

    - :material-notebook-edit-outline: **Captura de partidas** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        En la partida única, al guardar la cuadrícula se queda en la línea donde trabajaba.

        [Ir a captura de partidas](modulos/contabilidad/captura_partida_contable.md)

    - :material-account-group-outline: **Planillas** <span class="estado estado-actualizado" data-hasta="2027-03-23">Actualizado</span>

        ---

        Resumen por concepto en Datos Generales, contadores en las pestañas y recálculo automático de la Quincena 25.

        [Ir a planillas](modulos/planillas/planillas.md)

    - :material-file-table-outline: **Planilla única** <span class="estado estado-nuevo" data-hasta="2026-12-31">Nuevo</span>

        ---

        Códigos de observación del 00 al 23, barra de totales y filas que el SPU rechazaría.

        [Ir a planilla única](modulos/planillas/planilla_unica_codigos.md)

    - :material-file-pdf-box: **DTE: eventos en PDF** <span class="estado estado-nuevo" data-hasta="2026-12-31">Nuevo</span>

        ---

        Los eventos de invalidación y de retorno se exportan en PDF junto con los DTE.

        [Ir a eventos de invalidación](modulos/dteNormativaV2/fase1.md)

    - :material-send-outline: **DTE: retransmisión por dirección** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Si Hacienda rechaza la dirección del receptor, el sistema la corrige y reintenta una vez.

        [Ir a la retransmisión](modulos/dteNormativaV2/fase3.md)

    - :material-water-outline: **ConAgua: lecturas** <span class="estado estado-nuevo" data-hasta="2026-12-31">Nuevo</span>

        ---

        La plantilla de lecturas se valida al cargarla y antes de convertir a facturas.

        [Ir a procesamiento de lecturas](modulos/cp365/ConAgua/conAgua_procesamientoLecturas.md)

    - :material-account-cash-outline: **ConAgua: cobros con AKI PAGO** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        El listado CXC avisa si el colector no cuadra con la antigüedad de saldos.

        [Ir a gestión de cobros](modulos/cp365/ConAgua/conAgua_gestionCobros.md)

    - :material-file-clock-outline: **Cuentas por pagar** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Al crear un quedan, el proveedor debe corresponder al nodo del árbol.

        [Ir a cuentas por pagar](modulos/compras/gestion_cuentas_por_pagar.md)

    - :material-account-arrow-left-outline: **Reportes de clientes** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Los CCF y las facturas en negativo restan de su documento original.

        [Ir a reportes de clientes](Reports/categorias/clientes.md)

    - :material-file-document-check-outline: **Libros de IVA: NRC** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Muestre el NRC en la columna de identificación de los libros de IVA.

        [Ir a libros de IVA](Reports/categorias/impuestos.md)

    - :material-cart-arrow-down: **Órdenes de compra** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Registre compras y devoluciones, e importe el detalle desde Excel o desde el JSON del DTE.

        [Ir a órdenes de compra](modulos/compras/registro_ordenes_compra.md)

    - :material-bank-check: **Reportes de bancos** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Auxiliar de bancos y estado de cuenta que cuadran entre sí.

        [Ir a reportes de bancos](Reports/categorias/bancos.md)

    - :material-cog-outline: **Parámetros de inventario** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Elija el método de costeo y sepa por qué dos empresas ven costos distintos.

        [Ir a parámetros](Parametros/Modulos/Inventario/ParametrosInventario.md)

    - :material-clipboard-arrow-up-outline: **Requisiciones y mermas** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Dé salida a materiales y pérdidas. Busque por código o código de barras y cambie el tipo de búsqueda con un clic.

        [Ir a requisiciones y mermas](modulos/inventario/requisiciones-mermas-y-perdidas.md)

    - :material-file-export-outline: **Anexo F14** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Cargue varios JSON de una vez y genere el archivo para declarar.

        [Ir al Anexo F14](modulos/Informes_anexos/F14/anexos_f14.md)

    - :material-update: **Actualizador** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Actualice, elija su canal y vuelva a la versión anterior si lo necesita.

        [Ir al actualizador](modulos/actualizador/actualizador_contaportable.md)

    - :material-file-document-edit-outline: **Órdenes de gasto y CXP** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Registre gastos, importe facturas de exportación desde el JSON y controle lo que debe pagar.

        [Ir a órdenes de gasto](modulos/compras/registro_ordenes_gasto.md)

    - :material-bank-transfer: **Traslado de fondos** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Mueva dinero entre cuentas bancarias en pocos pasos.

        [Ir al traslado de fondos](modulos/bancos/transferenciasBancarias.md)

    - :material-ship-wheel: **Gastos de importación** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Sume fletes y aranceles al costo real de sus productos.

        [Ir a gastos de importación](modulos/inventario/GastosImportacion.md)

    - :material-backup-restore: **Respaldos** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Guarde una copia completa de su sistema y restablézcala en cualquier computadora.

        [Ir a respaldos](modulos/respaldos/respaldos_contaportable.md)

    </div>

=== "📤 DTE, ventas y clientes"

    <div class="grid cards" markdown>

    - :material-file-percent-outline: **Listado de facturas con retención** <span class="estado estado-nuevo" data-hasta="2027-03-23">Nuevo</span>

        ---

        Vea qué facturas siguen sin comprobante de retención: nuevo filtro del comprobante y filtro por estado del DTE.

        [Ir a la guía](Reports/categorias/clientes.md#18-listado-de-facturas-con-retencion)

    - :material-numeric: **Correlativos centralizados y por establecimiento** <span class="estado estado-nuevo" data-hasta="2027-03-16">Nuevo</span>

        ---

        Elija entre numeración por punto de venta, por establecimiento o centralizada para toda la empresa.

        [Ir a correlativos](modulos/facturacion/correlativos_por_establecimiento.md)

    - :material-calendar-refresh-outline: **Correlativos: reinicio al cambiar de año** <span class="estado estado-actualizado" data-hasta="2027-03-16">Actualizado</span>

        ---

        Al cambiar de año los correlativos se crean solos y la primera factura vuelve a ser la número 1.

        [Ir a correlativos automáticos](modulos/facturacion/correlativosAutomaticos.md)

    - :material-file-search-outline: **Verificación de invalidaciones en Hacienda** <span class="estado estado-nuevo" data-hasta="2027-03-16">Nuevo</span>

        ---

        Al importar el JSON de DTE emitidos, el sistema consulta en segundo plano si hay documentos invalidados y muestra el avance en vivo.

        [Ir a la verificación](modulos/facturacion/verificacion_invalidaciones_hacienda.md)

    - :material-file-pdf-box: **DTE: eventos en PDF** <span class="estado estado-nuevo" data-hasta="2026-12-31">Nuevo</span>

        ---

        Los eventos de invalidación y de retorno se exportan en PDF junto con los DTE.

        [Ir a eventos de invalidación](modulos/dteNormativaV2/fase1.md)

    - :material-send-outline: **DTE: retransmisión por dirección** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Si Hacienda rechaza la dirección del receptor, el sistema la corrige y reintenta una vez.

        [Ir a la retransmisión](modulos/dteNormativaV2/fase3.md)

    - :material-account-arrow-left-outline: **Reportes de clientes** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Los CCF y las facturas en negativo restan de su documento original.

        [Ir a reportes de clientes](Reports/categorias/clientes.md)

    </div>

=== "🛒 Compras e inventario"

    <div class="grid cards" markdown>

    - :material-file-clock-outline: **Cuentas por pagar** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Al crear un quedan, el proveedor debe corresponder al nodo del árbol.

        [Ir a cuentas por pagar](modulos/compras/gestion_cuentas_por_pagar.md)

    - :material-cart-arrow-down: **Órdenes de compra** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Registre compras y devoluciones, e importe el detalle desde Excel o desde el JSON del DTE.

        [Ir a órdenes de compra](modulos/compras/registro_ordenes_compra.md)

    - :material-cog-outline: **Parámetros de inventario** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Elija el método de costeo y sepa por qué dos empresas ven costos distintos.

        [Ir a parámetros](Parametros/Modulos/Inventario/ParametrosInventario.md)

    - :material-clipboard-arrow-up-outline: **Requisiciones y mermas** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Dé salida a materiales y pérdidas. Busque por código o código de barras y cambie el tipo de búsqueda con un clic.

        [Ir a requisiciones y mermas](modulos/inventario/requisiciones-mermas-y-perdidas.md)

    - :material-file-document-edit-outline: **Órdenes de gasto y CXP** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Registre gastos, importe facturas de exportación desde el JSON y controle lo que debe pagar.

        [Ir a órdenes de gasto](modulos/compras/registro_ordenes_gasto.md)

    - :material-ship-wheel: **Gastos de importación** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Sume fletes y aranceles al costo real de sus productos.

        [Ir a gastos de importación](modulos/inventario/GastosImportacion.md)

    </div>

=== "🏦 Bancos"

    <div class="grid cards" markdown>

    - :material-cash-register: **Depósitos bancarios** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        Registre cobros con POS, busque documentos más rápido y revise los saldos al guardar.

        [Ir a depósitos](modulos/bancos/depositos_documentos_multiples.md)

    - :material-bank-check: **Reportes de bancos** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Auxiliar de bancos y estado de cuenta que cuadran entre sí.

        [Ir a reportes de bancos](Reports/categorias/bancos.md)

    - :material-bank-transfer: **Traslado de fondos** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Mueva dinero entre cuentas bancarias en pocos pasos.

        [Ir al traslado de fondos](modulos/bancos/transferenciasBancarias.md)

    </div>

=== "📒 Contabilidad y planillas"

    <div class="grid cards" markdown>

    - :material-file-link-outline: **Libro de Compras: documentos relacionados** <span class="estado estado-nuevo" data-hasta="2027-03-23">Nuevo</span>

        ---

        Al importar un Comprobante de Retención se guardan y se muestran los documentos que relaciona.

        [Ir a la guía](modulos/contabilidad/libro_compras_docs_relacionados.md)

    - :material-notebook-edit-outline: **Captura de partidas** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        En la partida única, al guardar la cuadrícula se queda en la línea donde trabajaba.

        [Ir a captura de partidas](modulos/contabilidad/captura_partida_contable.md)

    - :material-account-group-outline: **Planillas** <span class="estado estado-actualizado" data-hasta="2027-03-23">Actualizado</span>

        ---

        Resumen por concepto en Datos Generales, contadores en las pestañas y recálculo automático de la Quincena 25.

        [Ir a planillas](modulos/planillas/planillas.md)

    - :material-file-table-outline: **Planilla única** <span class="estado estado-nuevo" data-hasta="2026-12-31">Nuevo</span>

        ---

        Códigos de observación del 00 al 23, barra de totales y filas que el SPU rechazaría.

        [Ir a planilla única](modulos/planillas/planilla_unica_codigos.md)

    </div>

=== "💧 Mod ConAgua"

    El módulo ConAgua permite facturar electrónicamente las lecturas de agua.

    <div class="grid cards" markdown>

    - :material-water-outline: **ConAgua: lecturas** <span class="estado estado-nuevo" data-hasta="2026-12-31">Nuevo</span>

        ---

        La plantilla de lecturas se valida al cargarla y antes de convertir a facturas.

        [Ir a procesamiento de lecturas](modulos/cp365/ConAgua/conAgua_procesamientoLecturas.md)

    - :material-account-cash-outline: **ConAgua: cobros con AKI PAGO** <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

        ---

        El listado CXC avisa si el colector no cuadra con la antigüedad de saldos.

        [Ir a gestión de cobros](modulos/cp365/ConAgua/conAgua_gestionCobros.md)

    </div>

=== "🧾 Anexos y sistema"

    <div class="grid cards" markdown>

    - :material-file-export-outline: **Anexo F14** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Cargue varios JSON de una vez y genere el archivo para declarar.

        [Ir al Anexo F14](modulos/Informes_anexos/F14/anexos_f14.md)

    - :material-update: **Actualizador** <span class="estado estado-actualizado" data-hasta="2026-12-18">Actualizado</span>

        ---

        Actualice, elija su canal y vuelva a la versión anterior si lo necesita.

        [Ir al actualizador](modulos/actualizador/actualizador_contaportable.md)

    - :material-backup-restore: **Respaldos** <span class="estado estado-nuevo" data-hasta="2026-12-18">Nuevo</span>

        ---

        Guarde una copia completa de su sistema y restablézcala en cualquier computadora.

        [Ir a respaldos](modulos/respaldos/respaldos_contaportable.md)

    </div>

!!! tip "¿Qué cambió esta semana?"
    Consulte el [historial de cambios](changelog.md) para ver las novedades y correcciones día por día.

## ⚡ Accesos rápidos

- 🌐 Sitio oficial: <https://www.contaportable.com>
- ⏬ Descargas: <https://www.contaportable.com/vip/public/descargas/>
- 👤 Membresía: <https://www.contaportable.com/vip/public/login>

## ☝️ Consejos para navegar mejor

- Usa el menú lateral para ir directamente a la categoría o módulo que necesitas.
- Usa la búsqueda si buscas una función, un proceso o un reporte específico.
- Si no encuentras una guía concreta, puedes solicitar apoyo al equipo de soporte interno.

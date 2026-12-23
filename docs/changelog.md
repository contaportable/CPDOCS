# Changelog ContaPortable
---

## 2026-12-23

### 🐞 Corrección de Errores (Bugs)
- Cambio: Correlativos automáticos: año correcto al cambiar de año.
- Descripción: El servicio de internet que informa la fecha cambió su formato y el sistema podía tomar un año incorrecto al validar los correlativos del año nuevo. Ahora se lee bien el año y, si el dato recibido no es válido, se usa el otro dato de año de la misma respuesta; sin conexión se sigue usando el año del equipo.

---

## 2026-12-22

### 📝 Nuevas Características
- Cambio: Reportes: filtro «Estado del DTE» en listados de facturas.
- Descripción: En los listados de facturas emitidas, con retención, por forma de pago y Advalorem/Específico, el filtro «Facturas no impresas» se reemplaza por «Estado del DTE», con los mismos estados de la pantalla de Ventas. Si se elige un estado concreto no se listan los eventos de retorno. El estado de error se muestra como «Error al transmitir».
- Cambio: Listado de facturas con retención: filtro «Comprobante de retención».
- Descripción: Nuevo filtro Todas, Pendientes o Procesadas, para saber qué facturas siguen sin comprobante. La impresión muestra el número de control, la fecha y el estado del comprobante y el estado del documento, en lugar del número y tipo de retención. El comprobante se toma de los documentos relacionados del Libro de Compras: si se importó su JSON, muestra número de control, código de generación y fecha; si se capturó a mano, el número y la fecha escritos en la compra. Las facturas con un número de comprobante anterior se muestran con ese número y cuentan como Procesadas.
- Cambio: Excel de los listados de facturas: datos del comprobante y estado del DTE.
- Descripción: La columna del número de retención se reemplaza por comprobante, código de generación, fecha y estado del comprobante, y se agrega el estado del DTE; las columnas siguientes se desplazan cuatro lugares.
- Cambio: Reportes: fuente de la página de filtros.
- Descripción: Los controles de filtros usan la fuente Segoe UI y los recuadros de filtros de los listados de facturas se ordenan solos, sin huecos.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Requisiciones: descripción completa con código de barras.
- Descripción: Con búsqueda por código de barras, la lista de productos muestra la descripción completa de cada producto; antes se cortaba al largo del primer producto de la lista.

---

## 2026-12-21

### 📝 Nuevas Características
- Cambio: Libro de Compras: documentos relacionados del Comprobante de Retención.
- Descripción: Al importar el JSON de un Comprobante de Retención se guardan sus documentos relacionados, y un botón «Ver docs. relacionados (N)» los muestra en un panel. En los comprobantes no importados se pueden agregar y quitar a mano. El comprobante se identifica según la empresa: si la empresa es el receptor es sujeto de retención; si es el emisor es agente de retención.
- Cambio: Planillas: resumen por concepto y contadores en las pestañas.
- Descripción: En Datos Generales hay un recuadro «Resumen por concepto» con sueldos, vacaciones, aguinaldo, Quincena 25 y el total a pagar de la planilla que se ve; cada concepto cuenta solo si su casilla está marcada. Los títulos de las pestañas muestran cuántos empleados tiene cada una, por ejemplo Planilla (n). Ambos se actualizan al abrir, calcular, guardar y cambiar empleados.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Error 202 al abrir el sistema.
- Descripción: El sistema vuelve a abrir aunque la carpeta FPTMP de la instalación tenga muchas subcarpetas de vista previa; antes mostraba el error 202 «La ruta o el nombre de archivo no es válido» al iniciar. Las instalaciones que ya tenían el problema abren solas al actualizar, sin borrar FPTMP a mano. La vista previa y la exportación de reportes siguen usando FPTMP de la instalación.
- Cambio: Órdenes de gasto y de compra: importar JSON incompletos.
- Descripción: Al importar el JSON de un DTE se usa siempre el documento aceptado por Hacienda que viene en la firma, aunque al archivo le falten datos del resumen o del cuerpo. Ya no aparece el error 1734 «Property CODTRIBUTO is not found». Si la firma no se puede leer, se usa el JSON del archivo y el aviso indica el motivo exacto.
- Cambio: Planillas, Quincena 25: Valor Cal se recalcula al cambiar las fechas.
- Descripción: Al cambiar Fecha 1 o Fecha 2 de un empleado y salir de la celda, Valor Cal se recalcula solo; antes había que desmarcar y volver a marcar «Incluir primer día». Si solo se pasa por la fecha sin cambiarla, se respeta el Valor Cal escrito a mano. El resumen por concepto se actualiza y el contador de la pestaña ya no da error.
---

## 2026-12-18

### 🐞 Corrección de Errores (Bugs)
- Cambio: Anexos: JSON con campos faltantes.
- Descripción: Si al JSON le falta algún dato del resumen que usa la importación (por ejemplo totalExenta en 0.00), se toma el JSON original firmado del mismo archivo, que viene completo. Ya no aparece el error 1734 al importar.
- Cambio: Anexos: JSON con PDF incrustado.
- Descripción: Los JSON que traen un PDF extenso en Base64 ya no congelan la importación en Anexos.
- Cambio: Importar JSON de consumidor final sin NIT ni NRC.
- Descripción: Las facturas (tipo 01) cuyo receptor no trae NIT ni NRC se asignan al cliente general 000-000, en lugar de crear un cliente nuevo.
- Cambio: Órdenes de gasto, Honorarios HV: JSON de Sujeto Excluido.
- Descripción: Importar el JSON de un Sujeto Excluido (DTE 14) ya no cambia el tipo de documento del proveedor de DUI a NIT.

---

## 2026-12-17

### 🐞 Corrección de Errores (Bugs)
- Cambio: Planillas: planilla solo de aguinaldo y ajuste de ISSS.
- Descripción: Una planilla solo de aguinaldo, sin sueldo y sin calcular ISSS, ya no descuenta el ajuste mensual de ISSS de planillas anteriores del mes. Antes se cobraba hasta $15.00 a empleados que habían alcanzado el techo en la quincena previa y se reducía su Renta. El ajuste de ISSS en la segunda quincena con salario sigue funcionando igual.

---

## 2026-12-15

### 📝 Nuevas Características
- Cambio: Egresos bancarios: correlativo solo con números.
- Descripción: El correlativo del cheque o de la nota de cargo solo acepta números. Si se escriben letras o combinaciones como NCCH o CHNC, el valor no se guarda y un aviso indica que el tipo se elige con CH o NC. Al escribir solo números, el sistema antepone CH o NC según la opción seleccionada.

---

## 2026-12-14

### 📝 Nuevas Características
- Cambio: Libros de IVA: NRC en la columna de identificación.
- Descripción: Nueva opción para mostrar el NRC en la columna de identificación de los libros de IVA.
- Cambio: Planillas: listado con totales por concepto.
- Descripción: El listado de planillas muestra los totales por concepto y el total a pagar, el estado de cada planilla con color, y el departamento y el proyecto con código y nombre. Se puede filtrar por un rango de fechas, que al abrir arranca en el mes actual, y los montos en cero se ven como $0.00.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Planilla Única: consolidado de contribuyentes.
- Descripción: El consolidado de contribuyentes vuelve a generar el libro.

---

## 2026-12-11

### 📝 Nuevas Características
- Cambio: Planillas: empleados de Vacaciones, Aguinaldo y Quincena 25 se agregan a la planilla.
- Descripción: Ahora se puede generar e imprimir una planilla solo con Aguinaldo, Vacaciones o Quincena 25, sin llenar antes la pestaña Planilla. Al presionar Calcular, Guardar o Imprimir, los empleados marcados en esas pestañas se agregan solos a la pestaña Planilla con sueldo 0 y solo con su prestación y las deducciones de ley. El reporte, los totales, el archivo CSV y el reporte de cuentas bancarias los incluyen.
- Cambio: Planillas: aviso de planilla vacía.
- Descripción: Si la pestaña Planilla está vacía y Calcular Sueldo está marcado, el sistema lo desmarca y avisa por qué. Al imprimir una planilla sin empleados aparece un solo aviso que indica en qué pestañas agregarlos.
- Cambio: Requisiciones: buscar por código o por código de barras.
- Descripción: Al hacer clic en el texto de la búsqueda de inventario, o en «(clic para cambiar)», se alterna entre buscar por código y por código de barras. Un aviso breve indica cómo buscará ahora la lista. El mismo cambio se puede hacer desde el menú de configuración.
- Cambio: Requisiciones: productos con código de barras y repetidos.
- Descripción: Al elegir un producto con doble clic, la línea se llena igual que al escribir el código. Con la búsqueda por código de barras, la lista muestra todos los productos que coinciden y el código de barras aparece al inicio de la descripción. Al guardar, el código de barras se cambia por el código real del producto. Si se suma con el mouse un producto que ya estaba en otra línea, la cantidad se suma a esa línea y aparece el aviso «Producto repetido».
- Cambio: Verificación de invalidaciones en Hacienda.
- Descripción: Al importar DTE desde JSON, el sistema verifica en Hacienda los documentos invalidados y muestra un registro en vivo con el avance, los contadores y los pendientes. Mientras la verificación corre, el registro no se puede cerrar a medio camino. Al entrar al sistema, avisa una vez por sesión de los DTE que quedaron sin verificar al cerrarlo. La verificación se activa con una opción de Parámetros (viene desactivada) y ajusta sola el ritmo de las consultas para que Hacienda no bloquee al sistema.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Planillas: Quincena 25 sin mensaje «Función en desarrollo».
- Descripción: Se quitó el mensaje «Función en desarrollo» de la pestaña Quincena 25. Las cuadrículas de Vacaciones, Aguinaldo y Quincena 25 ya no quedan vacías después de Calcular, Guardar o Imprimir.
- Cambio: Distrito del emisor en Cabañas Oeste.
- Descripción: Se corrige un error al elegir el distrito del emisor en Cabañas Oeste.

---

## 2026-12-10

### 📝 Nuevas Características
- Cambio: Depósitos: forma de pago POS.
- Descripción: Se agrega la forma de pago POS, entre Transferencia y Nota de Abono, con banco y referencia opcionales. Antes, los cobros con terminal POS se registraban con otra forma de pago. La referencia admite hasta 20 caracteres.
- Cambio: Remesa: línea Total POS.
- Descripción: La remesa, desde Depósitos y desde Ventas, muestra una línea Total POS, y el Total remesa incluye lo cobrado con POS.
- Cambio: Partida única: la cuadrícula se queda donde trabajaba.
- Descripción: Al presionar Guardar o Imprimir, la cuadrícula queda en la línea donde estaba trabajando y el foco vuelve a ella, en lugar de saltar al final.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Cheque / NC: último abono o cargo.
- Descripción: Ya no aparece «Error en el cálculo» cuando el único registro previo es el propio documento. Ahora muestra «Sin Abonos Previos» o «Sin cargos Previos».
- Cambio: Remesa: nombres de forma de pago cortados.
- Descripción: El detalle muestra «Nota de Abono» y «Transferencia» completas.
- Cambio: Partida única: líneas importadas desde Excel.
- Descripción: Las líneas importadas se agregan al final de la partida, en el orden del archivo, y conservan ese lugar al guardar. Antes quedaban al inicio.

---

## 2026-12-09

### 📝 Nuevas Características
- Cambio: Planillas, Aguinaldo: Fecha 1 bloqueada para empleados con menos de un año.
- Descripción: Si el empleado tiene menos de un año a la Fecha 2, la Fecha 1 no se puede editar. Al intentarlo, el aviso indica su fecha de ingreso y ofrece abrir su ficha; al cerrarla, la Fecha 1 y el Valor Cal se actualizan con la nueva fecha de ingreso. Con un año o más, la Fecha 1 sigue editable.
- Cambio: Planillas: logo de la empresa en el voucher.
- Descripción: El voucher de planilla, impreso y en el PDF que se envía por correo, muestra el logo configurado en Parámetros > Logo reportes, arriba a la izquierda. Si no hay logo configurado, el voucher se imprime como antes.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Reportes: error «Write Error» al abrir o exportar.
- Descripción: Se corrige el error intermitente «Error creating temporary FRX table… Write Error», que obligaba a salir y volver a entrar al sistema.

---

## 2026-12-08

### 📝 Nuevas Características
- Cambio: Depósitos: guardar y agregar documentos más rápido.
- Descripción: Guardar un depósito con 120 documentos pasa de unos 18 s a unos 2 s, y agregar documentos desde el buscador es mucho más rápido. Los datos guardados y los saldos son los mismos.
- Cambio: Depósitos: revisión de saldos de los documentos al guardar.
- Descripción: Al guardar se revisa que ningún abono o cargo supere el saldo disponible de su documento. Con el parámetro DEP_VALIDAR_SALDO_CXC en SI no deja guardar y lista los documentos excedidos; en NO pide confirmación y lo deja registrado en la bitácora.
- Cambio: Depósitos: buscador de documentos más rápido y con cancelación.
- Descripción: Con periodos amplios el buscador es mucho más rápido (un año pasa de unos 70 s a unos 12 s). Mientras busca muestra su avance y se puede cancelar con el botón «Cancelar búsqueda», con Esc o con la X. Si no encuentra documentos, el aviso indica el periodo buscado y sugiere ampliarlo.
- Cambio: ConAgua: validaciones al convertir lecturas a facturas.
- Descripción: Para convertir a facturas se exige fecha de emisión y de vencimiento, un proyecto seleccionado y un tipo de DTE válido. El sistema avisa, sin bloquear, si el vencimiento es anterior a la emisión, si hay importes negativos o si el total no cuadra con saldo + canon + subtotal.
- Cambio: ConAgua: plantilla de lecturas con encabezados validados.
- Descripción: Al importar la plantilla se comprueban los encabezados contra la plantilla del sistema. Si se insertó, eliminó o movió una columna, la plantilla se rechaza e indica cuál, en lugar de cargar importes y fechas corridos. Tampoco aparece el aviso de «Plantilla cargada» cuando se rechaza.
- Cambio: DTE: PDF de los eventos de invalidación y retorno.
- Descripción: Al exportar PDF de DTE, los eventos de invalidación (0810) y retorno (0812) generan su PDF. Antes se saltaban sin aviso y el mensaje los contaba como exportados; ahora los que fallan se reportan con su motivo.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Caja Chica: botón Borrar en el detalle.
- Descripción: Borrar elimina solo la línea seleccionada; antes se borraban todas las líneas de la caja.
- Cambio: ConAgua: saldo CxC del colector AKI PAGO.
- Descripción: El saldo cruza por la llave completa del cliente y avisa si el total no cuadra con CLI22. El dashboard ya no da error al entrar al módulo cuando hay encabezados sin fecha de emisión.

---

## 2026-12-04

### 📝 Nuevas Características
- Cambio: Planilla Única: barra de totales.
- Descripción: Debajo del detalle aparece una barra con el número de empleados, los salarios, los pagos adicionales y las vacaciones. Se actualiza al editar, agregar, eliminar o cargar líneas.
- Cambio: Planilla Única: resumen al cargar CSV.
- Descripción: Al cargar un CSV el sistema informa cuántos empleados se agregaron y el total de salarios. Si la planilla ya tenía empleados, avisa que revise si hay duplicados.
- Cambio: Planilla Única: filas que el SPU rechazaría.
- Descripción: Las filas que no cumplen las reglas del SPU se marcan con fondo rojo claro. La barra de totales indica cuántas son, y el botón «Ver observaciones SPU» muestra el motivo de cada una. Las reglas son las de la guía del SPU de la SSF. La fila no se mueve y no se cambia ningún dato.
- Cambio: Planilla Única: generar CSV con opciones.
- Descripción: Al generar el CSV se puede abrir el archivo en el Bloc de notas o la carpeta donde se guardó, sin congelar el sistema. Cancelar ya no abre un Bloc de notas vacío, y si el archivo está abierto en otro programa el sistema avisa.
- Cambio: Planilla Única: botones, título y letra.
- Descripción: Los botones se reorganizaron, la ventana se titula «Planilla Única» y los controles y las columnas del detalle usan letra Segoe UI. El botón Imprimir, que no hacía nada, queda oculto.
- Cambio: Empleados: exportar a Excel.
- Descripción: Nuevo botón «Exportar a Excel» con menú para exportar lo que se ve, los empleados seleccionados o todos. El Excel respeta el orden y las columnas visibles; Id, DUI, NIT e ISSS salen como texto con sus ceros y las fechas como dd/mm/aaaa.
- Cambio: Empleados: columna Estado y NIT completo.
- Descripción: La columna Estado muestra Activo, Inactivo o Sin estado en lugar de 1 o 2, y el NIT se ve completo en el listado.
- Cambio: Exportaciones a Excel del sistema más rápidas.
- Descripción: Por ejemplo, 500 filas pasan de unos 80 s a unos 11 s, y el archivo generado es el mismo de antes.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Planilla Única: nombres con tilde o ñ en el CSV.
- Descripción: Los nombres como ARÍSTIDES o PEÑA se cargan bien desde el CSV. Antes se dañaban (por ejemplo RODRÃ) al generar el archivo y volver a cargarlo. Los datos ya dañados no se corrigen solos.
- Cambio: Planilla Única: aviso de cambios sin confirmar al cambiar de informe.
- Descripción: Al entrar y salir de un informe ya no aparece el aviso de cambios sin confirmar en el detalle.

---

## 2026-12-03

### 📝 Nuevas Características
- Cambio: Planilla Única: códigos de observación 18 a 23.
- Descripción: Los códigos 18 a 23 aparecen en Codigo 1 y Codigo 2, y se importan y exportan en CSV. Antes la lista solo llegaba hasta el 17.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Reportes de clientes CLI 12, CLI 19 y CLI 1A: CCF y facturas negativos.
- Descripción: Los CCF negativos importados por JSON restan del saldo de su CCF original. Las facturas negativas sin documento relacionado restan de la factura original del mismo cliente y número. Un documento con varios negativos aparece una sola vez.
- Cambio: Planillas, Aguinaldo: configuración del empleado.
- Descripción: «Calcular Aguinaldos» usa la configuración del propio empleado. Antes podía tomar la de otro empleado y dar montos desorbitados. Al agregar empleados con aguinaldo registrado como ingreso se usa su configuración y su tipo de salario; antes salían montos muy bajos (por ejemplo 2.00 en lugar de 900.00).
- Cambio: Quedans: errores al abrir o modificar un quedan.
- Descripción: Ya no aparecen los errores «No se encuentra la variable 'LLOK'» ni «Property PIDPROVCONTEXTO is not found». Al editar un quedan ya no cambia su proveedor por el del árbol; el del árbol solo se preselecciona al agregar uno nuevo.

---

## 2026-12-02

### 📝 Nuevas Características
- Cambio: Facturación electrónica: retransmisión si MH rechaza el distrito.
- Descripción: Nueva función para retransmitir un DTE que Hacienda (MH) rechaza por el campo distrito.
- Cambio: Facturación electrónica: transmisión múltiple con la Normativa 2.0.
- Descripción: La transmisión múltiple de DTE usa siempre el motor de la Normativa 2.0 y, si Hacienda rechaza la dirección del receptor, reintenta de forma automática sin preguntar documento por documento.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Facturación electrónica: caracteres especiales en el JSON.
- Descripción: Los caracteres especiales se escapan correctamente en todas las secciones del JSON.
- Cambio: Libro de IVA ventas a contribuyentes: número de control cortado.
- Descripción: El número de control ya no se muestra cortado en los reportes.
- Cambio: Exportación a Excel: controles cortados.
- Descripción: Se corrigió la posición del contenedor de exportación a Excel para que no se corten los controles.
- Cambio: Quedans: árbol de proveedores y mensaje de cheques.
- Descripción: Al abrir Quedans el árbol de proveedores carga sin el aviso de que falta PROCEDURE.DBF. En el aviso de cheques / NC que no se pudo imprimir, «quedó» y «cargó» se muestran con su acento.

---

## 2026-12-01

### 📝 Nuevas Características
- Cambio: Planillas: botón «Eliminar todo».
- Descripción: Vacía de una vez la pestaña indicada (Planilla, Vacaciones, Aguinaldo o Quincena 25), previa confirmación; la respuesta por defecto es No. En Planilla los totales quedan en cero. Los botones de agregar y eliminar empleado tienen el mismo nombre en todas las pestañas.
- Cambio: Planillas: barra superior.
- Descripción: La barra superior muestra la planilla que se ve, su periodo y si está Abierta o Finalizada. Los mensajes temporales ocupan ese mismo lugar durante 3 segundos. Los textos de los botones caben completos.
- Cambio: Inventario: parámetro de existencia en requisiciones.
- Descripción: En Herramientas > Inventario aparece la opción «Calcular existencia en requisiciones a la fecha del documento», desactivada por defecto. Al activarla, las requisiciones validan la existencia a la fecha del documento e ignoran las salidas posteriores. El cambio aplica en la sesión sin reiniciar.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Orden de Gasto: cuentas de mayor.
- Descripción: El bloqueo de cuentas de mayor consulta el catálogo aunque la tabla de cuentas no esté abierta. Antes omitía la validación y permitía elegir cuentas de resumen.
- Cambio: Quedans: proveedor según el nodo.
- Descripción: Al agregar un quedan desde Proveedores Exterior o Proveedores Locales, o desde un proveedor del árbol, el proveedor debe corresponder a ese nodo. Si no corresponde, el quedan no se guarda y el sistema avisa.
- Cambio: Libro de ventas al consumidor: rendimiento.
- Descripción: Con unos 8.000 documentos, el libro pasa de unos 19 segundos a 1,3 segundos, con el mismo resultado.
- Cambio: Listado de partidas: refresco.
- Descripción: Al refrescar, las partidas seleccionadas se vuelven a marcar en un solo paso. Con muchas partidas seleccionadas el refresco pasa de más de 100 segundos a menos de uno, con el mismo resultado.
- Cambio: Cheques y NC: impresora que no responde.
- Descripción: Si la impresora predeterminada de Windows no responde, el sistema avisa con el error y el cheque queda guardado, en lugar de quedarse congelado.

---

## 2026-11-30

### 📝 Nuevas Características
- Cambio: Órdenes de Gasto: importación de Facturas de Exportación (FEXE).
- Descripción: Ahora se pueden importar Facturas de Exportación desde JSON, también en Servicios Básicos. Antes el sistema indicaba que ese tipo de documento no se podía incluir.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Correlativos: invalidación de documentos de periodos anteriores.
- Descripción: Al generar un documento con número fijado por el proceso, como el negativo de una invalidación, se conserva el número original y no se asigna el siguiente correlativo.
- Cambio: Libro de compras: cálculo del número de control.
- Descripción: El libro ya no lee el detalle de los JSON importados para calcular el número de control. El proceso pasa de varios segundos a menos de un segundo y el número queda igual.
- Cambio: Movimientos por Proveedor a Excel: saldo final.
- Descripción: La fila de cierre de cada proveedor muestra el saldo final en la columna Saldo acumulado, igual que en el PDF.

---

## 2026-11-27

### 🐞 Corrección de Errores (Bugs)
- Cambio: Correlativos: cambio de numeración de punto de venta a establecimiento.
- Descripción: Al cambiar el tipo de numeración, los códigos de establecimiento 00 o sin letras ya no cuentan al buscar el correlativo mayor. Así se evitan números altos por error.

---

## 2026-11-25

### 📝 Nuevas Características
- Cambio: Partida Única: opción «Mantener numeración por día».
- Descripción: En el menú de configuración se puede marcar esta opción. Cada movimiento se numera con el día de su fecha. Si no está marcada, se mantiene la numeración continua actual.
- Cambio: Importación de precios de inventario: campos a actualizar.
- Descripción: Con casillas en la pantalla se elige qué campos actualizar (Nombre, Precio 1, Precio 2 y Precio 3). La vista previa se recalcula al cambiar las casillas.
- Cambio: Listado de partidas: encabezados de columna.
- Descripción: Las columnas muestran nombres claros (Id partida, Número, Descripción, Debe, Haber, Estado, Fecha y Tipo) en lugar de los nombres internos. Los datos y el orden no cambian.

---

## 2026-11-24

### 🐞 Corrección de Errores (Bugs)
- Cambio: Partida Única desde el Libro de Compras: documentos de retención 2%.
- Descripción: Los documentos de retención 2% (casillas 161 y 163) se contabilizan solo con sus dos movimientos de retención. Antes también se agregaba el monto base.
- Cambio: Anexo de compras (F07): DUCA digitada a mano.
- Descripción: El crédito fiscal de una DUCA digitada a mano se calcula con el parámetro de IVA (13 %), y el porcentaje se puede cambiar en la pantalla. Las DUCA cargadas desde comprobantes conservan su crédito.
- Cambio: Búsqueda con apóstrofo (D') en listados.
- Descripción: Buscar un nombre con apóstrofo en clientes, proveedores y demás listados ya no muestra el error 36. Al crear el código de un proveedor, el sistema también filtra los caracteres reservados.

---

## 2026-11-23

### 🐞 Corrección de Errores (Bugs)
- Cambio: Facturación electrónica (01): exportar solo PDF.
- Descripción: Al exportar solo el PDF de un documento electrónico ya no aparece el error de variable no encontrada, y el JSON no se guarda si no se pidió.
- Cambio: Facturación electrónica (01): descuento ausente en el JSON.
- Descripción: Al importar un JSON sin porcentaje de descuento ya no se produce un error de desbordamiento numérico. La tasa se calcula sobre el total de operaciones, incluyendo ventas mixtas.
- Cambio: Correlativos: documentos borrados en Facturas.
- Descripción: Los documentos borrados de Facturas ya no cuentan al calcular el siguiente número, así que no se generan saltos en la numeración.
- Cambio: Anexos de ventas a contribuyentes: importación de JSON.
- Descripción: Al importar un JSON, el sistema revisa si existe el contribuyente receptor y, si no existe, lo crea. Antes revisaba el emisor y no creaba al receptor.

---

## 2026-11-20

### 🐞 Corrección de Errores (Bugs)
- Cambio: Comprobante de donación (CDE), normativa 2.0: datos del receptor.
- Descripción: Un receptor sin NRC se envía sin NIT truncado (el campo queda vacío). La actividad económica del receptor vuelve a «10005 Otros» en lugar de quedar en blanco.
- Cambio: Partida única: columna Total y descripciones sugeridas.
- Descripción: La columna Total y las descripciones sugeridas ya no fallan.
- Cambio: Correlativo automático por cambio de año.
- Descripción: Al cambiar de año ya no aparece el formulario que pedía confirmación; los correlativos del año nuevo se crean solos y la primera factura vuelve a ser la número 1. Si nunca se había elegido un tipo de numeración, pasa a llevarse por establecimiento (también en instalaciones nuevas) y la Serie se lee «Est: M001 PntVta: P001».
- Cambio: Configuración del catálogo: validación automática.
- Descripción: La explicación de la validación ya no se corta en pantalla.

---

## 2026-11-19

### 🐞 Corrección de Errores (Bugs)
- Cambio: Órdenes de Gasto: proveedor al importar Factura de Sujeto Excluido.
- Descripción: El proveedor es el sujeto excluido y no la empresa emisora. Si el documento no trae el número del sujeto, el sistema avisa y no importa.
- Cambio: Libro de compras: percepción de CCF importado.
- Descripción: La percepción de un CCF importado ya no sale en la columna Retención del libro. El encabezado «P. IVA» corresponde a la percepción.
- Cambio: Proveedores: código de proveedores nuevos.
- Descripción: Los proveedores creados por importación de JSON o desde su ficha reciben un código que no se repite. Antes podían salir dos proveedores con el mismo código.
- Cambio: Catálogo de cuentas: tipo de cada cuenta.
- Descripción: La validación automática asigna correctamente el tipo de cada cuenta.
- Cambio: Menú: nombres de Datos, Inventario y Devoluciones.
- Descripción: Se restauran los nombres de estas opciones del menú, que estaban dañados.

---

## 2026-11-18

### 🐞 Corrección de Errores (Bugs)
- Cambio: Municipios de Cabañas Este y Cabañas Oeste.
- Descripción: La representación gráfica del DTE muestra el municipio correcto en emisor y receptor. Al importar un JSON con esos municipios, el cliente o proveedor se guarda en el municipio correcto.
- Cambio: Invalidación de DTE: formato del documento.
- Descripción: Al generar una invalidación se usa el formato principal o dual configurado, con la leyenda INVALIDADO. Antes siempre se usaba el formato por defecto.
- Cambio: Catálogo de cuentas: opción TODOS.
- Descripción: Al volver a TODOS desde un subnodo vuelven a aparecer todas las cuentas.

---

## 2026-11-17

### 📝 Nuevas Características
- Cambio: Órdenes de Compra: estandarización de formularios e importación desde Excel y JSON.
- Descripción: Se unifican el diseño, el tamaño de ventana y las opciones de importación en Orden de Compra (OC), Orden de Ajuste (OA), Orden del Exterior (OE) y Devoluciones (DV). Ahora es posible descargar la plantilla oficial de Excel e importar el detalle en todos estos documentos, e importar archivos JSON de DTE en órdenes de compra (01, 03 y 14), órdenes del exterior (11) y devoluciones sobre compra mediante nota de crédito (05).
- Cambio: Órdenes de Compra: separación de devoluciones sobre compra y sobre salida.
- Descripción: En el listado de órdenes de compra se separa el nodo de «Devoluciones sobre salida» del de «Devoluciones sobre compra». Desde una orden de compra aplicada se puede generar directamente la devolución sobre compra con las cantidades en negativo y elegir si corresponde a una devolución simple o a una nota de crédito fiscal para el Libro de Compras.
- Cambio: Parámetros de Inventario: opciones de costeo y cotizaciones visibles en pantalla.
- Descripción: En Parámetros Generales (pestaña Herramientas, sección Inventario) ahora se pueden configurar directamente las opciones «Incluir cotizaciones en movimientos de inventario», «Respetar costo en OA kits y devoluciones sobre compra» y el «Método de costeo de inventario».

### 🐞 Corrección de Errores (Bugs)
- Cambio: Cheques, quedan, caja chica, remesas, órdenes de trabajo, activo fijo, llamadas y proveedores: descripciones largas.
- Descripción: Un documento con descripción muy larga ya no muestra error en la grilla; se muestran los primeros 254 caracteres.
- Cambio: Remisión de facturas: descripción muy larga.
- Descripción: Agregar una factura con descripción muy larga ya no muestra error ni congela la pantalla; la columna muestra los primeros 254 caracteres.
- Cambio: Cheques, quedan y notas de cargo: guardado simultáneo.
- Descripción: Si dos usuarios guardan el mismo cheque, nota de cargo o quedan a la vez, el guardado se rechaza con un aviso en lugar de mostrar un error del sistema.
- Cambio: Bancos: auxiliar de bancos (BAN11).
- Descripción: El auxiliar incluye los egresos sin detalle, igual que el estado de cuenta (BAN12). Antes los omitía y los dos reportes no cuadraban.
- Cambio: Requisiciones: selección de productos.
- Descripción: Elegir un producto de la lista con el mouse llena la línea. Antes aparecía el aviso «no existe en el catálogo» y la selección se perdía.
- Cambio: Caja chica: saldo de órdenes de gasto pagadas.
- Descripción: El saldo de una orden de gasto ya pagada queda en cero en el cuadre; antes podía aparecer en negativo.

---

## 2026-11-16

### 🐞 Corrección de Errores (Bugs)
- Cambio: Libro de compras consolidado (Anexos y Planilla Única).
- Descripción: El libro consolidado ya no muestra error al generarlo y muestra la percepción 1%, igual que el libro por anexo.
- Cambio: Anexo F14: importación de varios JSON.
- Descripción: Al importar varios JSON solo se omite el archivo repetido. Antes se descartaban también todos los archivos que venían después.

---

## 2026-11-13

### 🐞 Corrección de Errores (Bugs)
- Cambio: Actualizador: accesos directos del Escritorio.
- Descripción: El actualizador clasifica bien los accesos directos y ya no pasa datos de más.

---

## 2026-11-12

### 📝 Nuevas Características
- Cambio: Libro de compras versión 3 (F07_21 v3): percepción 1%.
- Descripción: La percepción 1% de la casilla 163 se muestra en la misma fila del documento, en la columna Per. 1%.

---

## 2026-11-11

### 📝 Nuevas Características
- Cambio: Anexos F07: creación automática de proveedores.
- Descripción: Se puede activar o desactivar la creación automática de proveedores en los anexos (activa por defecto).
- Cambio: Anexos F07: nombre y apellido al crear el NIT.
- Descripción: Al crear la ficha de una persona natural desde el anexo, el sistema separa nombre y apellido. Si el nombre es de una empresa, lo deja completo en el campo Nombre.
- Cambio: Anexos F07: validación de campos ISR.
- Descripción: Nueva opción «Validar configuración de campos ISR» en las fichas NIT y contribuyentes, para evitar heredar una configuración errónea al cargar DTE o importar JSON. La validación de ISR también aplica al anexo de Sujeto Excluido (casilla 66) con la matriz del manual F07. Al generar el CSV, el sistema no permite continuar si los campos ISR están vacíos o mal configurados.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Libro de compras versión 3: retención.
- Descripción: La retención recibida se muestra como una fila más del reporte, en lugar de quedar en cero.

---

## 2026-11-09

### 🐞 Corrección de Errores (Bugs)
- Cambio: Facturación electrónica: transmisión de CDE a extranjeros (no domiciliados).
- Descripción: Se corrige el error de validación que Hacienda devolvía al transmitir bajo la Normativa DTE 2.0.
- Cambio: Envío de correo: nombres de cliente con punto y coma.
- Descripción: Un punto y coma en el nombre del cliente ya no impide enviar el correo con los archivos adjuntos (PDF y JSON).

---

## 2026-11-04

### 📝 Nuevas Características
- Cambio: Facturación: correlativos centralizados y por establecimiento.
- Descripción: En Correlativos ahora se puede elegir entre numeración por punto de venta, por establecimiento o centralizada para toda la empresa. En Configuración general se elige el tipo para los correlativos nuevos y el sistema crea los de todos los documentos con una sola confirmación, avisando que se cierre la facturación mientras tanto. Con varios usuarios facturando a la vez no se repite ningún número.

---

## 2026-11-03

### 🐞 Corrección de Errores (Bugs)
- Cambio: Bancos: estado de cuenta bancario.
- Descripción: El reporte de estado de cuenta ya no muestra movimientos que fueron eliminados del detalle de cargos bancarios.
- Cambio: Inventario: reporte de existencias.
- Descripción: El reporte de Existencias (INV11 e INV31) ya no tarda varios minutos ni deja el aviso "Consolidando información" abierto. Termina de generarse de forma normal.
- Cambio: Planillas: cálculo del ISSS.
- Descripción: Se corrige el cálculo del ISSS en un caso particular de planilla.

---

## 2026-10-30

### 🐞 Corrección de Errores (Bugs)
- Cambio: Factura de Exportación: transmisión bajo Normativa DTE 2.0.
- Descripción: Se corrige la validación del esquema para la Factura de Exportación Electrónica (DTE 11) bajo la Normativa DTE 2.0, asegurando una transmisión fluida y sin interrupciones al Ministerio de Hacienda.

---

## 2026-10-29

### 🐞 Corrección de Errores (Bugs)
- Cambio: Órdenes de Producción: filtro de búsqueda y términos con comillas.
- Descripción: El cuadro de búsqueda de Órdenes de Producción ahora filtra los resultados correctamente incluso con la categoría «Todos» seleccionada. Además, permite buscar nombres o palabras que incluyan comillas simples o apóstrofes (como «O'Neil») sin generar errores de consulta.

---

## 2026-10-28

### 📝 Nuevas Características
- Cambio: Quedans: formatos de impresión en página completa y media página.
- Descripción: Al presionar el botón Imprimir en la pantalla de Quedans se puede elegir entre dos formatos: página completa (para comprobantes detallados) o media página (formato compacto para ahorrar papel o usar talonarios de medio pliego).
- Cambio: Quedans: selector de día de aviso de pago al proveedor.
- Descripción: Se agrega en la parte superior del quedan un selector para indicar qué día de la semana (de lunes a domingo) se entregan los pagos. El día elegido se imprime en el quedan para orientar al proveedor sobre cuándo retirar su cheque.
- Cambio: Contabilidad: cuentas contables para FOVIAL y COTRANS.
- Descripción: En la configuración de cuentas contables de impuestos se pueden asignar cuentas específicas para FOVIAL y COTRANS, tanto para compras de combustible como para ventas, permitiendo que las partidas automáticas se generen con sus valores desglosados y cuadrados con exactitud.
- Cambio: Facturación Electrónica: nuevo registro dinámico de eventos de transmisión.
- Descripción: Se incorpora un panel de registro dinámico que muestra en tiempo real las fases y respuestas durante la transmisión de Documentos Tributarios Electrónicos, facilitando el seguimiento de cada envío.
- Cambio: Inventario: corregir códigos de venta con espacios o caracteres ocultos con Ctrl+Shift+V.
- Descripción: En la búsqueda de productos de facturación, al presionar Ctrl+Shift+V el sistema revisa si hay ventas guardadas con códigos que tengan espacios o caracteres invisibles que impidan cruzar las existencias con el inventario, permitiendo corregirlos en un solo paso tras confirmar el resumen.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Órdenes de Gasto: FOVIAL y COTRANS en compras de combustible importadas.
- Descripción: Se corrige el descuadre en el total de la orden de gasto al importar comprobantes de combustible desde archivos JSON, sumando correctamente los tributos de FOVIAL y COTRANS.
- Cambio: Contabilidad: descripción en partidas automáticas de clientes.
- Descripción: Se corrige un error que impedía generar automáticamente la partida contable de cuentas por cobrar cuando el documento no tenía una descripción general asignada.
- Cambio: Inventario: costo promedio en proyectos para artículos nuevos.
- Descripción: Se corrige el cálculo del reporte de costo promedio en proyectos para productos que aún no registran movimientos de costo anteriores.
- Cambio: Inicio del sistema: estabilidad en el arranque en producción.
- Descripción: Se corrigen incidencias durante el proceso de inicio del sistema desde el ejecutable compilado, garantizando una carga estable y continua de los módulos operativos.

---

## 2026-10-27

### 📝 Nuevas Características
- Cambio: Actualizador: configuración de parámetros según la edición del sistema.
- Descripción: Las actualizaciones ajustan automáticamente los parámetros necesarios para las nuevas funciones según la edición instalada de ContaPortable, respetando siempre las personalizaciones que el usuario haya configurado previamente.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Reportes: mensaje informativo al iniciar el visor de reportes.
- Descripción: Si el visor de reportes presenta dificultades para inicializarse al arrancar el sistema, se muestra un mensaje informativo claro con los pasos a seguir para su resolución, evitando cierres inesperados del programa.

---

## 2026-10-26

### 📝 Nuevas Características
- Cambio: Actualizador: silenciar el aviso de una versión específica.
- Descripción: El aviso de nueva versión incluye la casilla «No volver a mostrar este aviso de la versión X» y el botón «Entendido». Al marcarla, no se vuelve a mostrar el aviso ni el ícono de esa versión, pero sí se avisará cuando se publique una versión posterior. Además, en la ventana del Actualizador se agrega una casilla para activar o desactivar las notificaciones automáticas al iniciar el sistema.
- Cambio: Actualizador: reconocimiento de actualizaciones manuales.
- Descripción: Cuando el sistema se actualiza copiando los archivos manualmente, el actualizador detecta la versión instalada y deja de mostrar avisos reiterados de actualización pendiente.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Planillas: reporte sin logotipo de empresa.
- Descripción: El reporte de planilla se puede previsualizar e imprimir con normalidad aunque no se haya configurado una imagen de logotipo para la empresa.
- Cambio: Orden de Gasto: cuentas de mayor.
- Descripción: La lista de cuentas de la Orden de Gasto ya no muestra cuentas de mayor. Si se escribe o se elige una cuenta de mayor, el sistema avisa, vacía el código y no avanza; al guardar con una cuenta de mayor en el detalle (por ejemplo, importada por JSON) lo bloquea indicando la línea. En el Traslado de fondos se valida la cuenta contable antes de crear la orden de gasto y, si es de mayor, avisa sin consumir numeración.
- Cambio: Sujetos Excluidos duplicados en el F07 de compras y el Libro de Compras.
- Descripción: Un Sujeto Excluido importado en una Orden de Gasto ya no se carga de nuevo en el anexo F07 de compras con «Cargar DTE's generados» ni se repite en el Libro de Compras cuando el mismo documento existe en facturación; queda una sola fila, como «No sujetos del IVA».

---

## 2026-10-23

### 📝 Nuevas Características
- Cambio: Partidas: nueva línea con la flecha abajo en la partida única.
- Descripción: Al pulsar la flecha abajo en la última línea de la cuadrícula se agrega una línea nueva y el cursor queda en la fecha; si la última línea está en blanco no agrega otra, y si la cuenta de esa línea no existe o no es de detalle avisa y no la agrega.
- Cambio: Partidas: vista previa de varias partidas en un solo reporte.
- Descripción: Al marcar varias partidas y elegir «Vista previa de Partida» se muestran todas en un solo reporte, ordenadas por fecha y número, cada una con su encabezado, subtotal y página; respeta la opción de mantener el orden exacto de las líneas y avisa cuántas partidas sin líneas se omitieron.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Rechazo de la Factura de Exportación (DTE 11) por tipo de ítem.
- Descripción: Se corrige el rechazo «Bad Request 400» al transmitir la Factura de Exportación por un tipo de ítem con valor 3 en el cuerpo del documento.
- Cambio: Copia de correo (CC) al enviar por Microsoft OAuth2.
- Descripción: Se corrige la omisión del correo con copia al enviar por Microsoft OAuth2 cuando se especifica una sola dirección de correo en CC.
- Cambio: Nota de Remisión para clientes con solo NIT.
- Descripción: Se corrige que el código y la descripción de la actividad económica se enviaran vacíos en la Nota de Remisión de clientes que solo tienen NIT.

---

## 2026-10-22

### 📝 Nuevas Características
- Cambio: Bancos: el botón «Cheques» ahora se llama «Egresos Bancarios» y «Transf Banc» ahora se llama «Traslado de fondos».
- Descripción: Los botones de Bancos, sus opciones de menú y la pantalla de traslados entre cuentas usan los nombres nuevos; las funciones no cambian. «Egresos Bancarios» agrupa los cheques y las notas de cargo, y «Traslado de fondos» registra los movimientos entre cuentas bancarias.
- Cambio: Partidas: mantener el orden exacto de las líneas al imprimir la partida única.
- Descripción: Se puede imprimir la partida única respetando el orden en que se digitaron las líneas, sin alterar el ordenamiento por fecha.
- Cambio: Comprobante de Retención: código de retención según la tasa.
- Descripción: El código de retención del Ministerio de Hacienda se asigna automáticamente según la tasa de retención (por ejemplo, 1% o 13%), en lugar de usar siempre el código del 1%, evitando rechazos por cálculo incorrecto.
- Cambio: Comprobante de Retención: número de documento del receptor sin guion.
- Descripción: Conforme a las nuevas validaciones del Ministerio de Hacienda, el número de documento del receptor con DUI se envía sin guion para evitar el rechazo del comprobante.
- Cambio: Anexos F07 y F14: validación de fechas con año inválido.
- Descripción: Se valida la fecha de los documentos al guardar, al salir de la celda de la fecha y al generar el CSV, para evitar años inválidos en los anexos F07 y F14.
- Cambio: Inicio del sistema más rápido.
- Descripción: Se optimiza la carga de datos al arrancar el sistema.
- Cambio: Contribuyentes: importar y actualizar desde una plantilla de Excel.
- Descripción: Se pueden agregar contribuyentes nuevos y actualizar los existentes por número de registro desde una plantilla de Excel. La opción está en la barra de herramientas y en el último nodo del árbol de clasificación; las filas duplicadas se marcan en rojo y todos los cambios quedan en la bitácora.
- Cambio: Contribuyentes: edición directa del listado.
- Descripción: El listado de contribuyentes se puede editar directamente para parametrizar de forma masiva sin abrir la ficha de cada uno; los cambios se registran en la bitácora y se resaltan los duplicados.
- Cambio: Contribuyentes: reporte con vista previa, PDF y Excel.
- Descripción: Nuevo reporte en la categoría 6 de Clientes con la información de los contribuyentes, con vista previa, envío a PDF y generación a Excel (que sirve de fuente para la importación). Se accede también desde el listado de contribuyentes y se agrega un buscador de contribuyentes.
- Cambio: Persona natural: tipo de ingreso de renta.
- Descripción: El formulario de persona natural permite parametrizar el tipo de ingreso de renta.
- Cambio: Búsqueda más fluida en VisualYec.
- Descripción: Se mejora el rendimiento del buscador para que la búsqueda sea más rápida.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Descuento global con retención del 1% en la Nota de Crédito.
- Descripción: Se corrige el error de transmisión que se generaba al aplicar al mismo tiempo un descuento global y la retención del 1% en la Nota de Crédito (DTE 05), por la inconsistencia entre el monto total de la operación y el total a pagar.
- Cambio: Descuento global con retención del 1% en la Nota de Débito.
- Descripción: Se corrige el error de transmisión que se generaba al aplicar al mismo tiempo un descuento global y la retención del 1% en la Nota de Débito (DTE 06), por el descuadre entre el monto total de la operación y el total a pagar.

---

## 2026-10-21

### 📝 Nuevas Características
- Cambio: Partidas: mantener el orden al imprimir en partidas individuales.
- Descripción: Se agrega la opción de mantener el orden de las líneas al imprimir una partida individual, y se mejora el control de cierres de periodos en la partida única.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Municipio y distrito incoherentes en proveedores y clientes.
- Descripción: La ficha de proveedores y clientes limpia el distrito que ya no pertenece al departamento y municipio elegidos y no permite guardar combinaciones incoherentes; Facturas avisa antes de emitir. Evita el rechazo del receptor por distrito no permitido (aplica con la Normativa 2.0).
- Cambio: Error al generar el CSV de anexos de compras con fechas de año 0026.
- Descripción: Una fecha con año incorrecto ya no provoca error al generar el CSV; el periodo se toma solo de fechas a partir del 01/01/2000.
- Cambio: Cálculo del ISSS en planillas.
- Descripción: El techo mensual del ISSS se aplica una sola vez por empleado y el acumulado considera todas las planillas del mes, para no superar el techo.
- Cambio: Descuadre en órdenes de gasto de combustible importadas desde JSON.
- Descripción: Se corrige el descuadre de $2.94 en el total de la orden de gasto por omisión de los tributos FOVIAL y COTRANS al importar el JSON; además, la cantidad del detalle admite hasta 6 decimales para que no se redondee a 2 (por ejemplo, combustible con 9.7859).

---

## 2026-10-20

### 📝 Nuevas Características
- Cambio: Partida única: numeración correlativa continua.
- Descripción: La partida única se numera de forma correlativa continua en lugar de reiniciar la numeración cada día.
- Cambio: Depósitos: sugerencia de descripciones ingresadas previamente.
- Descripción: El formulario de depósito autocompleta y sugiere las descripciones que ya se habían escrito antes.

---

## 2026-10-19

### 📝 Nuevas Características
- Cambio: Inventario: filtro por tipo de documento en el reporte de salidas INV34.
- Descripción: El formulario del reporte de salidas INV34 permite filtrar por tipo de documento.

---

## 2026-10-16

### 🐞 Corrección de Errores (Bugs)
- Cambio: Depósitos: documento escrito y elegido en el buscador.
- Descripción: Al escribir el número de un documento y elegirlo en el buscador, el documento reemplaza la misma línea; antes quedaba otra línea con el número escrito.
- Cambio: Visor de depósitos: centavos en el total.
- Descripción: El total de cada depósito se muestra con 2 decimales para que no se aproxime el valor.
- Cambio: Partidas: pérdida de líneas al cerrar la ventana.
- Descripción: Si no se puede guardar el detalle al cerrar la ventana, esta ya no se cierra y se conservan las líneas en pantalla; además, al descartar una partida nueva que nunca se guardó ya no se borran líneas de otra partida con el mismo número.

---

## 2026-10-15

### 📝 Nuevas Características
- Cambio: Menú: se retira la opción Voucher de Planilla (legacy).
- Descripción: Se elimina la opción antigua Voucher de Planilla, que ya no abría ningún formulario y fue sustituida por el envío de vouchers por correo.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Opción Devoluciones del menú Inventario.
- Descripción: La opción ya no da error: ahora tiene dos opciones, Devoluciones de compras y Devoluciones de ventas, y los usuarios con acceso previo conservan el acceso a ambas.
- Cambio: Opción Documentos del menú Datos Generales.
- Descripción: Se corrige el error que impedía abrir el formulario de Documentos.
- Cambio: Opciones Movimientos de Proveedores y Movimientos Clientes.
- Descripción: Ahora abren sus reportes en lugar de dar error.
- Cambio: Opción Estado de Cta del menú Bancos.
- Descripción: Ahora abre el reporte de estado de cuenta bancario en lugar de dar error.
- Cambio: Antigüedad de saldos de clientes con exportaciones invalidadas.
- Descripción: En los reportes CLI21 a CLI25, una exportación invalidada en un mes posterior conserva su cargo en el periodo de origen y la reversión se muestra aparte; también se corrige el CLI21, que no mostraba ningún cargo.
- Cambio: Partidas contables: correcciones al guardar, borrar y cerrar.
- Descripción: Al borrar una partida también se borran sus líneas; las líneas se renumeran en orden sin saltarse ninguna; una línea con monto y sin cuenta ya no se borra, se marca como error; el sistema detecta bien los cambios en las líneas para preguntar si se guarda al cerrar, y ya no se borra una partida nueva que ya fue guardada.

---

## 2026-10-14

### 📝 Nuevas Características
- Cambio: Menú: se retira la opción del reporte de retenciones de IVA.
- Descripción: Se elimina del menú y de los roles la opción del reporte de retenciones de IVA, por corresponder a un formulario que ya no se usa.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Importación de contribuyentes.
- Descripción: Se corrige la importación de contribuyentes desde la plantilla y el menú contextual del listado.
- Cambio: Reportes de deducciones de AFP (PLN12 y PLN22).
- Descripción: Los grupos de AFP ya no se repiten cuando los empleados alternan de AFP.
- Cambio: Validación del saldo de CXC en depósitos.
- Descripción: El parámetro DEP_VALIDAR_SALDO_CXC se lee de su valor guardado en cada validación (Depósitos y Gestión de CXC), por lo que cambiarlo a NO surte efecto sin reiniciar el sistema.
- Cambio: Descuadre de $0.01 en la partida diaria de ventas.
- Descripción: Se corrige el descuadre en facturas con IVA retenido: el cuadre considera el total del cliente redondeado más las retenciones (IVA retenido y renta).
- Cambio: Ajuste de inventario físico.
- Descripción: Se corrige el error por variable no encontrada al aplicar el ajuste de inventario físico.

---

## 2026-10-13

### 📝 Nuevas Características
- Cambio: Aviso de nuevas versiones más informativo.
- Descripción: El aviso muestra la versión instalada y la nueva, el canal (Estable o Beta) y la fecha de publicación; ya no interrumpe lo que está escribiendo, permanece abierto mientras el mouse está encima e incluye el botón "Recordar mañana" para no volver a avisar esa versión hasta el día siguiente.
- Cambio: Novedades más legibles en el actualizador.
- Descripción: La sección de novedades muestra cada fecha completa, las secciones resaltadas y cada cambio con viñeta y su descripción, con letra de mayor tamaño.
- Cambio: Activación de la Normativa DTE 2.0 desde el actualizador.
- Descripción: Al terminar la actualización se activan las fases pendientes de la Normativa DTE 2.0 cuando aplica, y el resultado queda registrado en el archivo de registro de la actualización.
- Cambio: Resumen único de la activación de la Normativa DTE 2.0 al iniciar.
- Descripción: En lugar de un mensaje por cada esquema, se muestra un solo resumen con el estado de cada fase y del distrito del emisor; lo pendiente se vuelve a intentar en el siguiente ingreso.
- Cambio: Tope de aguinaldo exento de renta actualizado a $1,500.00.
- Descripción: Se actualiza el parámetro del aguinaldo exento de renta al nuevo tope de $1,500.00 y se ajusta el cálculo del primer día considerado en planillas.
- Cambio: Agrupación de cuentas de resultados en el catálogo de cuentas.
- Descripción: Los nodos COSTOS Y GASTOS e INGRESOS del catálogo de cuentas ahora incluyen las cuentas configuradas como gasto, costo o ingreso del Estado de Resultados (por ejemplo, las cuentas 6), y el nodo TODOS respeta el texto escrito en el recuadro de búsqueda.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Impresión del libro de compras consolidado.
- Descripción: Se corrige el error que impedía imprimir el libro de compras desde los reportes consolidados de Informes.
- Cambio: Quedans aplicados parcialmente en documentos de bancos.
- Descripción: El buscador de quedans ya no oculta los quedans aplicados parcialmente en otros documentos; solo se excluyen los que ya no tienen saldo pendiente.
- Cambio: Creación de órdenes de compra desde la referencia del depósito.
- Descripción: Al crear una orden de compra desde el menú contextual de la referencia de un depósito, ahora se agrega correctamente al detalle en lugar de abrir el buscador sin resultados.
- Cambio: Etiqueta de saldos en el catálogo de cuentas.
- Descripción: Se corrige la etiqueta "Sin Definir" que se mostraba en los saldos del catálogo de cuentas.
- Cambio: Activación automática de la Normativa DTE 2.0 en todos los estilos de facturación electrónica.
- Descripción: La activación automática ahora también se realiza en empresas con estilos de facturación DTE distintos al estándar (por ejemplo, ventas no sujetas) y en ContaPortable 365; además, ya no se detiene si falta alguno de los esquemas.
- Cambio: Error al crear el acceso directo al terminar la actualización.
- Descripción: Se corrige el error que podía mostrarse al finalizar la actualización mientras se revisaba o creaba el acceso directo en el escritorio.
- Cambio: Aviso de nuevas versiones que no se mostraba.
- Descripción: Se corrige que el aviso en pantalla no apareciera y solo se mostrara el globo de Windows.

---

## 2026-10-12

### 📝 Nuevas Características
- Cambio: Acceso directo en el escritorio al terminar la actualización.
- Descripción: El actualizador revisa los accesos directos de la instalación; retira los que apuntan a un programa que ya no existe y, si no queda ninguno funcional, crea uno nuevo con la fecha de actualización (por ejemplo, "Contaportable Actualizado 12-10-2026").
- Cambio: Activación automática de la Normativa DTE 2.0 después de actualizar.
- Descripción: Al iniciar el sistema tras una actualización se verifican y activan las fases pendientes de la Normativa DTE 2.0 para las empresas que emiten DTE, solicitando el distrito del emisor si aún no está configurado.
- Cambio: Nuevos botones en el panel de Contabilidad de ContaPortable Avanzado.
- Descripción: Se agregan los accesos Contabilizar Planilla, Documentos Contables y Actualizar Catálogo en la barra de herramientas del panel de Contabilidad.

---

## 2026-10-09

### 📝 Nuevas Características
- Cambio: Bloqueo de casillas de impuestos según el tipo de DTE.
- Descripción: La casilla de Retención de Renta solo se habilita en la Factura de Sujeto Excluido; en la Factura de Sujeto Excluido se bloquean IVA, Exento, No sujeto y otros impuestos, y en el Comprobante de Donación se bloquean IVA, Exento y Renta.
- Cambio: Número de documento sin guion en Factura de Sujeto Excluido.
- Descripción: Conforme a la validación vigente del Ministerio de Hacienda, al transmitir una Factura de Sujeto Excluido con DUI el número de documento se envía sin guion.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Envío por correo del evento de invalidación con adjuntos personalizados.
- Descripción: Se corrige el error "La ruta o el nombre de archivo no es válido" al generar y enviar la representación gráfica y el JSON del evento de invalidación cuando hay adjuntos personalizados configurados.
- Cambio: Creación de quedans para proveedores del exterior.
- Descripción: Se corrige la omisión del quedan en el nodo de Proveedores Exterior y la asignación de su cuenta contable.
- Cambio: Contabilización desde Anexos.
- Descripción: Se ajusta la contabilización de documentos realizada desde el módulo de Anexos.

---

## 2026-10-08

### 📝 Nuevas Características
- Cambio: Asignación masiva de los campos de renta en anexos de compras y ventas a contribuyentes.
- Descripción: Se pueden asignar automáticamente y reemplazar de forma masiva el tipo de operación, tipo de ingreso, tipo de costo, sector y clasificación en el anexo de compras y en el anexo de ventas a contribuyentes.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Fecha del CFE en el libro de IVA de contribuyentes.
- Descripción: Se corrige la fecha que mostraba el libro de contribuyentes para los CFE importados desde el anexo de anulados.
- Cambio: Mensaje de error durante la actualización de la base de datos.
- Descripción: Se evita un mensaje de error que podía mostrarse al actualizar la estructura de datos después de instalar una nueva versión; el proceso se completa normalmente.

---

## 2026-10-07

### 📝 Nuevas Características
- Cambio: Datos de licencia y tipo de sistema en el actualizador.
- Descripción: El actualizador muestra los primeros 5 caracteres de la licencia (el resto oculto por seguridad) y la descripción del sistema instalado.
- Cambio: Recuperación del ejecutable del sistema al actualizar.
- Descripción: Si el ejecutable del sistema fue eliminado o renombrado, el actualizador lo vuelve a crear con el nombre correspondiente al sistema instalado.
- Cambio: Asignación masiva en el anexo de ventas a consumidor final.
- Descripción: Se agrega la asignación automática y el reemplazo masivo del tipo de operación y tipo de ingreso en el anexo de ventas a consumidor final, disponible desde el menú contextual.
- Cambio: Propuesta de traslado entre familias en requisiciones y devoluciones.
- Descripción: Se incorpora la propuesta de traslado de productos entre familias en el proceso de requisiciones y devoluciones.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Opciones disponibles para DTE en contingencia.
- Descripción: En las facturas en contingencia se habilitan las opciones de enviar el DTE y extraer el JSON, sin permitir eliminar el JSON.

---

## 2026-10-06

### 📝 Nuevas Características
- Cambio: Menú contextual para crear órdenes de gasto y de compra desde la referencia de depósitos.
- Descripción: Se reestructura el menú contextual del campo referencia en depósitos para crear órdenes de gasto (OG) y órdenes de compra (OC) directamente.
- Cambio: Funciones de INVFACT25 equiparadas con INVFACT2.
- Descripción: INVFACT25 habilita Informes, Planillas, Formas de Pago y Actualizar Catálogo igual que INVFACT2, con la diferencia de los retaceos.
- Cambio: Distrito para receptores del extranjero.
- Descripción: Se agrega el distrito "00" para departamentos y municipios de receptores del extranjero.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Doble descargo de inventario al relacionar Nota de Remisión.
- Descripción: Se evita el doble descargo de inventario al relacionar una Nota de Remisión con una Factura o un Comprobante de Crédito Fiscal (y viceversa), y se valida que los productos de inventario coincidan con el documento relacionado.
- Cambio: Total en la representación gráfica de la Nota de Débito.
- Descripción: El total de las representaciones gráficas incluidas por defecto para la Nota de Débito ahora descuenta la retención del 1%.
- Cambio: Botones de JSON en facturas en contingencia.
- Descripción: Se corrige el ocultamiento de los botones de JSON en facturas en contingencia y la información que quedaba al eliminar una factura sin sello.
- Cambio: Posición en la lista de cotizaciones.
- Descripción: El cursor y la lista ahora se ubican en la última cotización al refrescar o al seleccionar el nodo.
- Cambio: Botón de envío de vouchers en planillas.
- Descripción: El botón de envío de vouchers por correo se muestra únicamente cuando la función está activada en parámetros.

---

## 2026-10-05

### 📝 Nuevas Características
- Cambio: Envío de vouchers de planilla por correo electrónico.
- Descripción: Se pueden enviar los comprobantes de pago de planilla por correo de forma masiva o individual. La función se activa desde parámetros y tiene acceso directo en la barra de herramientas; al enviar se puede actualizar el correo del empleado en su ficha.
- Cambio: Mejoras al invalidar documentos.
- Descripción: Al importar un evento de invalidación que no trae su propio sello se conserva el sello del DTE invalidado, y al elaborar el quedan se informa el depósito relacionado solicitando una segunda confirmación.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Envío de correos en ConAgua.
- Descripción: Se corrige la columna de correo que no mostraba direcciones válidas, la falla en el reenvío masivo de facturas DTE y los mensajes de error al enviar correos; ahora se muestra el mensaje real del servicio de correo.
- Cambio: Bloqueo de la actualización por un componente del sistema.
- Descripción: Se evita que la actualización se detenga por restricciones de un componente de Windows utilizado por el sistema.
- Cambio: Margen en el reporte CLI12.
- Descripción: Se ajusta la posición de la fecha y hora en el reporte CLI12 para dejar margen inferior.

---

## 2026-10-01

### 📝 Nuevas Características
- Cambio: Importación de JSON: validar la declaración de IVA de un DTE invalidado.
- Descripción: Con la consulta de invalidaciones activada, hay una segunda opción en Parámetros: si Hacienda reporta un documento invalidado, el sistema pregunta si se invalida también en ContaPortable y, según la declaración de IVA del periodo, lo deja en cero o genera un documento en negativo.
- Cambio: Aviso de nuevas versiones en la bandeja del sistema.
- Descripción: Al iniciar ContaPortable se verifica si existe una versión más reciente; si la hay, se muestra un aviso y un ícono en la bandeja del sistema que abre el actualizador.
- Cambio: Validación de membresía en el actualizador.
- Descripción: Con la membresía inactiva, el actualizador muestra las versiones disponibles pero bloquea la instalación.

---

## 2026-09-29

### 📝 Nuevas Características
- Cambio: Importación de eventos de invalidación y retorno de DTE emitidos.
- Descripción: Al importar el JSON de DTE emitidos desde el resumen de ventas se incluyen los eventos de invalidación y de retorno, con manejo de documentos invalidados y flujos separados por parámetros para devoluciones, incluyendo quedans.
- Cambio: Consulta pública de DTE en ambiente de pruebas.
- Descripción: La consulta pública de DTE ahora también está disponible en ambiente de pruebas.
- Cambio: PIN de soporte desde el actualizador.
- Descripción: Si la membresía no aparece activa por no estar vinculada a la licencia, el actualizador muestra un enlace para generar un PIN de soporte.
- Cambio: Mejor compatibilidad del actualizador con antivirus.
- Descripción: El actualizador reintenta la instalación cuando el antivirus analiza los archivos y, si los bloquea, cancela de forma segura sin dejar el sistema a medio actualizar.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Importación de JSON de eventos.
- Descripción: Se corrige un error al importar el JSON de un evento.

---

## 2026-09-28

### 🐞 Corrección de Errores (Bugs)
- Cambio: Etiquetas de filtros en reportes de gastos.
- Descripción: Se corrigen las etiquetas de los filtros de códigos de cuentas en los reportes de gastos.

---

## 2026-09-25

### 🐞 Corrección de Errores (Bugs)
- Cambio: Importación de JSON de DTE incompletos en órdenes de gasto y compra.
- Descripción: Al importar DTE con campos incompletos enviados por algunos proveedores, se validan los campos requeridos para evitar errores.
- Cambio: Duplicación de líneas al invalidar con factura negativa.
- Descripción: Se evita la duplicación de líneas al confirmar la invalidación de un DTE de un periodo anterior mediante factura negativa.
- Cambio: Total en la representación gráfica de la Nota de Crédito.
- Descripción: El total de la representación gráfica de la Nota de Crédito ahora descuenta la retención del 1%, coincidiendo con el documento emitido.

---

## 2026-09-24

### 🐞 Corrección de Errores (Bugs)
- Cambio: Clientes con caracteres especiales en su código.
- Descripción: Se limpian caracteres especiales como el apóstrofe en el código de cliente generado automáticamente, evitando errores al seleccionar el cliente.

---

## 2026-09-23

### 📝 Nuevas Características
- Cambio: Agregar órdenes de compra y de gasto al crear depósitos.
- Descripción: Se agrega un menú contextual para incluir órdenes de compra y de gasto desde la creación de depósitos.
- Cambio: Catálogo de municipios versión 1.1 del Ministerio de Hacienda.
- Descripción: Se actualiza el catálogo de municipios publicado por el Ministerio de Hacienda, corrigiendo la transmisión con los municipios de Cabañas.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Importación de JSON con estructura anidada.
- Descripción: Se corrige la importación en órdenes de gasto de JSON con estructura anidada, como los emitidos por algunos facturadores.

---

## 2026-09-22

### 📝 Nuevas Características
- Cambio: Actualizador del sistema con validación de membresía y respaldos ZIP.
- Descripción: Se incorpora el nuevo actualizador con verificación de membresía, respaldos preventivos empaquetados en archivos ZIP y función de reversión de versiones sin afectar datos contables.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Tipografía en formato de impresión de partidas contables.
- Descripción: Se ajusta la fuente tipográfica en el formato de impresión de partidas contables para mejorar la legibilidad y presentación formal.

---

## 2026-09-21

### 📝 Nuevas Características
- Cambio: Reactivación de la gestión de Cuentas por Cobrar (CXC) en facturación.
- Descripción: Se reincorpora la opción de Gestionar CXC desde la emisión de facturas manteniendo la compatibilidad con la normativa DTE 2.0.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Visualización de resultados en reportes de proyectos y gastos.
- Descripción: Se soluciona el inconveniente en la versión INVFACT2 donde los reportes de proyectos y gastos no mostraban registros bajo ciertos filtros.

---

## 2026-09-18

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección de desbordamiento visual en listado de depósitos bancarios.
- Descripción: Se amplía la capacidad de la columna Total en la cuadrícula de depósitos bancarios para mostrar cifras elevadas sin presentar asteriscos por desbordamiento.

---

## 2026-09-17

### 📝 Nuevas Características
- Cambio: Canal de descarga de actualizaciones en repositorio optimizado.
- Descripción: Se añade compatibilidad de canales y optimización en la velocidad de descarga de paquetes de actualización del sistema.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección de valores nulos en reportes de bancos y gastos.
- Descripción: Se corrigen inconsistencias por campos NULL en la generación de los reportes Auxiliar de Bancos (BAN11) y Consolidado de Gastos (GAS12).
- Cambio: Validación de campos en generación de ajustes de inventario físico.
- Descripción: Se corrigen las variables al aplicar ajustes y devoluciones de documentos en el generador de inventario físico.
- Cambio: Corrección ortográfica en componente selector de fechas.
- Descripción: Se corrige la escritura del mes de septiembre en el control desplegable de selección de fechas de la interfaz.

---

## 2026-09-16

### 📝 Nuevas Características
- Cambio: Integración de verificación de membresía en el actualizador.
- Descripción: Se añade la verificación automática del estado de membresía para la descarga e instalación de actualizaciones del sistema.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Cálculo de totales e IVA en Órdenes de Gasto relacionadas a depósitos.
- Descripción: Se ajusta la lectura del total de cabecera en Órdenes de Gasto para calcular correctamente montos y saldos con IVA incluido al asociarlas en depósitos.
- Cambio: Depuración de valores nulos en reporte de salidas por cliente.
- Descripción: Se asegura la correcta sustitución de valores nulos en consultas del reporte de salidas de inventario por cliente.

---

## 2026-09-09

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección en libro de ventas al consumidor en Informes/Anexos.
- Descripción: Se soluciona el error de impresión en la variante 1 del libro de ventas a consumidor final dentro del módulo de anexos tributarios.

---

## 2026-09-08

### 📝 Nuevas Características
- Cambio: Inclusión de rango de documentos en partida diaria de ventas.
- Descripción: Se añade la visualización del rango correlativo de documentos involucrados al contabilizar partidas diarias de ventas.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección del reporte de salidas por cliente.
- Descripción: Se muestra el nombre de cliente para las requisiciones en el reporte, además de las observaciones que ya se incluían.
- Descripción: Se muestra el nombre de cliente para las requisiciones en el reporte, además de las observaciones que ya se incluían, y se incorpora vista previa y exportación adecuada a Excel.

---

## 2026-09-07

### 🐞 Corrección de Errores (Bugs)
- Cambio: Redondeo exacto en reportes de antigüedad de saldos.
- Descripción: Se ajusta el cálculo a dos decimales exactos en los reportes de antigüedad de saldos para eliminar residuos centesimales y evitar descuadres.
- Cambio: Contabilización independiente del anexo de percepción (Casilla 163).
- Descripción: Se define una ruta específica para que la partida única contable solo considere el 1% de percepción correspondiente, evitando duplicidades.

---

## 2026-09-04

### 📝 Nuevas Características
- Cambio: Alerta informativa en productos sin movimientos en catálogo.
- Descripción: Se incluye un mensaje de advertencia al usuario al intentar imprimir la ficha de un ítem que no cuenta con movimientos registrados.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Eliminación de duplicidad de facturas por contactos principales en CLI17.
- Descripción: Se corrige la consulta para evitar registros repetidos en el reporte de facturación y en su exportación a Excel cuando existen múltiples contactos asociados al cliente.
- Cambio: Precisión y prevención de desbordamiento numérico en órdenes de producción.
- Descripción: Se amplía la precisión del cálculo de costo en requisiciones originadas desde órdenes de producción para evitar desbordamientos numéricos.

---

## 2026-09-01

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección del error en contabilización de depósitos bancarios.
- Descripción: Se mejora la forma en que se contabilizan los depósitos bancarios en el sistema.
- Descripción: Se mejora la forma en que se contabilizan los depósitos bancarios en el sistema evitando inconsistencias de línea al generar la partida.
- Cambio: Ordenamiento de detalle de partida contable.
- Descripción: Se asegura que el ordenamiento de las líneas de detalle de la partida sea consistente al imprimir y consultar.

---

## 2026-08-31

### 🐞 Corrección de Errores (Bugs)
- Cambio: Preservación de descripciones ingresadas por el usuario en partidas contables.
- Descripción: Se corrige la sobreescritura de descripciones personalizadas en las líneas de detalle de las partidas.

---

## 2026-08-28

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección de ordenamiento de líneas de partida por secuencia.
- Descripción: Con esto se logra un orden correcto de las líneas de partida según su secuencia, mejorando la claridad y consistencia en los reportes y así mismo en la interfaz de partidas
- Descripción: Con esto se logra un orden correcto de las líneas de partida según su secuencia, mejorando la claridad y consistencia en los reportes y así mismo en la interfaz de partidas.

---

## 2026-08-27

### 📝 Nuevas Características
- Cambio: Consideración de eventos de retorno en saldo disponible de depósitos.
- Descripción: Se incorpora el evento de retorno en el cálculo de saldos disponibles y se añade la columna de número de documento en la pestaña de cargos.

---

## 2026-08-18

### 📝 Nuevas Características
- Cambio: Habilitación de Gestión de CXC en Factura Consumidor Final.
- Descripción: Se restablece el acceso directo a la gestión de Cuentas por Cobrar en conjunto con la normativa DTE 2.0.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Eliminación de total duplicado al pie del libro de compras.
- Descripción: Se remueve la fila repetida de totales en el pie de página de las tres variantes del reporte del libro de compras en informes.
- Cambio: Validación de códigos duplicados en documentos anulados.
- Descripción: Se optimiza la normalización y comparación de códigos reales para evitar falsos positivos por ceros o espacios vacíos.

---

## 2026-08-14

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección en generación de partida diaria de ventas por departamento.
- Descripción: Se subsana la discrepancia de saldos al generar partidas contables agrupadas por departamento bajo el parámetro CONTAFACTX.

---

## 2026-08-13

### 📝 Nuevas Características
- Cambio: Acceso directo al mantenimiento de formas de pago.
- Descripción: Se añade la opción para crear y configurar formas de pago directamente desde la pestaña de facturación.
- Cambio: Ampliación de descripción para libros de IVA en Excel.
- Descripción: Se incrementa el límite de caracteres en la columna de descripción al exportar libros de IVA a hojas de cálculo.
- Cambio: Adaptación de reportes de movimientos de inventario con códigos de generación.
- Descripción: Se adecuan los reportes INV32 e INV37 para soportar códigos de generación y exportación fidedigna a Excel.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección en reporte de retenciones de renta en planillas.
- Descripción: Se soluciona la falta de registros al imprimir el reporte consolidado de retenciones de renta.

---

## 2026-08-12

### 📝 Nuevas Características
- Cambio: Estandarización fiscal de reportes de libros de IVA.
- Descripción: Se incorpora dirección, NIT y leyenda de moneda de curso legal en los encabezados de los libros de IVA según los requerimientos de auditoría y administración tributaria.

---

## 2026-08-11

### 📝 Nuevas Características
- Cambio: Ampliación de espacios para nombres de empresas largos en reportes contables.
- Descripción: Se reestructuran los encabezados de la reportería contable para admitir razones sociales extensas sin truncamiento.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Ampliación de máscaras de impresión en libro de compras F07.
- Descripción: Se amplían los formatos numéricos en F07_21 para permitir cifras en el orden de millones sin cortes visuales.

---

## 2026-08-10

### 🐞 Corrección de Errores (Bugs)
- Cambio: Contabilización de Anticipo a Cuenta 2% en Documentos Contables de Liquidación (DCL).
- Descripción: Se corrige el descuadre de partida única asignando el mismo monto del anticipo tanto en el débito como en el crédito e identificando la cuenta de contrapartida adecuada.

---

## 2026-07-31

### 📝 Nuevas Características
- Cambio: Totales generales en resumen de entradas y salidas de inventario (INV35).
- Descripción: Se incorpora la fila de totalización al final del reporte de movimientos de inventario por código.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Tratamiento de notas de crédito en liquidación de IVA.
- Descripción: Se asegura que las notas de crédito resten adecuadamente las percepciones de IVA en el reporte de liquidación de impuestos.
- Cambio: Clasificación de importaciones gravadas de servicios en libro de compras.
- Descripción: Se corrigen las 3 variantes del libro de compras para reflejar los servicios gravados importados en su columna correspondiente en lugar de exentos.
- Cambio: Manejo contable de DTE invalidados en meses posteriores.
- Descripción: Los reportes de antigüedad y estados de cuenta reflejan los documentos invalidados fuera de período en negativo respetando los principios contables.
- Cambio: Prevención de movimientos huérfanos al eliminar partidas contables.
- Descripción: Se garantiza la limpieza íntegra de registros en auditoría al eliminar partidas en períodos autorizados.

---

## 2026-07-27

### 📝 Nuevas Características
- Cambio: Nueva interfaz de depósitos bancarios multidocumento.
- Descripción: Se optimiza la carga y visualización de saldos permitiendo asociar múltiples facturas a un único depósito.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Contabilización de retaceos en Quedans y cheques.
- Descripción: Se corrige la cuenta de contrapartida aplicada a retaceos al contabilizar quedans y notas de cargo.
- Cambio: Bucle de cálculo en techo de ISSS en planillas.
- Descripción: Se corrige la rutina de cálculo de deducciones del seguro social para que procese correctamente la nómina completa de colaboradores sin interrupciones.

---

## 2026-07-25

### 📝 Nuevas Características
- Cambio: Incorporación de eventos de retorno en reportes de inventario y clientes.
- Descripción: Se reflejan los eventos de retorno en los reportes de ventas, consultas de existencias de inventario y estados de cuenta.

---

## 2026-07-24

### 📝 Nuevas Características
- Cambio: Eventos de retorno en anexos de IVA y exportación CSV.
- Descripción: Se adaptan los generadores de CSV de ventas al consumidor y compras a sujetos excluidos para considerar los eventos de retorno.

---

## 2026-07-15

### 📝 Nuevas Características
- Cambio: Ampliación de código de generación y saldos en reportes INV32 e INV37.
- Descripción: Se otorga mayor espacio para los códigos de generación de DTE y se agregan columnas de saldo final exacto en exportaciones a Excel.

---

## 2026-07-13

### 📝 Nuevas Características
- Cambio: Búsqueda y salida de inventario por código de barras.
- Descripción: Se habilita la lectura de código de barras para agilizar el registro de requisiciones y mermas en inventario.
- Cambio: Información ampliada en reporte gerencial de vehículos.
- Descripción: Se totalizan los gastos y se incluyen columnas de observaciones y proyectos asociados en la exportación a Excel.

---

## 2026-07-06

### 📝 Nuevas Características
- Cambio: Configuración de cuenta para Anticipo a Cuenta 2% en ventas y compras.
- Descripción: Se añade la configuración contable del anticipo para su adecuada inclusión en la partida única automática.

---

## 2026-06-26

### 📝 Nuevas Características
- Cambio: Filtro por familias en reportes de inventario.
- Descripción: Se agrega la opción para filtrar reportes de inventario tanto por código individual como por familia de productos.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Inclusión de comisiones en cálculo de vacaciones ordinales.
- Descripción: Se ajusta el cálculo de la prestación de vacaciones en planilla para considerar comisiones conforme a la legislación laboral.

---

## 2026-06-24

### 📝 Nuevas Características
- Cambio: Edición directa en cuadrícula de catálogo de inventario.
- Descripción: Se permite modificar nombres y datos de ítems directamente desde la tabla con guardado selectivo y registro en bitácora.
- Cambio: Precisión decimal ampliada en Órdenes de Gasto.
- Descripción: Se habilitan hasta 6 decimales en detalles de órdenes de gasto para costeo de alta precisión.

---

## 2026-06-19

### 📝 Nuevas Características
- Cambio: Tipo de requisición para merma y pérdida de inventario.
- Descripción: Se crea un tipo de movimiento dedicado a mermas con reportería propia e impacto en los costos del sistema.

---

## 2026-06-15

### 🐞 Corrección de Errores (Bugs)
- Cambio: Corrección de autocompletado en nombre legal de clientes.
- Descripción: Se evita que el nombre legal sea reemplazado indebidamente al cambiar de pestañas en la ficha del cliente.
- Cambio: Saldo inicial y consolidación en movimientos de proveedores (PROV11).
- Descripción: Se ajusta el cálculo de saldos iniciales en el reporte de proveedores para conciliar correctamente abonos y cargos en Excel.

---

## 2026-05-25

### 📝 Nuevas Características
- Cambio: Teléfono personalizado en avisos de cobro por correo.
- Descripción: Se permite configurar un número de contacto específico para las notificaciones de cobro enviadas a clientes.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Formato de impresión de quedan compacto.
- Descripción: Se optimiza el diseño del quedan para reducir el espacio impreso y mantener los encabezados en todas las páginas.

---

## 2026-05-20

### 🐞 Corrección de Errores (Bugs)
- Cambio: Restricción de creación de partidas en períodos cerrados.
- Descripción: Se asegura que el bloqueo de períodos contables únicamente restrinja nuevos registros sin interferir en consultas históricas.

---

## 2026-05-15

### 📝 Nuevas Características
- Cambio: Importación de planillas para informe F14 de retenciones de renta.
- Descripción: Se clasifica automáticamente el código de ingreso y deducciones sociales al importar nóminas hacia el informe tributario F14.

---

## 2026-05-04

### 📝 Nuevas Características
- Cambio: Módulo integral de gestión de familias de inventario.
- Descripción: Se implementa la creación, modificación y eliminación segura de familias de inventario desde el árbol visual, con auditoría y bitácora completa.
- Cambio: Reporte de productos vendidos agrupados por familia (CLI1I).
- Descripción: Se incorpora el nuevo reporte de ventas por familia de productos en la categoría de movimientos de clientes.

### 🐞 Corrección de Errores (Bugs)
- Cambio: Asignación de porcentaje de vacaciones en ficha de empleado.
- Descripción: Se subsana el error que registraba el porcentaje de vacaciones como una línea de ingreso adicional.

---

## Nota importante:

Por favor estar pendiente de los canales oficiales de ContaPortable, para verificar nuevos cambios.
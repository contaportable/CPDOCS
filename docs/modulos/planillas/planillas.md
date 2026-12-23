# Documentación - Módulo de Planillas

!!! tip " **Módulo de Planillas**"
    ``` mermaid
    graph TD
      A[Índice de contenidos]:::root

      subgraph "Subcategorías"
        B[1. Interfaz principal de planillas]
        C[2. Funciones y características generales]
        D[3. Cuadratura y cálculo de ISSS]
        E[4. Planilla quincena 25]
        F[5. Exportación a CSV de pago]
        G[6. Vacaciones y aguinaldo]
        H[7. Ficha de empleado]
        I[8. Reportes de nómina]
        J[9. Segmentación de AFP en el catálogo de cuentas]
        K[10. Eliminar todos los registros de una pestaña]
        L[11. Listado de empleados]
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

    click B "#1-interfaz-principal-de-planillas" "Ir a Interfaz principal de planillas"
    click C "#2-funciones-y-caracteristicas-generales" "Ir a funciones generales"
    click D "#3-cuadratura-y-calculo-de-isss" "Ir a cálculo de ISSS"
    click E "#4-planilla-quincena-25" "Ir a planilla quincena 25"
    click F "#5-exportacion-a-csv-de-pago" "Ir a Exportación a CSV de pago"
    click G "#6-vacaciones-y-aguinaldo" "Ir a vacaciones y aguinaldo"
    click H "#7-ficha-de-empleado" "Ir a ficha de empleado"
    click I "#8-reportes-de-nomina" "Ir a reportes de nómina"
    click J "#9-segmentacion-de-afp-en-el-catalogo-de-cuentas" "Ir a segmentación de AFP"
    ```
---

## 🖥️ 1. Interfaz principal de planillas

!!! abstract "Interfaz principal de planillas"

    El módulo de planillas permite gestionar todos los aspectos relacionados con el pago de sus empleados. Desde este menú principal se puede acceder a las diferentes funcionalidades del módulo.

    ![Interfaz principal de planillas](../../assets/Planillas/PLN-Main-menu.png){ .align=center }

### 🖥️ Barra superior de la planilla <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

!!! note "Qué muestra la barra"
    La barra superior indica el **número de la planilla**, su **periodo** (fecha inicial y fecha final) y si está **Abierta** o **Finalizada**. Se actualiza al abrir, crear o guardar la planilla.

!!! tip "Mensajes temporales"
    Cuando el sistema informa algo, por ejemplo «Se ha actualizado el sueldo del empleado», el mensaje ocupa el lugar de la barra durante **3 segundos** y luego vuelve a mostrarse la planilla. Así el mensaje y los datos de la planilla no se superponen.

    Las confirmaciones de **Eliminar todo** y de cerrar sin guardar también indican el periodo de la planilla.

### 📊 Resumen por concepto y contadores de las pestañas <span class="estado estado-nuevo" data-hasta="2027-03-23">Nuevo</span>

!!! note "Resumen por concepto"
    En **Datos Generales** hay un recuadro **Resumen por concepto (N empleados)** con los **sueldos**, las **vacaciones**, el **aguinaldo**, la **Quincena 25** y el **total a pagar** de la planilla que está en pantalla. Cada concepto suma solo si su casilla está marcada en la planilla. La Quincena 25 suma solo a los empleados que también están en la pestaña **Planilla**.

!!! tip "Contadores en las pestañas"
    Las pestañas muestran cuántos empleados tiene cada una: **Planilla (n)**, **Vacaciones (n)**, **Aguinaldo (n)** y **Quincena 25 (n)**. El resumen y los contadores se actualizan al abrir, calcular y guardar la planilla, al cambiar empleados y al cambiar una fecha o la casilla de la Quincena 25.

---

## 🧩 2. Funciones y características generales

!!! abstract "Características del módulo"

    El módulo de planillas de ContaPortable es una herramienta integral diseñada para facilitar la administración y el cálculo de la nómina de la empresa. Entre sus principales funciones se incluyen:

    - **Gestión de empleados:** Creación y mantenimiento de la ficha del empleado, control de salarios, cargos, departamentos, y porcentajes de cotización (ISSS, AFP, INPEP), y exportación del listado de empleados a Excel.
    - **Generación de planillas:** Creación de planillas quincenales, mensuales, vacacionales, o aguinaldos.
    - **Cálculo automático de retenciones:** Determinación automática de los descuentos de ley (ISSS, AFP, Impuesto sobre la Renta) basándose en las tablas y techos vigentes.
    - **Ingresos y deducciones:** Registro de horas extras, bonificaciones, viáticos, préstamos internos, y otras deducciones personalizadas.
    - **Emisión de boletas de pago:** Generación e impresión de boletas o recibos de pago para los empleados. La boleta, impresa y en el PDF que se envía por correo, muestra arriba a la izquierda el logo de la empresa configurado en **Parámetros > Logo reportes**; sin logo configurado se ve como antes.
    - **Reportes de nómina:** Emisión de resúmenes de planilla, listados para integración contable (F14) e importación de registros.

    ![Interfaz principal de planillas](../../assets/Planillas/PLN-Main-View-Salary.png){ .align=center }

    ![Gestión de empleados](../../assets/Planillas/PLN-Employee-Management.png){ .align=center }

    ![Ficha de empleado](../../assets/Planillas/PLN-Employee-Record.png){ .align=center }

    ![Registro de ingresos y deducciones](../../assets/Planillas/PLN-Incomes-Deductions.png){ .align=center }

    ![Emisión de boletas de pago](../../assets/Planillas/PLN-Payment-Voucher.png){ .align=center }

    ![Reportes de nómina](../../assets/Planillas/PLN-Payroll-Report.png){ .align=center }

---

## 🧮 3. Cuadratura y cálculo de ISSS

!!! abstract "Distribución del cálculo de deducciones para el ISSS"

    El sistema incluye un mecanismo para garantizar la **cuadratura de la retención del ISSS**, asegurando que los descuentos se apliquen correctamente a lo largo del mes y respetando el techo máximo mensual establecido por la ley.

    El cálculo y distribución se realiza de la siguiente manera al procesar planillas múltiples en un mismo mes (ej. Quincenales):

    - **Primera planilla (o inicio de mes):**
      Para evitar deducir la mayor parte (o la totalidad) del ISSS mensual en el primer pago a empleados con salarios altos, el sistema aplica un **techo proporcional**. Por ejemplo, si el periodo abarca 15 días, el límite máximo a descontar será proporcional a esos 15 días.
      *(Si el cálculo teórico supera este techo, se aplica el techo proporcional y el sistema registra la diferencia pendiente).*

    - **Segunda planilla (y planillas posteriores del mismo mes):**
      El sistema verifica el acumulado de ingresos y de ISSS retenido en las planillas previas del mismo mes. Se calcula el ISSS correcto basado en el total de ingresos del mes y se **ajusta al monto disponible real**.
      Esto permite que el sistema realice un ajuste automático (retroactivo) en las siguientes planillas, descontando la diferencia pendiente si la planilla anterior quedó por debajo del límite debido a la aplicación del techo proporcional.

    De esta manera, el descuento total del ISSS a fin de mes siempre cuadra con exactitud sobre el total de ingresos gravados, sin afectar desproporcionadamente la liquidez del empleado en la primera planilla.

    **Nota**: Se mostrará un mensaje descriptivo sobre los ajustes aplicados en cuanto a las deducciones de ISSS, para que el usuario pueda comprender como se realiza el ajuste.

    ![Mensaje explicativo sobre ajuste en el cálculo de deducción ISSS](../../assets/Planillas/PLN-ISSS-Calc-1.png){ .align=center }

!!! tip "Casos que conviene revisar"
    El techo proporcional contempla los **meses de 31 días**, las quincenas con salarios de **$1,000 o más** y el redondeo del monto retenido. Verifique además que el período de la planilla tenga sus fechas completas antes de calcular, ya que el techo proporcional se determina a partir de ellas.

!!! note "El techo mensual se aplica una sola vez por empleado"
    - Si un empleado tiene **más de una fila de ISSS activa** en su ficha, el techo mensual se aplica **una sola vez**, sobre la suma de sus tasas, y no por cada fila.
    - El acumulado de ISSS e ingresos del mes **considera todas las planillas del mismo mes**, no solo las de fecha inicial anterior a la que se está calculando. Si ya hay ISSS cobrado en otras planillas del mes, la planilla en cálculo no supera lo que todavía está disponible.

!!! note "Planilla solo de aguinaldo"
    Una planilla solo de aguinaldo (sin sueldo y sin calcular ISSS) ya no descuenta el ajuste mensual de ISSS de las planillas anteriores del mes. Antes podía cobrar hasta $15.00 a empleados que ya habían alcanzado el techo en la quincena previa, y eso reducía su Renta. El ajuste de la segunda quincena con salario sigue funcionando igual.

---

## 📅 4. Planilla Quincena 25

!!! abstract "Planilla Quincena 25"

    Esta opción permite acceder al módulo de **Planilla Quincena 25**, donde se podrá gestionar y calcular la planilla correspondiente a la segunda quincena del mes.

    Para más información, consulte la documentación detallada:

    - **[Ir a la documentación de Planilla Quincena 25 :material-arrow-right-bold-box-outline:](planillas_Q25.md){ .md-button }**

---

## 🏦 5. Exportación a CSV de Pago

!!! abstract "Generación de CSV de Pago"

    Para facilitar el proceso de pago de salarios por medio de plataformas bancarias, el módulo de planillas incorpora un **botón para generar un archivo CSV de pago**.

    Esta funcionalidad exporta los montos netos (después de las deducciones correspondientes) a pagar junto con la información bancaria de cada empleado (número de cuenta), en un formato estandarizado `.csv` que puede ser cargado directamente en el portal de la institución financiera para realizar las transferencias masivas.

    **Nota importante**: De momento solamente es posible generar el CSV de pago con una estructura para subir a la plataforma del Banco Agrícola.

    ![Ubicación del botón de generación de CSV de pago](../../assets/Planillas/PLN-Payment-CSV.png){ .align=center }

    ![Configuración de las columnas del CSV de pago](../../assets/Planillas/PLN-Payment-CSV-Headers.png){ .align=center }

    ![Resultado de la generación del CSV de pago](../../assets/Planillas/PLN-Payment-CSV-Notepad-Result.png){ .align=center }

---

## 🏖️ 6. Vacaciones y aguinaldo

!!! abstract "Cálculo de vacaciones y aguinaldo"

    - **Vacaciones con comisiones:** el cálculo de vacaciones considera las comisiones del empleado, de acuerdo con el **Artículo 182 del Código de Trabajo**.
    - **Porcentaje personalizado de vacaciones:** cuando se define un porcentaje distinto al de ley, el monto resultante se registra como vacación y no como un ingreso adicional del empleado.
    - **Aguinaldo exento:** el monto de aguinaldo se presenta con la máscara de **exento hasta $1,500**, conforme al tope legal vigente.
    - **Cálculo proporcional:** el cheque para calcular el aguinaldo y la Quincena 25 de forma proporcional se activa desde los [Parámetros Generales](../../Parametros/ParametrosGenerales.md).

### 🧮 Calcular Aguinaldos <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

!!! note "Configuración de aguinaldo de cada empleado"
    El botón **Calcular Aguinaldos** usa la configuración de aguinaldo del propio empleado. Antes podía tomar la configuración de otro empleado y dar montos que no correspondían.

    Al agregar un empleado que tiene un aguinaldo registrado como ingreso, el sistema usa la configuración de ese empleado y su tipo de salario correcto. Antes los montos salían muy bajos.

    ![Pestaña Aguinaldo con el Valor Cal calculado para cada empleado](../../assets/Planillas/PLN-Calcular-Aguinaldos.png){ .align=center }

### 🗓️ Fecha 1 del aguinaldo <span class="estado estado-nuevo" data-hasta="2027-01-31">Nuevo</span>

!!! note "Regla de un año de servicio"
    En la pestaña **Aguinaldo**, la celda **Fecha 1** no se puede editar cuando el empleado tiene **menos de un año** entre su fecha de ingreso y la **Fecha 2** de la fila (menos de 365 días). Con un año o más, **Fecha 1** sigue editable.

!!! example "Si intenta cambiar la Fecha 1 con menos de un año"
    1. Intente editar la celda **Fecha 1**. El sistema no permite el cambio y muestra un aviso con la fecha de ingreso del empleado.
    2. El aviso pregunta **¿Desea ir a la ficha del empleado ahora?**, con los botones **Sí** y **No**.
    3. Presione **Sí** para abrir la ficha del empleado. Presione **No** para cerrar el aviso sin cambiar nada.
    4. Cambie la fecha de ingreso en la ficha y ciérrela. Al cerrarla, la **Fecha 1** y el **Valor Cal** de la fila se actualizan con la nueva fecha de ingreso.

    Si la nueva fecha de ingreso ya cumple un año frente a la **Fecha 2**, la **Fecha 1** pasa al 12/12 del año anterior (por ejemplo **12/12/2025**), la celda vuelve a ser editable y el **Valor Cal** se calcula desde esa fecha.

    ![Aviso al intentar cambiar la Fecha 1 de un empleado con menos de un año](../../assets/Planillas/PLN-Aguinaldo-Fecha1-Aviso.png){ .align=center }

    ![Ficha de empleado con la Fecha de Ingreso que usa el aguinaldo](../../assets/Planillas/PLN-Aguinaldo-Ficha-Ingreso.png){ .align=center }

    ![Pestaña Aguinaldo con la Fecha 1 y el Valor Cal actualizados](../../assets/Planillas/PLN-Aguinaldo-Fecha1-Actualizada.png){ .align=center }

!!! tip "Cuando el empleado cumple un año"
    Si cambia la **Fecha 2** de la fila y el empleado ya cumple un año de servicio, la **Fecha 1** se habilita de nuevo.

---

## 🗂️ 7. Ficha de empleado

!!! abstract "Datos del empleado y plantilla de importación"

    La ficha de empleado registra, además de sus datos laborales:

    - **Correo electrónico** del empleado.
    - **Descripción** de la planilla, para anotar observaciones del período.

    ![Ficha de empleado con el campo de correo electrónico](../../assets/Planillas/PLN-Ficha-Empleado.png){ .align=center }

### 📥 Plantilla de importación de empleados

La plantilla para importar empleados de forma masiva incluye las columnas de **banco**, **fecha de nacimiento** y **correo electrónico**, además de los datos laborales.

!!! tip "Antes de importar"
    Verifique que la plantilla no contenga filas vacías intercaladas y que los encabezados coincidan con los de la plantilla oficial, ya que ambos elementos determinan cómo se leen los datos.

    ![Plantilla de importación de empleados](../../assets/Planillas/PLN-Plantilla-Importacion.png){ .align=center }

---

## 📊 8. Reportes de nómina

!!! abstract "Reportes y exportación"

    - **PLN12 y PLN22 — Deducciones de AFP:** los reportes agrupan las deducciones por AFP. Cuando los empleados alternan de AFP, cada AFP aparece en un solo grupo y ya no se repiten los grupos (por ejemplo, CONFÍA, CRECER, CONFÍA, CRECER...).
    - **PLN24 — Detalle de ingresos y egresos:** presenta el desglose de ingresos y egresos de la planilla del período.
    - **Exportación a Excel:** la exportación de las planillas incluye el **nombre de la empresa** y el **departamento** de cada empleado.

### 🔁 Estados de la planilla única

Sobre una planilla única puede **borrarla**, **restaurarla** y **declararla**, siguiendo los mismos estados de *en proceso*, *presentada* y *borrada* que utilizan los demás anexos del sistema.

Para los códigos de observación de la planilla única y la revisión antes de generar el CSV, vea [Planilla única: códigos de observación](planilla_unica_codigos.md).

---

## 🔗 9. Segmentación de AFP en el catálogo de cuentas

!!! abstract "Contabilización por AFP"

    El catálogo de cuentas contables permite **segmentar las cuentas por AFP**, de modo que las cotizaciones de **AFP Crecer** y **AFP Confía** se contabilicen cada una en su propia cuenta.

!!! tip "Revise la configuración antes de contabilizar"
    Si las cotizaciones de ambas AFP están llegando a la misma cuenta, revise la segmentación configurada en el catálogo de cuentas antes de ejecutar la [contabilización automática](../contabilidad/contabilizacion_automatica.md).

---

## 🗑️ 10. Eliminar todos los registros de una pestaña <span class="estado estado-nuevo" data-hasta="2027-01-31">Nuevo</span>

Cada pestaña de la planilla (**Planilla**, **Vacaciones**, **Aguinaldo** y **Quincena 25**) tiene el botón **Eliminar todo**. Sirve para vaciar la pestaña de una sola vez, sin eliminar empleado por empleado.

![Pestaña Planilla con el botón Eliminar todo junto a Eliminar](../../assets/Planillas/PLN-Eliminar-Todo-Boton.png){ .align=center }

!!! danger "Eliminación masiva"
    Al confirmar, se eliminan **todos** los registros de la pestaña. El mensaje de confirmación indica que, en la pestaña **Planilla**, también se eliminan las vacaciones, el aguinaldo y la Quincena 25 de esos empleados.

!!! example "Cómo vaciar una pestaña"
    1. Abra la pestaña que desea vaciar, por ejemplo **Planilla**.
    2. Presione **Eliminar todo**.
    3. Lea el mensaje de confirmación. La respuesta por defecto es **No**.
    4. Presione **Sí** para continuar.

    ![Mensaje de confirmación al presionar Eliminar todo en la pestaña Planilla](../../assets/Planillas/PLN-Eliminar-Todo.png){ .align=center }

!!! note "Resultado"
    Al vaciar la pestaña **Planilla**, los totales quedan en cero. Los botones **+ Agregar Empleado** y **- Eliminar Empleado** tienen el mismo nombre en todas las pestañas.

---

## 📋 11. Listado de empleados <span class="estado estado-nuevo" data-hasta="2027-03-31">Nuevo</span>

En **Archivos > Empleados** la barra superior muestra los botones **Nuevo**, **Abrir**, **Actualizar**, **Seleccionar** y **Exportar a Excel**, cada uno con su imagen. Al dejar el cursor sobre **Seleccionar** o **Exportar a Excel** aparece una breve descripción.

### 📤 Exportar a Excel

!!! abstract "Qué se exporta"
    El botón **Exportar a Excel** abre un menú con las opciones disponibles:

    - **Exportar lo que se ve (N):** los empleados del listado actual, respetando la carpeta (**Todos**, **Activo** o **Inactivo**), la pestaña de departamento, el texto del recuadro de búsqueda y el orden de la columna elegida.
    - **Exportar seleccionados (N):** solo los empleados marcados con la casilla de la primera columna. Si hay empleados marcados en otra carpeta o departamento, el menú muestra **Exportar seleccionados de esta vista** y **Exportar todos los seleccionados**.
    - **Exportar todos los empleados (N):** la lista completa, sin importar la carpeta, el departamento ni la búsqueda.

    Las opciones sin empleados aparecen deshabilitadas. El Excel contiene las columnas visibles del listado, en el mismo orden y con los mismos títulos. La casilla de selección no se exporta.

    Debajo del nombre de la empresa se indica qué se exportó:

    - Al exportar lo que se ve: por ejemplo, *Empleados: Activo - Departamento: Ventas*.
    - Al exportar seleccionados: *Empleados seleccionados*.
    - Al exportar todos los empleados: *Todos los empleados (sin filtros)*.

    ![Menú Exportar a Excel con las tres opciones y el número de empleados de cada una](../../assets/Planillas/PLN-Employee-Export-Menu.png){ .align=center }

!!! example "Cómo exportar solo algunos empleados"
    1. Marque la casilla de cada empleado que desea exportar. Con el botón **Seleccionar** puede marcar todos, ninguno o invertir la selección.
    2. Presione **Exportar a Excel** y elija **Exportar seleccionados**.
    3. El sistema indica cuántos empleados se exportarán. Presione **Sí** para continuar.
    4. Excel se abre con el listado. Guárdelo con el nombre y la ubicación que desee.

    ![Aviso que indica cuántos empleados seleccionados se exportarán](../../assets/Planillas/PLN-Employee-Export-Aviso.png){ .align=center }

!!! note "Formato del archivo"
    - El **Id**, el **DUI**, el **NIT** y el **ISSS** se exportan como texto, para conservar los ceros a la izquierda.
    - Las **fechas** se exportan como texto con el formato **dd/mm/aaaa**. Una fecha vacía queda como celda vacía.
    - El **sueldo nominal** se exporta como número, con formato `#,##0.00`.
    - Si no hay empleados para exportar, el sistema muestra un aviso y no abre Excel.

    ![Archivo de Excel con el listado de todos los empleados y la columna Estado](../../assets/Planillas/PLN-Employee-List-Excel.png){ .align=center }

### 🧾 Estado y NIT en el listado

!!! tip "Cambios en las columnas"
    - La columna **Estado** ahora muestra **Activo**, **Inactivo** o **Sin estado** en lugar de 1 o 2. Puede ordenar por esa columna.
    - La columna **NIT** se muestra completa; antes se cortaba a 10 caracteres.

    ![Listado de empleados con la columna Estado en Activo o Inactivo](../../assets/Planillas/PLN-Employee-List-Estado.png){ .align=center }

---

## ❓ Preguntas frecuentes

??? question "¿Por qué un concepto del resumen aparece en cero?"
    Porque su casilla no está marcada en la planilla: cada concepto (sueldos, vacaciones, aguinaldo y Quincena 25) suma solo si su casilla está marcada.

??? question "¿La Quincena 25 del resumen incluye a todos los empleados de su pestaña?"
    No. Suma solo a los empleados que también están en la pestaña Planilla; el contador de la pestaña Quincena 25 sí cuenta a todos los de esa pestaña.

??? question "¿Una planilla solo de aguinaldo descuenta el ISSS pendiente de la quincena anterior?"
    No. Si la planilla no tiene sueldo, no se aplica el ajuste mensual de ISSS de las planillas anteriores.

---

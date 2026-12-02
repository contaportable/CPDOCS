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

## 1. Interfaz principal de planillas

!!! abstract "Interfaz principal de planillas"

    El módulo de planillas permite gestionar todos los aspectos relacionados con el pago de sus empleados. Desde este menú principal se puede acceder a las diferentes funcionalidades del módulo.

    **![Interfaz principal de planillas](../../assets/Planillas/PLN-Main-menu.png){ align=left }**

---

## 2. Funciones y características generales

!!! abstract "Características del módulo"

    El módulo de planillas de ContaPortable es una herramienta integral diseñada para facilitar la administración y el cálculo de la nómina de la empresa. Entre sus principales funciones se incluyen:

    - **Gestión de empleados:** Creación y mantenimiento de la ficha del empleado, control de salarios, cargos, departamentos, y porcentajes de cotización (ISSS, AFP, INPEP).
    - **Generación de planillas:** Creación de planillas quincenales, mensuales, vacacionales, o aguinaldos.
    - **Cálculo automático de retenciones:** Determinación automática de los descuentos de ley (ISSS, AFP, Impuesto sobre la Renta) basándose en las tablas y techos vigentes.
    - **Ingresos y deducciones:** Registro de horas extras, bonificaciones, viáticos, préstamos internos, y otras deducciones personalizadas.
    - **Emisión de boletas de pago:** Generación e impresión de boletas o recibos de pago para los empleados.
    - **Reportes de nómina:** Emisión de resúmenes de planilla, listados para integración contable (F14) e importación de registros.

    <p style="text-align:center">
    *Interfaz principal de planillas*
    ![Interfaz principal de planillas](../../assets/Planillas/PLN-Main-View-Salary.png) <br><br>
    *Gestión de empleados*
    ![Gestión de empleados](../../assets/Planillas/PLN-Employee-Management.png) <br>
    ![Ficha de empleado](../../assets/Planillas/PLN-Employee-Record.png) <br><br>
    *Registro de ingresos y deducciones*
    ![Registro de ingresos y deducciones](../../assets/Planillas/PLN-Incomes-Deductions.png) <br><br>
    *Emisión de boletas de pago*
    ![Emisión de boletas de pago](../../assets/Planillas/PLN-Payment-Voucher.png) <br><br>
    *Reportes de nómina*
    ![Reportes de nómina](../../assets/Planillas/PLN-Payroll-Report.png) <br>
    </p>
---

## 3. Cuadratura y cálculo de ISSS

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

    <p style="text-align:center">
    *Mensaje explicativo sobre ajuste en el cálculo de deducción ISSS*
    ![Mensaje sobre ajuste en el cálculo de deducción ISSS](../../assets/Planillas/PLN-ISSS-Calc-1.png)
    </p>

!!! tip "Casos que conviene revisar"
    El techo proporcional contempla los **meses de 31 días**, las quincenas con salarios de **$1,000 o más** y el redondeo del monto retenido. Verifique además que el período de la planilla tenga sus fechas completas antes de calcular, ya que el techo proporcional se determina a partir de ellas.

!!! note "El techo mensual se aplica una sola vez por empleado"
    - Si un empleado tiene **más de una fila de ISSS activa** en su ficha, el techo mensual se aplica **una sola vez**, sobre la suma de sus tasas, y no por cada fila.
    - El acumulado de ISSS e ingresos del mes **considera todas las planillas del mismo mes**, no solo las de fecha inicial anterior a la que se está calculando. Si ya hay ISSS cobrado en otras planillas del mes, la planilla en cálculo no supera lo que todavía está disponible.

---

## 4. Planilla Quincena 25

!!! abstract "Planilla Quincena 25"

    Esta opción permite acceder al módulo de **Planilla Quincena 25**, donde se podrá gestionar y calcular la planilla correspondiente a la segunda quincena del mes.

    Para más información, consulte la documentación detallada: 
    
    - **[Ir a la documentación de Planilla Quincena 25 :material-arrow-right-bold-box-outline:](planillas_Q25.md){ .md-button }**

---

## 5. Exportación a CSV de Pago

!!! abstract "Generación de CSV de Pago"

    Para facilitar el proceso de pago de salarios por medio de plataformas bancarias, el módulo de planillas incorpora un **botón para generar un archivo CSV de pago**.
    
    Esta funcionalidad exporta los montos netos (después de las deducciones correspondientes) a pagar junto con la información bancaria de cada empleado (número de cuenta), en un formato estandarizado `.csv` que puede ser cargado directamente en el portal de la institución financiera para realizar las transferencias masivas.

    **Nota importante**: De momento solamente es posible generar el CSV de pago con una estructura para subir a la plataforma del Banco Agrícola.

    <p style="text-align:center">
    *Ubicación del botón de generación de CSV de pago*
    ![Generación de CSV de Pago](../../assets/Planillas/PLN-Payment-CSV.png){ align=center }

    *Configuración de las columnas del CSV de pago*
    ![Configuración de las columnas del CSV de Pago](../../assets/Planillas/PLN-Payment-CSV-Headers.png){ align=center }

    *Resultado de la generación del CSV de pago*
    ![Resultado de la generación del CSV de Pago](../../assets/Planillas/PLN-Payment-CSV-Notepad-Result.png){ align=center }
    </p>

---

## 6. Vacaciones y aguinaldo

!!! abstract "Cálculo de vacaciones y aguinaldo"

    - **Vacaciones con comisiones:** el cálculo de vacaciones considera las comisiones del empleado, de acuerdo con el **Artículo 182 del Código de Trabajo**.
    - **Porcentaje personalizado de vacaciones:** cuando se define un porcentaje distinto al de ley, el monto resultante se registra como vacación y no como un ingreso adicional del empleado.
    - **Aguinaldo exento:** el monto de aguinaldo se presenta con la máscara de **exento hasta $1,500**, conforme al tope legal vigente.
    - **Cálculo proporcional:** el cheque para calcular el aguinaldo y la Quincena 25 de forma proporcional se activa desde los [Parámetros Generales](../../Parametros/ParametrosGenerales.md).

---

## 7. Ficha de empleado

!!! abstract "Datos del empleado y plantilla de importación"

    La ficha de empleado registra, además de sus datos laborales:

    - **Correo electrónico** del empleado.
    - **Descripción** de la planilla, para anotar observaciones del período.

    <p style="text-align:center">
    *Ficha de empleado con sus datos de contacto*
    ![TODO: Insertar Imagen - Ficha de empleado con el campo de correo electrónico](../../assets/Planillas/PLN-Ficha-Empleado.png){ align=center }
    </p>

### Plantilla de importación de empleados

La plantilla para importar empleados de forma masiva incluye las columnas de **banco**, **fecha de nacimiento** y **correo electrónico**, además de los datos laborales.

!!! tip "Antes de importar"
    Verifique que la plantilla no contenga filas vacías intercaladas y que los encabezados coincidan con los de la plantilla oficial, ya que ambos elementos determinan cómo se leen los datos.

<p style="text-align:center">
*Plantilla de importación de empleados*
![TODO: Insertar Imagen - Plantilla de importación de empleados](../../assets/Planillas/PLN-Plantilla-Importacion.png){ align=center }
</p>

---

## 8. Reportes de nómina

!!! abstract "Reportes y exportación"

    - **PLN12 y PLN22 — Deducciones de AFP:** los reportes agrupan las deducciones por AFP. Cuando los empleados alternan de AFP, cada AFP aparece en un solo grupo y ya no se repiten los grupos (por ejemplo, CONFÍA, CRECER, CONFÍA, CRECER...).
    - **PLN24 — Detalle de ingresos y egresos:** presenta el desglose de ingresos y egresos de la planilla del período.
    - **Exportación a Excel:** la exportación de las planillas incluye el **nombre de la empresa** y el **departamento** de cada empleado.

<p style="text-align:center">
*Reporte PLN24 — Detalle de ingresos y egresos*
![TODO: Insertar Imagen - Reporte PLN24 de detalle de ingresos y egresos](../../assets/Planillas/PLN24-Detalle-Ingresos-Egresos.png){ align=center }
</p>

### Estados de la planilla única

Sobre una planilla única puede **borrarla**, **restaurarla** y **declararla**, siguiendo los mismos estados de *en proceso*, *presentada* y *borrada* que utilizan los demás anexos del sistema.

<p style="text-align:center">
*Opciones de borrado, restauración y declaración de la planilla única*
![TODO: Insertar Imagen - Opciones de estado de la planilla única](../../assets/Planillas/PLN-Estados-Planilla-Unica.png){ align=center }
</p>

---

## 9. Segmentación de AFP en el catálogo de cuentas

!!! abstract "Contabilización por AFP"

    El catálogo de cuentas contables permite **segmentar las cuentas por AFP**, de modo que las cotizaciones de **AFP Crecer** y **AFP Confía** se contabilicen cada una en su propia cuenta.

!!! tip "Revise la configuración antes de contabilizar"
    Si las cotizaciones de ambas AFP están llegando a la misma cuenta, revise la segmentación configurada en el catálogo de cuentas antes de ejecutar la [contabilización automática](../contabilidad/contabilizacion_automatica.md).

---

## 🗑️ 10. Eliminar todos los registros de una pestaña <span class="estado estado-nuevo" data-hasta="2027-01-31">Nuevo</span>

Cada pestaña de la planilla (**Planilla**, **Vacaciones**, **Aguinaldo** y **Quincena 25**) tiene el botón **Eliminar todo**. Sirve para vaciar la pestaña de una sola vez, sin eliminar empleado por empleado.

!!! danger "Eliminación masiva"
    Al confirmar, se eliminan **todos** los registros de la pestaña. El mensaje de confirmación indica que, en la pestaña **Planilla**, también se eliminan las vacaciones, el aguinaldo y la Quincena 25 de esos empleados.

!!! example "Cómo vaciar una pestaña"
    1. Abra la pestaña que desea vaciar, por ejemplo **Planilla**.
    2. Presione **Eliminar todo**.
    3. Lea el mensaje de confirmación. La respuesta por defecto es **No**.
    4. Presione **Sí** para continuar.

    ![Mensaje de confirmación al presionar Eliminar todo en la pestaña Planilla](../../assets/Planillas/PLN-Eliminar-Todo.png){ align=center }

!!! note "Resultado"
    Al vaciar la pestaña **Planilla**, los totales quedan en cero. Los botones **+ Agregar Empleado** y **- Eliminar Empleado** tienen el mismo nombre en todas las pestañas.

---

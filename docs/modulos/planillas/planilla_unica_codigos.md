# Planilla única: códigos de observación <span class="estado estado-nuevo" data-hasta="2027-01-31">Nuevo</span>

En la planilla única, cada empleado puede llevar hasta dos **códigos de observación**: **Codigo 1** y **Codigo 2**. Los códigos informan a la SSF la situación del empleado durante el período que se reporta.

!!! abstract "Qué encontrará en esta página"

    - La lista completa de códigos, del **00** al **23**.
    - Cómo se llenan **Codigo 1** y **Codigo 2**, al generar la planilla y al elegirlos a mano.
    - Qué pasa con los códigos al importar y exportar archivos CSV y Excel.
    - Cómo revisar la planilla antes de generar el CSV: barra de totales, filas que el SPU rechazaría y el botón **Ver observaciones SPU**.

## 📋 1. Lista de códigos

Los códigos disponibles en **Codigo 1** y **Codigo 2** son los siguientes:

| Código | Concepto | Aplica a |
|:---:|---|---|
| 00 | Vacío (no reporta observación) | Personas naturales y jurídicas |
| 01 | Sin cambios con respecto al mes anterior | Personas naturales y jurídicas |
| 02 | Pagos adicionales | Personas naturales y jurídicas |
| 03 | Aprendices | Personas naturales y jurídicas |
| 04 | Pensionado | Personas naturales y jurídicas |
| 05 | Licencia | Personas naturales y jurídicas |
| 06 | Incapacidad | Personas naturales y jurídicas |
| 07 | Retiro del trabajador de la empresa | Personas naturales y jurídicas |
| 08 | Ingreso o reingreso del trabajador | Personas naturales y jurídicas |
| 09 | Vacaciones | Personas naturales y jurídicas |
| 10 | Vacaciones más pagos adicionales | Personas naturales y jurídicas |
| 11 | Planillas catorcenales y semanales fraccionadas | Personas naturales y jurídicas |
| 12 | Cotizaciones patronales por subsidios del ISSS | Personas naturales y jurídicas |
| 13 | Cotizante al IPSFA | Personas naturales y jurídicas |
| 14 | Cotiza Bienestar Magisterial | Personas naturales y jurídicas |
| 15 | Régimen especial del sector doméstico | Personas naturales |
| 16 | Régimen especial de marino mercante | Personas jurídicas |
| 17 | Régimen especial de regidores | Personas jurídicas |
| 18 | Complemento de salario | Por confirmar |
| 19 | Retiro por fallecimiento del trabajador | Por confirmar |
| 20 | Vacaciones salario mixto | Por confirmar |
| 21 | Pagos adicionales y vacaciones salario mixto | Por confirmar |
| 22 | Pago de complemento por subsidio | Por confirmar |
| 23 | Trabajador independiente régimen general | Por confirmar |

!!! note "Códigos 18 a 23"
    Los códigos del 18 al 23 se toman del Manual del Usuario del Sistema de Planilla Única (SPU) 2023 de la SSF. Mientras no se confirme el alcance de cada uno, la columna **Aplica a** queda por confirmar. Los textos de los conceptos son los que aparecen en la lista del sistema.

## ⚙️ 2. Cómo se llenan Codigo 1 y Codigo 2

Al generar la planilla, el sistema llena **Codigo 1** y **Codigo 2** según los datos del empleado en el período:

- **01 Sin cambios:** es el valor por defecto cuando el empleado no tiene pagos adicionales, vacaciones ni incapacidad.
- **02 Pagos adicionales:** cuando el empleado tiene pago adicional.
- **09 Vacaciones:** cuando el empleado tiene monto de vacaciones.
- **10 Vacaciones más pagos adicionales:** cuando tiene vacaciones y pagos adicionales en el mismo período.
- **06 Incapacidad:** cuando el empleado tiene días de incapacidad. Este código pasa a **Codigo 1** y el código que tenía antes pasa a **Codigo 2**.

Los demás códigos, incluidos los del **18** al **23**, **no se asignan solos**. Para usarlos, seleccione el código a mano en la lista desplegable de **Codigo 1** o **Codigo 2**.

![Lista desplegable de Codigo 1 con los códigos 17 a 23](../../assets/Planillas/PLN-Unica-Codigo1-Lista.png){ .align=center }

![Lista desplegable de Codigo 2 con los códigos 17 a 23](../../assets/Planillas/PLN-Unica-Codigo2-Lista.png){ .align=center }

!!! tip "Revise los códigos antes de declarar"
    Después de generar la planilla, revise **Codigo 1** y **Codigo 2** de cada empleado. Si un código no corresponde a la situación del empleado, corríjalo antes de presentar la planilla.

## 📥 3. Importar y exportar

- **Exportar CSV:** el archivo muestra solo el **número** del código en las columnas de Codigo 1 y Codigo 2. Por ejemplo, `18` o `23`.
- **Exportar a Excel:** la columna de Codigo 1 y Codigo 2 muestra el **texto completo**, por ejemplo `18 Complemento de salario`.
- **Importar CSV:** el sistema busca el número del código en la lista y muestra su concepto. Si el número no existe en la lista, **el campo queda vacío y el sistema no avisa**. Revise las filas importadas antes de continuar.

![Archivo CSV de planilla única con el número del código 23 resaltado](../../assets/Planillas/PLN-Unica-CSV-Codigos.png){ .align=center }

!!! warning "Código no existente en la lista"
    Un código que no esté en la lista (por ejemplo el `24`) no se importa. Antes de presentar la planilla, compruebe que los códigos importados aparezcan en el grid.

## ✅ 4. Revisar la planilla antes de generar el CSV

Antes de generar el CSV, revise la planilla con las herramientas de esta sección. Los botones de la planilla única se reorganizaron y el botón **Imprimir**, que no realizaba ninguna acción, ya no aparece.

### 📊 Barra de totales

Debajo del detalle aparece una barra con el número de empleados, el total de salarios, los pagos adicionales y las vacaciones. La barra se actualiza al editar, agregar o eliminar líneas y al cargar un CSV. Las líneas eliminadas no se cuentan.

### 📥 Cargar un CSV

Al cargar un archivo, el sistema informa cuántos empleados se agregaron y el total de salarios. Si la planilla ya tenía empleados, el aviso le recuerda que revise si hay duplicados.

Los nombres con tilde o ñ se cargan bien, tanto si el CSV está en UTF-8 (el que genera el sistema) como en ANSI. Si un nombre ya se guardó dañado en una planilla anterior (por ejemplo `RODRÃ`), el sistema no lo corrige solo: escríbalo de nuevo en la línea.

### 🧪 Filas que el SPU rechazaría

El sistema revisa cada línea con las reglas de la guía del Sistema de Planilla Única (SPU) de la SSF y marca las que no las cumplen:

- La fila se pinta de **fondo rojo claro**.
- La barra de totales muestra **Con observaciones SPU: N**, con el número de filas marcadas.
- El botón **Ver observaciones SPU** lista cada fila con su documento, su nombre y el motivo del rechazo.

Marcar una fila no cambia ningún dato ni mueve la fila: es una ayuda para corregirla antes de generar el CSV. Si no hay filas marcadas, el botón informa que no hay líneas que el SPU rechace según las reglas de la guía.

Las reglas que se revisan son:

| Campo | Regla |
|---|---|
| NIT del empleador | 9 o 14 números, sin guiones |
| Número patronal | Solo números |
| Período | Formato mmaaaa, con mes de 01 a 12 |
| Correlativo de centro de trabajo | No puede estar vacío |
| Documento del trabajador | No puede estar vacío ni tener guiones |
| Tipo de documento | 01 a 04 |
| Afiliación al ISSS | Solo números |
| Primer nombre y primer apellido | No pueden estar vacíos |
| Salario | Mayor que cero |
| Días y horas | Mayores que cero |
| Codigo 1 y Codigo 2 | Dos dígitos del 00 al 23; el campo vacío no es válido |
| Pago adicional | Debe ser cero, salvo con los códigos 02, 10 y 21 |
| Vacaciones (monto y días) | Deben ser cero, salvo con los códigos 09, 10, 20 y 21 |
| Institución previsional | Debe estar vacía con los códigos 13, 15 y 23. Con los demás códigos debe ser COF, MAX, ISP o ISS |

!!! note "Alcance de la revisión"
    La revisión no reemplaza la validación oficial del SPU. Algunas situaciones no se marcan, por ejemplo un código 02, 10 o 21 con pago adicional en cero. Revise también la planilla en el SPU antes de presentarla.

### 📄 Generar el CSV

Al generar el CSV, el sistema indica dónde quedó el archivo y el número de empleados que contiene. Luego pregunta:

- **Sí:** abre el archivo en el Bloc de notas.
- **No:** abre la carpeta donde se guardó el archivo.
- **Cancelar:** cierra el mensaje sin abrir nada.

Si cancela la ventana para elegir dónde guardar, no se abre ningún programa. Si el archivo está abierto en otro programa, por ejemplo en Excel, el sistema avisa de que no se pudo crear y le pide cerrarlo.

---

Para la planilla única en general, vea [Estados de la planilla única](planillas.md#estados-de-la-planilla-unica).

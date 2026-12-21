<!---
description: Guía corta del correlativo de cheques y notas de cargo en Egresos Bancarios de ContaPortable. El correlativo solo acepta números y el tipo se elige con la opción CH o NC.
--->

# 💸 Egresos bancarios — Correlativo de cheques y notas de cargo <span class="estado estado-nuevo" data-hasta="2027-01-15">Nuevo</span>

En **Egresos Bancarios** se registran los cheques y las notas de cargo de cada cuenta. Esta guía explica cómo se forma el correlativo de cada egreso y qué hacer si necesita cambiarlo.

---

## 📌 Introducción

!!! abstract "Correlativo del cheque o de la nota de cargo"
    Cada egreso tiene un correlativo formado por un prefijo y un número:

    - **CH** para un **Cheque**.
    - **NC** para una **Nota de Cargo**.

    El prefijo lo pone el sistema según la opción **CH** o **NC** que esté seleccionada. En el campo del correlativo usted solo escribe el número.

---

## 📦 Antes de empezar

!!! info "Requisitos"
    - La **cuenta bancaria** y su **chequera** deben estar creadas. Si no lo están, revise [Gestión de bancos, cuentas y chequeras](mantenimiento_bancos_cuentas_chequeras.md).
    - Decida si va a registrar un **Cheque** o una **Nota de Cargo** antes de presionar **Agregar**.

---

## 📚 Uso

### 🔢 Elegir el tipo y escribir el correlativo

!!! example "Paso a paso"
    1. Abra **Archivos** > **Egresos Bancarios** y seleccione la cuenta en el árbol de la izquierda.
    2. En la parte superior, marque **CH** para un cheque o **NC** para una nota de cargo.
    3. Presione **Agregar**. La ventana **Cheque/Nota de Cargo** propone el siguiente correlativo, por ejemplo **CH00000002**.
    4. Si necesita otro número, escríbalo en el campo **CH/NC** usando **solo números**. El sistema antepone **CH** o **NC** según la opción que marcó.
    5. Complete **A favor de**, **Descripción** y el detalle, y presione **Guardar**.

### ⚠️ Si escribe letras en el correlativo

!!! warning "El correlativo solo acepta números"
    Si escribe letras en el campo **CH/NC**, por ejemplo **NCCH0000000** o **CHNC0000000**, el valor no se guarda y aparece este aviso:

    > Para cambiar el correlativo, ingrese únicamente números. Si desea registrar un Cheque o una Nota de Cargo, selecciónelo en la opción CH o NC.

    Presione **Aceptar**, escriba solo el número y, si lo que quería era cambiar el tipo de egreso, marque **CH** o **NC** en la parte superior.

    ![Aviso «Cheques / NC» que indica que el correlativo solo acepta números y que el tipo se elige con la opción CH o NC](../../assets/Bancos/egresos_bancarios/paso_01.png){ .align=center }

??? note "Por qué se agregó esta validación"
    Antes, si se marcaba **NC** y en el correlativo se escribía **CH** seguido del número del cheque, el sistema conservaba el prefijo **NC** y guardaba correlativos combinados como **NCCH000000**. También pasaba lo contrario con **CH** y **NC**. Esos correlativos no identifican bien el tipo de egreso.

    ![Ventana Cheque/Nota de Cargo con un correlativo combinado NCCH000000, guardado antes de la validación](../../assets/Bancos/egresos_bancarios/requerimiento_01.png){ .align=center }

---

## 📝 Historial de actualizaciones

??? note "Cambios recientes"
    - **15/12/2026**: el correlativo del cheque o de la nota de cargo solo acepta números. Con letras no se guarda y un aviso indica que el tipo se elige con la opción **CH** o **NC**. Al escribir solo números, el sistema antepone **CH** o **NC** según la opción marcada.

---

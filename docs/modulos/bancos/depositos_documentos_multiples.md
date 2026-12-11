<!---
description: Guía para registrar depósitos bancarios, aplicarles los documentos que compensan y registrar los cargos del banco en ContaPortable.
--->

# 💵 Depósitos bancarios <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

Un depósito bancario registra el dinero que entra a una cuenta. Con este módulo también aplica el depósito a los documentos que cubre, por ejemplo facturas a crédito de clientes.

!!! abstract "En esta guía aprenderá a"
    - Registrar un depósito con su fecha, su referencia y su monto.
    - Aplicar varios documentos pendientes en una sola operación.
    - Registrar los cargos que aplicó el banco, como comisiones o retenciones.
    - Guardar el depósito y corregir los avisos antes de hacerlo.

    ![Pantalla principal de depósitos bancarios](../../assets/Bancos/depositos/01_pantalla_principal.png){ align=center }

---

## 📌 Antes de empezar

!!! info "Requisitos"
    - La **cuenta bancaria** donde se recibió el depósito debe estar creada. Si no lo está, revise [Mantenimiento de bancos, cuentas y chequeras](mantenimiento_bancos_cuentas_chequeras.md).
    - Tenga a la mano la **boleta o referencia** del banco y el monto recibido.
    - Si el depósito compensa documentos, estos deben estar pendientes de pago en el sistema.

---

## 🚀 Registrar un depósito

!!! example "Paso a paso"
    1. Abra el módulo de **Depósitos bancarios**.
    2. Seleccione la **cuenta** donde se recibió el depósito.
    3. Presione **Nuevo**.
    4. Escriba la **fecha**, la **referencia** o número de boleta, y el **monto** total.
    5. Escriba una **descripción** si lo necesita.
    6. Presione **Buscar documentos** y seleccione los documentos que cubre el depósito.
    7. Si el banco cobró comisiones o retenciones, regístrelas en la sección de **cargos**.
    8. Revise el total y presione **Guardar**.

### 📝 Datos generales

Estos son los datos que debe completar al crear el depósito.

| Campo | Qué escribir |
| :--- | :--- |
| **Cuenta bancaria** | La cuenta donde se recibió el dinero. |
| **Fecha** | La fecha del movimiento en el banco. |
| **Referencia** | El número de boleta o de operación. Use un dato que pueda buscar después. |
| **Monto total** | El monto que recibió en la cuenta. |
| **Descripción** | Un texto que explique el depósito. Es opcional. |

![Cabecera y datos generales del depósito](../../assets/Bancos/depositos/02_cabecera_deposito.png){ align=center }

!!! tip "Sugerencias en la descripción"
    Al escribir en **Descripción**, el sistema muestra las descripciones que ya usó en depósitos anteriores de la cuenta.

    - Siga escribiendo para filtrar la lista. No distingue entre mayúsculas, minúsculas ni tildes.
    - Use las flechas **↑** y **↓** para recorrer la lista. Pulse **Enter** o **Tab** para elegir una. Pulse **Esc** para cerrarla.
    - Si necesita una descripción nueva, escríbala con normalidad.

---

### 📑 Aplicar los documentos

Aplique los documentos que cubre el depósito. Así el sistema sabe qué saldos quedaron pagados.

1. Presione **Buscar documentos**.
2. Revise el listado. Si es largo, cambie **Fecha desde** y **Fecha hasta**, o escriba un cliente en el filtro, y presione **Consultar**.
3. Seleccione los documentos que corresponden al depósito. Puede marcar varios a la vez.
4. Revise el **monto pendiente** y el **monto aplicado** de cada uno.

![Búsqueda y selección de documentos para el depósito](../../assets/Bancos/depositos/03_buscar_documentos.png){ align=center }

Después de seleccionarlos, el detalle muestra cada documento aplicado. Revise que cada línea corresponda al documento correcto.

![Detalle de abonos aplicados al depósito](../../assets/Bancos/depositos/04_detalle_abonos.png){ align=center }

!!! tip "Documento escrito y elegido en el buscador"
    Si escribe el número de un documento en una línea del detalle y luego lo elige en el buscador, el documento **reemplaza esa misma línea**. No queda una línea adicional.

!!! note "Documentos anulados"
    El buscador no muestra las ventas invalidadas con monto negativo. Tampoco permite agregar una venta invalidada al depósito.

!!! warning "Si el abono supera el saldo pendiente"
    El sistema revisa que el abono no supere el saldo del documento. Según la configuración de su empresa, puede:

    - **Ajustar el abono al saldo disponible**, con un aviso. Así no se registra un sobreabono.
    - **Pedir confirmación.** Si usted acepta, se registra el sobreabono y la autorización queda en la bitácora. Si no acepta, el abono se ajusta al saldo disponible.

    Quien administra el sistema define cuál de los dos comportamientos aplica con el parámetro **DEP_VALIDAR_SALDO_CXC** (vea [Parámetros generales](../../Parametros/ParametrosGenerales.md)).

### 🔁 Búsqueda con muchos documentos

La búsqueda es mucho más rápida que antes, sobre todo con períodos amplios. Mientras busca, la ventana **Buscando documentos...** muestra qué tipo de documento está leyendo y cuántos documentos ya tienen su saldo calculado.

![Ventana Buscar documentos con la leyenda Buscando documentos mientras carga la lista](../../assets/Bancos/depositos/07_buscando_documentos.png){ .align=center }

!!! note "Cancelar la búsqueda"
    Para detenerla, presione **Cancelar búsqueda**. También puede presionar **Esc** o la **X** de la ventana.

    Al cancelar aparece el aviso **Búsqueda cancelada**. Esa búsqueda no devuelve documentos, y puede buscar de nuevo cambiando el período o el tipo de documento.

### ➕ Crear una orden desde la referencia <span class="estado estado-nuevo" data-hasta="2027-01-31">Nuevo</span>

Si el depósito corresponde a una orden que todavía no existe, puede crearla desde la línea del depósito:

1. En el detalle del depósito, haga clic derecho sobre la columna **Referencia**.
2. Elija **Crear una Orden de Gasto (OG)** o **Crear una Orden de Compra (OC)**.

![Menú contextual de la referencia con las opciones para crear una OG o una OC](../../assets/Bancos/depositos/03_menu_contextual_referencia.png){ align=center }

La orden creada se agrega al detalle del depósito con su referencia.

---

### 💳 Forma de pago de cada línea

Cada línea del detalle tiene un botón **Pago**. Al presionarlo se abre el panel con la forma de pago de ese documento:

| Campo | Qué escribir |
| :--- | :--- |
| **Forma de pago** | Elija **Efectivo**, **Cheque**, **Transferencia**, **POS** o **Nota de Abono**. |
| **Referencia de pago** | Es opcional. Admite hasta **20 caracteres**. |
| **Banco** | Es opcional. |

Use **POS** para los cobros hechos con terminal POS. Banco y referencia son opcionales, igual que en las demás formas de pago.

![Panel de forma de pago de una línea del depósito, con POS seleccionado](../../assets/Bancos/depositos/08_forma_pago_pos.png){ align=center }

En la remesa del depósito, lo cobrado con POS aparece en la línea **Total POS**, que forma parte del **Total remesa**. Las formas **Nota de Abono** y **Transferencia** se muestran completas.

![Remesa con la línea Total POS](../../assets/Bancos/depositos/09_remesa_total_pos.png){ align=center }

---

### 🧾 Registrar los cargos del banco

Si el banco cobró una comisión, una retención u otro cargo en la misma operación, regístrelo en la sección de cargos. Así el depósito cuadra con lo que llegó realmente a la cuenta.

1. Escriba el monto de cada cargo.
2. Verifique que la suma de cargos y documentos aplicados concuerde con el depósito.

![Registro de cargos y deducciones del depósito](../../assets/Bancos/depositos/05_cargos_y_deducciones.png){ align=center }

---

### ✅ Guardar y validar

Antes de guardar, revise:

- Que el monto total del depósito sea el que recibió en el banco.
- Que los documentos aplicados estén asociados.
- Que los cargos, si existen, estén registrados.

!!! warning "El sistema no guarda con avisos pendientes"
    Si hay una inconsistencia en el detalle o en los datos generales, el sistema no guarda el depósito. Corrija el aviso y vuelva a presionar **Guardar**.

![Validación final antes de guardar el depósito](../../assets/Bancos/depositos/06_validacion_final.png){ align=center }

!!! warning "Abonos o cargos mayores al saldo del documento"
    Al guardar, el sistema revisa que ningún abono o cargo supere el saldo disponible de su documento. Solo revisa los documentos cuyo monto aumentó respecto a lo que ya estaba guardado. Las referencias que empiezan con **OI**, **OG**, **VT** o **IA** no se revisan.

    Lo que ocurre depende del parámetro **DEP_VALIDAR_SALDO_CXC**:

    - **SI**: el depósito no se guarda. El sistema muestra los documentos excedidos, con el monto registrado y el saldo disponible de cada uno (hasta 10; si son más, indica cuántos faltan). Corrija los montos y guarde de nuevo.
    - **NO**: el sistema pide confirmación con la lista de documentos. Si usted acepta, el depósito se guarda y la autorización queda registrada en la bitácora.

!!! tip "Montos con decimales"
    Puede escribir montos con hasta **6 decimales**. En el listado de depósitos, el total se muestra siempre con **2 decimales**.

---

## ❓ Problemas frecuentes

??? question "No puedo guardar el depósito"
    Revise los avisos que aparecen en pantalla. Lo más común es que no haya documentos aplicados, o que un abono o cargo supere el saldo disponible de su documento (vea **Guardar y validar**). Corríjalos y vuelva a guardar.

??? question "Un documento no aparece en el buscador"
    Revise **Fecha desde** y **Fecha hasta**. Si el aviso dice que no se encontraron documentos con saldo pendiente entre dos fechas, amplíe el período o cambie el tipo de documento.

    Además, el buscador no muestra las ventas invalidadas con monto negativo, y esas no se pueden aplicar al depósito.

---

## 🔗 Módulos relacionados

- [Mantenimiento de bancos, cuentas y chequeras](mantenimiento_bancos_cuentas_chequeras.md): crear y configurar las cuentas bancarias.
- [Conciliación bancaria](Conciliacionbancaria.md): comparar los depósitos con el estado de cuenta del banco.
- [Transferencias bancarias](transferenciasBancarias.md): mover dinero entre cuentas.
- [Gestión de clientes y Resumen de Facturas](../facturacion/gestion_clientes.md): los documentos que los depósitos pueden cubrir.

---

## 📝 Historial de actualizaciones

??? note "Cambios recientes"
    - **10/12/2026**: las formas de pago de cada línea incluyen **POS**, entre Transferencia y Nota de Abono, con banco y referencia opcionales. La referencia de pago admite hasta 20 caracteres. La remesa muestra la línea **Total POS**.
    - **08/12/2026**: al guardar se revisa que ningún abono o cargo supere el saldo disponible de su documento. Con el parámetro **DEP_VALIDAR_SALDO_CXC** en **SI** no se guarda y se listan los documentos excedidos; en **NO** se pide confirmación y queda registrado en la bitácora.
    - **08/12/2026**: guardar un depósito con muchos documentos y buscar documentos son mucho más rápidos. La búsqueda se puede cancelar, y el aviso sin resultados indica el período buscado.

---

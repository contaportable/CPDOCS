---
description: Guía de usuario del formulario de Clientes en ContaPortable — datos generales, gestión de contactos, validación de DUI/NIT y los dashboards disponibles en Resumen de Facturas.
---

# 👤 **Gestión de clientes y Resumen de Facturas**

Esta guía explica cómo administrar la información de los clientes desde su formulario de mantenimiento, cómo trabajar con los contactos asociados a cada cliente y qué opciones de consulta ofrece la pantalla de **Resumen de Facturas**.

!!! tip "¿Necesita dar de alta muchos clientes a la vez?"
    Para registrar clientes de forma masiva desde una plantilla de Excel, vea [Importar Clientes y Facturas desde plantilla Excel](importar_clientes_desde_plantilla.md).

## 📂 **1. Acceso al formulario de clientes**

Para abrir el mantenimiento de clientes:

1. En la barra de herramientas superior, haga clic en el panel **"Facturación"**.
2. Abra la opción de **Clientes**.
3. Revise el listado de clientes registrados, cree uno nuevo o modifique uno existente.

![TODO: Insertar Imagen - Acceso al formulario de clientes](../../assets/Facturacion/gestionClientes/01_acceso_clientes.png){ align=center }

## 🧑‍💼 **2. Formulario de mantenimiento**

El formulario reúne los datos generales del cliente, sus datos de compra y sus datos de facturación, organizados en nodos que puede recorrer sin salir de la pantalla.

![TODO: Insertar Imagen - Formulario de mantenimiento de clientes](../../assets/Facturacion/gestionClientes/02_formulario_cliente.png){ align=center }

!!! tip "Revisión previa al guardar"
    Confirme los datos tributarios del cliente antes de guardar, ya que se utilizan en la emisión de documentos y en los reportes de facturación.

## 📇 **3. Gestión de contactos**

Un cliente puede tener varios contactos asociados, por ejemplo para facturación, cobro o correspondencia general. Uno de ellos se marca como **contacto principal**.

Para administrar los contactos:

1. Abra el nodo de **contactos** dentro del formulario del cliente.
2. Agregue, modifique o elimine los contactos que necesite.
3. Marque el contacto que debe funcionar como **principal**.
4. Guarde los cambios.

![TODO: Insertar Imagen - Listado de contactos del cliente](../../assets/Facturacion/gestionClientes/03_contactos_cliente.png){ align=center }

!!! info "El contacto principal se traslada automáticamente"
    La información del contacto marcado como principal se traslada a los nodos de **datos de compra** y de **datos de facturación** del cliente, de modo que queda visible en el lugar donde se utiliza, sin tener que consultarla en la pestaña de contactos.

!!! warning "Formato de DUI y NIT"
    Los campos **DUI** y **NIT** del contacto se validan por formato. Si el dato no cumple el formato esperado, el sistema no permite guardar el registro hasta corregirlo.

## 📊 **4. Resumen de Facturas**

La pantalla de **Resumen de Facturas** muestra el listado de documentos emitidos y permite añadir **dashboards compuestos por widgets y gráficas**, para tener a la vista los indicadores de facturación sin salir del listado principal.

![TODO: Insertar Imagen - Dashboard de widgets y gráficas en Resumen de Facturas](../../assets/Facturacion/resumenFacturas/01_dashboard_resumen_facturas.png){ align=center }

### Ordenamiento y búsqueda

Para ordenar el listado:

1. Presione el botón **"Ordenar"**.
2. Seleccione la **orientación** del orden: ascendente o descendente.
3. Elija el campo por el cual desea ordenar.

![TODO: Insertar Imagen - Opción de ordenamiento en Resumen de Facturas](../../assets/Facturacion/resumenFacturas/02_ordenar_resumen_facturas.png){ align=center }

## 📌 **5. Buenas prácticas**

- Mantenga siempre un contacto marcado como **principal** por cliente: de él se toman los datos que aparecen en otros módulos, como el correo usado en los reportes de facturación.
- Verifique el formato de DUI y NIT al capturar un contacto nuevo, para evitar que la validación bloquee el guardado.
- Use los dashboards de Resumen de Facturas para monitoreo rápido, sin sustituir la revisión detallada desde los [reportes de clientes](../../Reports/categorias/clientes.md).
- Revise periódicamente los contactos de los clientes activos, para que los avisos de cobro lleguen al destinatario correcto.

## 🔗 **6. Páginas relacionadas**

- [Importar Clientes y Facturas desde plantilla Excel](importar_clientes_desde_plantilla.md)
- [Gestión de Cuentas por Cobrar (CXC)](gestion_cuentas_por_cobrar.md)
- [Reportes de clientes](../../Reports/categorias/clientes.md)
- [Gestión y envío de avisos de cobro](../../Reports/categorias/CLI1H.md)

# Facturación: verificación de invalidaciones en Hacienda al importar JSON

Al importar DTE emitidos, ContaPortable consulta en Hacienda, en segundo plano, si algún documento está invalidado, y muestra el avance en un registro en vivo.

---

## 📌 Introducción

!!! abstract "Registro «Verificación de invalidaciones en Hacienda»"
    Al importar el JSON de DTE emitidos desde el **Resumen de facturas** (botón **Importar Json**), si la consulta está activada, el sistema abre el registro **Verificación de invalidaciones en Hacienda** y consulta el estado de cada documento. Puede seguir trabajando mientras avanza; un aviso en la esquina muestra el progreso y le avisa al terminar.

    ![Registro en vivo de la verificación de invalidaciones](../../assets/Facturacion/verificacion_invalidaciones_hacienda/paso_01.png){ .align=center }

---

## ⚙️ Configuración

!!! note "Activar la consulta"
    En **Parámetros**, clasificación **Facturación**, hay una opción que activa la consulta de invalidaciones en Hacienda al importar el JSON de DTE emitidos. Viene **desactivada**; mientras lo esté, la importación funciona como siempre.

    Una segunda opción, complementaria, decide si un documento invalidado en Hacienda se invalida también en ContaPortable según el periodo de la declaración de IVA (ver más abajo). Solo tiene efecto con la primera activada.
    <!-- captura pendiente: pantalla de Parámetros con las dos opciones -->

---

## 🚀 Implementación

!!! info "Qué muestra el registro"
    - Avance («3 de 97 verificados») y tiempo estimado.
    - Contadores de **Vigentes**, **Invalidados**, **Por evento**, **Pendientes** y **Reintentos**.
    - **Ritmo actual**: si Hacienda pide esperar, el sistema espacia las consultas y las acelera poco a poco; así evita ser bloqueado.
    - **Registro de consultas** con hora, documento, resultado y detalle.

    ![Avance de 3 de 97 verificados](../../assets/Facturacion/verificacion_invalidaciones_hacienda/paso_02.png){ .align=center }

    ![Aviso de progreso en la esquina](../../assets/Facturacion/verificacion_invalidaciones_hacienda/paso_03.png){ .align=center }

!!! info "Al terminar"
    Se muestra la **Conciliación** (vigentes, invalidados, invalidados por evento, no encontrados y pendientes). Los documentos que queden sin verificar se avisan una vez por sesión al entrar al sistema y se consultan al volver a importar.

    ![Verificación completa con la conciliación](../../assets/Facturacion/verificacion_invalidaciones_hacienda/paso_04.png){ .align=center }

### 🧾 Invalidar también en el sistema según la declaración de IVA

!!! example "Con la segunda opción activada"
    Si Hacienda reporta un documento invalidado, el sistema pregunta si desea invalidarlo también en ContaPortable. Si responde que sí, puede preguntar si ya presentó la declaración de IVA del periodo y, según eso, deja el documento en cero o genera un documento en negativo con la fecha de la invalidación. Un evento de retorno invalidado se importa marcado como **INVALIDADO**.

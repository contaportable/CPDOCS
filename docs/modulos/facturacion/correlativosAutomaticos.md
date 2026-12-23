<!---
description: Documentación de la mejora en el flujo de validación de correlativos automáticos, incorporando la API de CPFOUNDATION como alternativa cuando la API principal falla o es bloqueada. Issue #559.
--->

# Creación de correlativos automáticos usando API propia de CP

El sistema ContaPortable incorpora un mecanismo de API propia para obtener la fecha actual y validar correlativos automáticos, optimizando el inicio del sistema en versiones recientes, se depreca el uso de APIS públicas de terceros, evitando bloqueos o fallos por disponibilidad que aumentaban el tiempo de inicio del sistema

---

## 📌 Introducción

!!! abstract "API Alternativa para Validación de Correlativos"
    Ante el reporte de usuarios que tenian problemas al iniciar el sistema por bloqueos en la API publica utilizada para validar la fecha actual y asi poder crear correlativos automaticos del año actual, automatizando el requerimiento de MH para reiniciar correlativos en cada año, por lo tanto se implementa la API propia de CP, con un flujo optimizado que evita solicitudes repetidas o innecesarias durante la misma sesión.

---

## ✨ Solución Implementada

!!! abstract "Descripción de la solución"
    Se implementan dos mejoras complementarias en el proceso de creación de correlativos automáticos: el primer mecanismo corresponde en utilizar la API propia de CP y una optimización en el flujo de consultas para reducir el número de solicitudes al servidor.

    Cuando el sistema detecte cambio de año, crea automáticamente los nuevos correlativos, sin pedir confirmación al usuario.

     ![CreacionCorrelativo "newAutocorrel"](../../assets/Facturacion/correlativos_automaticos/diagrama_flujo_api.png){.align=center}  

### 🔁 Al cambiar de año el correlativo vuelve a 1

!!! abstract "Reinicio automático por año"
    Al cambiar de año, ContaPortable crea solo los correlativos del año nuevo y la primera factura de cada tipo de documento vuelve a ser la número **1**. Si nunca se había elegido un tipo de numeración, a partir del cambio de año la numeración se lleva **por establecimiento**; en las instalaciones nuevas ese es el tipo por defecto.

    La **Serie** del correlativo ahora se lee «Est: M001 PntVta: P001», para distinguir los establecimientos que usan el mismo punto de venta.

    ![Correlativos del año nuevo con la serie Est y PntVta](../../assets/Facturacion/correlativos_automaticos/cambio_anio_01.png){.align=center}

??? note "Detalle"
    Aplica cuando el código de establecimiento empieza con una letra (por ejemplo M001). Para elegir otro tipo de numeración vea [Correlativos centralizados y por establecimiento](correlativos_por_establecimiento.md).

### ⚡ Optimización: consulta única por sesión

!!! note "Evitar consultas repetidas"
    El sistema realiza la consulta de fecha del servidor **una sola vez** al entrar al módulo de Facturación. Si la fecha ya fue obtenida en la sesión actual, no se repite la consulta, evitando un exceso de requests innecesarios a la API.

### 📅 Año correcto al validar los correlativos <span class="estado estado-actualizado" data-hasta="2027-03-23">Actualizado</span>

!!! note "Lectura del año desde internet"
    El servicio de internet que informa la fecha cambió su formato. ContaPortable ahora lee bien el año en el formato nuevo; antes podía tomar un año incorrecto (por ejemplo, 1, 2 o 6) al validar los correlativos del año nuevo.

    Además, si el año recibido no es válido (no tiene cuatro dígitos o no está entre 2000 y el año siguiente al del equipo), se usa el año que viene en la misma respuesta, sin volver a consultar. Si tampoco es válido, o no hay conexión, se sigue como siempre: se reintenta y, en último caso, se usa el año del equipo.

---

## ⚙️ Configuración Requerida

!!! note "Sin configuración adicional requerida"
    La API CP opera de forma automática, asi como la validación de creación de correlativos automáticos, para los usuarios que poseen el módulo de facturacion eléctronica.

---

## ❓ Preguntas frecuentes

??? question "¿Qué año usa el sistema si no hay internet al cambiar de año?"
    El año de la fecha del equipo. Conviene revisar que la fecha de Windows sea correcta.

??? question "¿Qué pasa si el servicio de internet devuelve un año extraño?"
    Se descarta: solo se acepta un año de cuatro dígitos entre 2000 y el año siguiente al del equipo. Si no es válido, se intenta con el otro dato de año de la misma respuesta y, si tampoco sirve, se sigue el flujo de error de siempre.

??? question "¿Tengo que crear a mano los correlativos del año nuevo?"
    No. Al cambiar de año se crean automáticamente y la primera factura de cada tipo de documento vuelve a ser la número 1.

---

## ☑️ Validaciones y Pruebas Realizadas 🧪

!!! info "Compilados validados"
    | Compilado | Contexto |
    | --------- | -------- |
    | **EXE_2026_02_17** | Test externo con cliente de implementación — ingreso al sistema confirmado sin retrasos. |

    ![TestCreacionCorrelativo "TestnewAutocorrel"](../../assets/Facturacion/correlativos_automaticos/test_consulta_fecha_02.png){.align=center}  

---

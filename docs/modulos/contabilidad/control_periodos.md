# ⚙️ **Control de cierre de períodos contables**

Este control ayuda a mantener la integridad del historial contable al impedir que se registren o modifiquen transacciones fuera del rango de años autorizado por la empresa y fuera de los meses que se hayan bloqueado. Se aplica a operaciones manuales, procesos por lote y a la generación de partidas resumen.

## 🛂 **1. ¿Qué permite este control?**

![Configuración — Control de períodos](../../assets/contabilidad/controlPeriodos/controlPeriodos_01_config.png){ align=center }

Con esta función puede:

1. Definir el período contable activo (año base para la operación diaria).
2. Autorizar un rango de años anteriores para operar.
3. Bloquear meses específicos de un año, sin cerrar el año completo.
4. Evitar la creación, modificación o eliminación de registros en periodos cerrados o no autorizados.
5. Registrar trazabilidad de activaciones, expiraciones y bloqueos.

!!! tip "Nivel de acceso"
    La configuración solo debe ser modificada por usuarios con permisos administrativos.

## 📄 **2. Acceso y configuración**

![Pantalla — Control de períodos](../../assets/contabilidad/controlPeriodos/controlPeriodos_02_pantalla.png){ align=center }

Pasos para revisar o ajustar la configuración:

1. Abra el módulo de Contabilidad.
2. Vaya a Partidas → Control de períodos.
3. Defina el `Período activo` y el `Rango permitido` (número de años anteriores).
4. Seleccione la duración de la política: `Temporal` (con fecha de expiración) o `Permanente`.
5. Guarde los cambios para que entren en vigor.

## 📊 **3. Parámetros principales**

![Parámetros — Control de períodos](../../assets/contabilidad/controlPeriodos/controlPeriodos_03_params.png){ align=center }

1. Período activo: año que se considera vigente para la operación.
2. Rango permitido: número de años anteriores permitidos (0 = solo periodo activo).
3. Duración: `PERMANENTE` o rango temporal con fecha de activación/expiración.
4. Fecha de activación / Fecha de expiración: opcionales, usadas para vigencia automática.

## 🗓️ **4. Bloqueo de meses específicos**

Además de limitar los años, puede bloquear **meses concretos de un año** sin cerrar el año completo. Es útil cuando un mes ya fue declarado o auditado y no debe modificarse, pero el resto del año sigue abierto.

![Meses bloqueados por año](../../assets/contabilidad/controlPeriodos/controlPeriodos_06_meses.png){ align=center }

Para bloquear meses:

1. Active el control con la casilla `Estado de Control` (la etiqueta cambia a `ACTIVO`).
2. En la sección `Meses bloqueados de AAAA`, elija el año en el selector de la derecha. Ese selector es independiente del `Período activo base`.
3. Marque los meses que desea bloquear. Con `Bloquear todos` marca los 12 meses del año elegido y con `Quitar bloqueos` los libera.
4. Si necesita bloquear meses de otro año, cambie el selector y márquelos. Los cambios de todos los años quedan pendientes, y se muestra `Cambios sin guardar`, hasta que pulse `Guardar y Aplicar`.
5. Revise el resumen bajo las casillas, que indica los meses bloqueados de cada año, por ejemplo `2025: Enero, Febrero, Julio.`
6. Pulse `Guardar y Aplicar`.

!!! info "Qué se bloquea"
    Un mes bloqueado vale solo para el año elegido: bloquear marzo de 2026 no bloquea marzo de 2025. Los meses bloqueados solo se aplican mientras el control esté `ACTIVO`; si lo desactiva, los meses quedan guardados pero dejan de bloquear. El bloqueo por años sigue funcionando igual.

!!! tip "Permiso necesario"
    Para ver habilitadas las casillas se requiere el permiso de Control de períodos. Sin él, la sección se muestra en solo lectura.

## 🚫 **5. Comportamiento al bloquear**

![Bloqueo — Ejemplo de mensaje](../../assets/contabilidad/controlPeriodos/controlPeriodos_04_block.png){ align=center }

Cuando una fecha está fuera del rango autorizado o dentro de un mes bloqueado, el sistema muestra un mensaje que indica el mes y dónde desbloquearlo. Por ejemplo: `Enero 2025 está bloqueado. Desmárcalo en Control de Periodos (requiere permiso CtrlPer) o contacta al administrador.`

![Bloqueo de un mes al crear una partida](../../assets/contabilidad/controlPeriodos/controlPeriodos_07_bloqueo_partida.png){ align=center }

El bloqueo aplica a crear, editar y eliminar:

1. En pantallas de edición: la acción de guardar queda bloqueada y la interfaz puede abrir únicamente en modo de lectura. (No permite modificar, eliminar ni crear registros nuevos).
2. En procesos masivos (importaciones, contabilizaciones por lote): el sistema valida cada registro y detiene el proceso o marca los documentos inválidos. En Contabilizar se valida el rango completo: si incluye un mes bloqueado, no se procesa.
3. En la generación de partidas resumen o anexos: se evita crear asientos inválidos y se informa al usuario.

## 📊 **6. Validación en procesos masivos**

![Procesos masivos — Validación](../../assets/contabilidad/controlPeriodos/controlPeriodos_05_mass.png){ align=center }

1. Las cargas y contabilizaciones por lotes validan fecha por registro antes de publicar.
2. Si algún registro está fuera del rango, el lote se detiene o se marca para revisión, según la pantalla.

## 📅 **7. Procedimiento si aparece un bloqueo (qué debe hacer el usuario)**

1. Lea el mensaje que indica la fecha y el motivo del bloqueo.
2. Verifique si la fecha del documento es correcta; corríjala si corresponde.
3. Si la fecha es correcta y necesita registrarse, solicite a un administrador apertura temporal, ampliación del rango o que desmarque el mes en Control de períodos.
4. Una vez corregido o autorizado, reintente la operación.

!!! tip "Recomendación"
    En solicitudes de excepción incluya: motivo, lista de documentos y rango de fechas requerido.

## 📌 **8. Recomendaciones de uso**

1. Revise la política activa al inicio de cada ejercicio.
2. Mantenga el `Rango permitido` lo más restrictivo posible salvo necesidad real.
3. Documente cambios y excepciones para auditoría interna.
4. Notifique a los usuarios operativos antes de cambios en el periodo activo.

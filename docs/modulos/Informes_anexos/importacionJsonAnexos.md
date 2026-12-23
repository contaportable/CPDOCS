<!---
description: Optimización del proceso de importación de archivos JSON en los anexos de ventas (contribuyentes y consumidor final). Reducción de tiempo de 3 minutos a 3 segundos en bases de datos con más de 25K registros; JSON incompletos completados con la firma electrónica.
--->

# Informes y Anexos — Optimización de Importación de JSON

El proceso de importación de archivos JSON en todos los anexos fue refactorizado para eliminar cuellos de botella causados por la acumulación de registros históricos en las tablas AJSON, reduciendo el tiempo de importación de 5 archivos de 3 minutos a 3 segundos para bases de datos con más de 25,000 registros.

---

## 📌 Introducción

!!! abstract "Optimización de importación de JSON en anexos de ventas"
    Se identificó que la importación de archivos JSON en los anexos de ventas (consumidor final y contribuyentes) se volvía cada vez más lenta con el tiempo, a medida que se acumulaban registros históricos en las tablas AJSON. La refactorización del proceso elimina estos cuellos de botella y normaliza el tiempo de importación independientemente del volumen histórico acumulado.

---

## 🎯 Objetivo

!!! info "Propósito"
    - Eliminar la lentitud en la importación de archivos JSON en los anexos de ventas.
    - Resolver el patrón de degradación progresiva donde la importación se vuelve más lenta con el tiempo y la acumulación de JSONs.
    - Mejorar la experiencia del usuario con una barra de progreso porcentual durante la importación.

---

## 🔍 Alcance

!!! note "Módulos y funciones afectadas"
    - **Módulo:** Informes y Anexos → Anexo de ventas contribuyentes / Anexo de ventas consumidor final
    - **Proceso afectado:** Importación de archivos JSON (DTE)
    - **Causa raíz:** Bases de datos con más de 25,000 registros históricos en una sola tabla AJSON generaban cuellos de botella severos
    - **Cambio de UX:** Sustitución de `progresBarWithGif` por `progresBarWithPorcentaje`

---

## 📋 Requerimiento Original

!!! example "Solicitud — Issue #649"
    **Origen:** Módulo de Informes / Anexos

    **Problema reportado:** La importación de 5 archivos JSON en el anexo de ventas consumidor final tardaba aproximadamente **3 minutos**, impactando directamente la operación del cliente.

    **Causa identificada:** La tabla `AJSON2025D` tenía **26,998 registros históricos** del año anterior. Con este volumen, el proceso de importación generaba cuellos de botella severos que se agravaban a medida que la tabla crecía.

    ![Interfaz de importación JSON — comportamiento original lento](../../assets/Informes_anexos/importacionJsonAnexos/reporte_lentitud_original.png){ align=center }

    ![Tabla AJSON con 26,998 registros históricos acumulados](../../assets/Informes_anexos/importacionJsonAnexos/tabla_ajson_registros.png){ align=center }

---

## ✨ Solución Implementada

!!! abstract "Descripción de la solución"
    Se refactorizó la importación de archivos JSON eliminando los cuellos de botella en la consulta a la base de datos. La optimización aplica tanto al anexo de ventas contribuyentes, consumidor final y demas anexos, y soluciona también el patrón de degradación progresiva con el tiempo.

### ⚡ Refactorización del proceso de importación

!!! note "Optimización del query de importación"
    El proceso de importación fue reescrito para evitar consultas ineficientes sobre las tablas AJSON con grandes volúmenes históricos. La solución:

    - Elimina los cuellos de botella generados por tablas con más de 25K registros.
    - Normaliza el tiempo de importación sin importar el volumen histórico acumulado.
    - Las pruebas se realizaron en la base de datos del cliente afectado y en la base de desarrollo.

    **Resultado:** importación de 5 DTEs pasa de **~3 minutos a ~3 segundos** en bases con muchos registros.

    ![Test con 258 facturas seleccionadas para el anexo consumidor final](../../assets/Informes_anexos/importacionJsonAnexos/test_258_facturas.png){ align=center }

    ![Test de tiempo: 5 DTEs — comparación antes y después (1)](../../assets/Informes_anexos/importacionJsonAnexos/test_5_dtes_tiempo_01.png){ align=center }

    ![Test de tiempo: 5 DTEs — comparación antes y después (2)](../../assets/Informes_anexos/importacionJsonAnexos/test_5_dtes_tiempo_02.png){ align=center }

### 📊 Mejora de UX — Barra de progreso porcentual

!!! note "Sustitución de barra de progreso animada por porcentual"
    - Durante la primera optimizacion se agrego como progress bar el gif de inicio del sistema.
      - posteriormente se reemplazó `progresBarWithGif` (GIF animado sin indicador de avance) por `progresBarWithPorcentaje` (barra con porcentaje de avance), proporcionando al usuario información precisa del progreso durante la importación.

    ![Cambio de barra de progreso: GIF → porcentual](../../assets/Informes_anexos/importacionJsonAnexos/cambio_progressbar.png){ align=center }

### ✍️ JSON incompleto: se completa con el documento aceptado por Hacienda <span class="estado estado-actualizado" data-hasta="2027-03-23">Actualizado</span>

!!! note "Documento de la firma electrónica"
    Si al JSON le faltan datos (por ejemplo, en el resumen o en el detalle), el sistema los completa con el documento aceptado por Hacienda que viene en la firma electrónica del mismo archivo y lo importa. En el resumen final de la importación aparece una observación: el JSON estaba incompleto, se completó automáticamente y se recomienda revisar el documento.

    Si no se puede completar, ese archivo **no se importa** y la observación indica los datos que faltan y el motivo (por ejemplo, que el archivo no trae firma electrónica o que la firma es de otro documento). Los demás archivos de la selección se importan normalmente.

### 📎 JSON que incluye una copia en PDF

!!! note "Importación sin demoras"
    Algunos emisores incluyen dentro del JSON una copia del documento en PDF. Antes, importar esos archivos podía tardar varios minutos y el sistema parecía congelado; ahora esa copia se ignora al leer el archivo y la importación tarda lo mismo que la de cualquier otro JSON.

---

## 🔄 Flujo Funcional

!!! example "Proceso de importación optimizado"

    === "1️⃣ Anexo ventas contribuyentes"
        1. Acceder al módulo de Informes → Anexo de ventas contribuyentes.
        2. Seleccionar los archivos JSON (DTE) a importar.
        3. La barra de progreso porcentual indica el avance en tiempo real.
        4. El tiempo de importación es consistente independientemente del volumen histórico en AJSON.

    === "2️⃣ Anexo ventas consumidor final"
        1. Acceder al módulo de Informes → Anexo de ventas consumidor final.
        2. Seleccionar los archivos JSON (DTE) a importar.
        3. La importación se completa en segundos incluso en bases de datos con más de 25K registros históricos.
        4. El archivo generado puede cargarse directamente en el Portal DGII.

---

## ❓ Preguntas frecuentes

??? question "¿Qué pasa si un JSON está incompleto?"
    Si su firma electrónica trae el documento aceptado por Hacienda, se completa con él y se importa, con una observación en el resumen final para que lo revise. Si no se puede completar, ese archivo no se importa y la observación indica los datos que faltan; solicite al emisor un JSON completo.

??? question "¿Se detiene toda la importación si un archivo está incompleto?"
    No. Solo se omite ese archivo; los demás de la selección se importan y el resumen final lista las observaciones de cada uno.

??? question "¿Por qué antes tardaba tanto un JSON que traía un PDF?"
    El archivo incluía una copia del documento en PDF que hacía muy lenta la lectura. Ahora esa copia se ignora y el JSON se importa en el tiempo normal.

---

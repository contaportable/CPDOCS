
# DTE Normativa V2 — Fase 1: Evento de Invalidación <span class="estado estado-actualizado" data-hasta="2026-12-31">Actualizado</span>

## 📌 Introducción

!!! abstract "Nuevo evento de invalidación"
    La Fase 1 de la implementación de la Normativa V2 introduce nuevos periodos para el evento de invalidación, ampliando los tiempos permitidos para invalidar un DTE según su tipo de documento.
    Nueva Representación Gráfica del evento de invalidación y envio del evento por email.

## ⚙️ Configuración

!!! note "Sin parametrización adicional"
    Activar fase1 desde el menu de instalación de implementación normativa v2

!!! tip "Activación automática"
    Si su empresa emite DTE, esta fase se activa automáticamente al terminar la actualización de ContaPortable o al iniciar el sistema. Consulte [Activación automática de la Normativa DTE 2.0](../actualizador/actualizador_contaportable.md#normativa-dte-20).

## 🚀 Implementación

!!! info "Exportación en PDF del evento de invalidación"
    El evento de invalidación (0810) genera su PDF al exportar los DTE desde el resumen de ventas. Antes se omitía sin aviso y el mensaje final lo contaba como exportado. Ahora solo se cuenta el PDF que existe en disco, y los documentos que fallan aparecen en observaciones con el motivo.

    ![Mensaje de éxito al exportar PDF de DTE con siete eventos de invalidación](../../assets/dteNormativaV2/Fase1_ExportarPDFEventosInvalidacion_01.png){ .align=center }

    ![Carpeta de exportación con los PDF y los JSON de los eventos de invalidación](../../assets/dteNormativaV2/Fase1_ExportarPDFEventosInvalidacion_02.png){ .align=center }


 ![FASE1](../../assets/dteNormativaV2/Fase1_DTENormv2.png){ width="480" align=center }

---

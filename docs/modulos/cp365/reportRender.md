---
description: Guía de la interfaz de filtros dinámicos para reportes en ContaPortable 365 y de los módulos que ya la utilizan.
---

# 🖨️ **Interfaz de filtros de reportes (ContaPortable 365)**

En **ContaPortable 365** la pantalla de filtros de un reporte se genera de forma dinámica a partir de la configuración de cada reporte, en lugar de usar un formulario fijo.

Si al abrir un reporte nota que la pantalla de filtros se ve distinta a la que conocía, es porque ese reporte ya utiliza esta interfaz. No se trata de un error.

## ☝️ **1. ¿Qué cambia para el usuario?**

La información que se le solicita para generar un reporte sigue siendo la misma: rango de fechas, clientes, bloques de códigos, departamento y demás filtros propios de cada reporte. Lo que cambia es la forma en que se presenta la pantalla.

![TODO: Insertar Imagen - Pantalla de filtros dinámicos de un reporte](../../assets/cp365/reportRender/01_pantalla_filtros.png){ align=center }

!!! tip "Los filtros conservan su significado"
    Un filtro de fechas, de clientes o de bloques de códigos pide exactamente la misma información que antes y produce el mismo resultado en el reporte. Puede seguir trabajando con los criterios que ya utiliza.

## 📦 **2. Módulos que ya usan esta interfaz**

| Módulo | Estado |
| ------ | ------ |
| [Gestión de Cuentas por Cobrar (CXC)](../facturacion/gestion_cuentas_por_cobrar.md) | Disponible |

Conforme se incorporen más reportes a esta interfaz, esta página se irá actualizando con el listado de módulos correspondiente.

## 📌 **3. Recomendaciones de uso**

- Si un reporte que antes tenía una pantalla de filtros distinta ahora se ve diferente, revise los campos disponibles antes de generarlo: son los mismos criterios, presentados de otra forma.
- Ante cualquier duda sobre un filtro en particular, consulte la descripción del reporte en su categoría dentro de [Reportes](../../Reports/reportes.md).

## 🔗 **4. Páginas relacionadas**

- [Gestión de Cuentas por Cobrar (CXC)](../facturacion/gestion_cuentas_por_cobrar.md)
- [Instalador de Módulos y Plugins](instaladorModulesCp365.md)

# Dashboard sobre cosecha de cacao

## Objetivo

Crear un panel de control (*dashboard*) interactivo para analizar datos de cosecha de cacao y apoyar la planificación agrícola.

## Datos

- `datos/cacao.csv`: Registro de cosechas.
- Columnas: `Lote`, `Fecha-cosecha`, `Mazorcas`, `Peso-baba` (kg).
- Período: enero-diciembre 2025.

## *Stack* preferido

- HTML + JavaScript vanilla (archivo único, sin *frameworks*).
- Chart.js para gráficos.
- CSS integrado en el HTML.
- Sin dependencias de npm ni *build tools*.

## Estilo visual

- Tema oscuro con tonos marrones/cacao (#d4a574, #8b7355, #1a1a2e).
- Diseño responsivo.
- Tarjetas con estadísticas clave arriba.
- Gráficos en rejilla (*grid*) debajo.

## Métricas requeridas

- Total de mazorcas y peso acumulado.
- Tasa promedio de conversión.
- Tendencia temporal (identificar meses pico).
- Correlación mazorcas vs peso.

## Convenciones

- Comentarios en español.
- Fechas en formato YYYY-MM-DD.
- Números con separador de miles.

## Flujo de trabajo

1. Antes de codificar, proponer estructura y métricas.
2. Implementar en iteraciones pequeñas.
3. Probar que el HTML se renderiza correctamente.
4. Documentar decisiones en este archivo.

## Decisiones de implementación

### Dashboard v1.0 (2025-12-31)

**Estructura:**

- Archivo único `index.html` (HTML + CSS + JS).
- Chart.js v4 desde CDN.
- Datos embebidos en JavaScript (27 registros).

**Métricas implementadas:**

- Total mazorcas: 24,901
- Peso total: 2,967.6 kg
- Tasa conversión: 119 g/mazorca
- Mes pico: Octubre (mayor producción)

**Gráficos:**

1. Tendencia temporal (línea dual con dos ejes Y).
2. Producción mensual (barras agrupadas).
3. Correlación mazorcas vs peso (scatter plot).
4. Tasa de conversión por lote (línea con área).

**Paleta de colores:**

- Fondo: #1a1a2e
- Acento: #d4a574
- Secundario: #8b7355

## Mejoras futuras (no implementar aún)

- Carga dinámica del CSV.
- Filtros interactivos por fecha.
- Proyecciones para 2026.
- Exportar reportes.

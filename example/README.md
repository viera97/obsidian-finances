# Ejemplo de uso

Esta carpeta muestra cómo queda el sistema en producción.

## Archivos

- **`Finances Index.md`** (en la raíz del vault) — Hub global con totales, desglose por mes y por categoría
- **`Finances/2026-06-11.md`** — Ejemplo de nota diaria con 3 gastos y 1 ingreso ficticios
- **`Finances/2026-06.md`** — Ejemplo de resumen mensual (renombrar a `YYYY-MM` real en producción)

## Datos ficticios

Los datos en estos archivos son **de ejemplo**, no reales:
- Sueldo: $1,500 (por Transferencia)
- Gastos: café $5.50 (Efectivo), almuerzo $12.00 (Tarjeta), bus $2.50 (Efectivo)

Con estos datos, el **balance por método de pago** muestra:
- Tarjetas / Transferencia: **$1,488.00** ($1,500 ingreso - $12 gasto)
- Efectivo: **-$8.00** (-$5.50 - $2.50)
- **Total: $1,480.00**

## Cómo usar este ejemplo

1. Copia el contenido de los archivos a tu vault en la misma estructura
2. Abre `Finances/2026-06-11.md` en Reading mode
3. Verás el panel **💰 Resumen** con los totales calculados
4. Abre `Finances Index.md` y verás:
   - Panel **💰 Resumen** con totales globales
   - Panel **💳 Balance actual** con el desglose por método
   - Sección **Gráficas** con 3 visualizaciones (distribución por categoría, gasto por día, balance por método)
5. Cambia cualquier monto → los totales y gráficas se actualizan automáticamente

## Estructura esperada

```
tu-vault/
├── Finances Index.md          ← (en la raíz, no dentro de Finances/)
└── Finances/
    ├── 2026-06.md             ← resumen del mes
    └── 2026-06-11.md          ← nota diaria
```

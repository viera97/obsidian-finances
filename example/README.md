# Ejemplo de uso

Esta carpeta muestra cómo queda el sistema en producción.

## Archivos

- **`Finances Index.md`** (en la raíz del vault) — Hub global con totales, desglose por mes y por categoría
- **`Finances/2026-06-11.md`** — Ejemplo de nota diaria con 3 gastos y 1 ingreso ficticios
- **`Finances/2026-06.md`** — Ejemplo de resumen mensual (renombrar a `YYYY-MM` real en producción)

## Datos ficticios

Los datos en estos archivos son **de ejemplo**, no reales:
- Sueldo: $1,500
- Gastos: café $5.50, almuerzo $12.00, bus $2.50

## Cómo usar este ejemplo

1. Copia el contenido de los archivos a tu vault en la misma estructura
2. Abre `Finances/2026-06-11.md` en Reading mode
3. Verás el panel **💰 Resumen** con los totales calculados
4. Cambia cualquier monto → el total se actualiza automáticamente

## Estructura esperada

```
tu-vault/
├── Finances Index.md          ← (en la raíz, no dentro de Finances/)
└── Finances/
    ├── 2026-06.md             ← resumen del mes
    └── 2026-06-11.md          ← nota diaria
```

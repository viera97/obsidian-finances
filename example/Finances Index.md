---
Date: 2026-06-11
Type: Index
tags:
  - Finances
  - Index
---

# Finances Index

> Hub global de finanzas. Resumen total, navegación a resúmenes mensuales y listado de notas diarias.

## Resumen global

```dataviewjs
function extractRows(pages, sectionName) {
    const rows = [];
    pages.forEach(p => {
        if (!p.file || !p.file.lists) return;
        const lists = Array.from(p.file.lists);
        for (let i = 0; i < lists.length; i++) {
            const item = lists[i];
            const subpath = (item.section && item.section.subpath) || item.section || "";
            if (subpath !== sectionName) continue;
            if (!item.task) continue;

            const subItems = [];
            for (let j = i + 1; j < lists.length; j++) {
                const sub = lists[j];
                const subSubpath = (sub.section && sub.section.subpath) || sub.section || "";
                if (subSubpath !== sectionName) break;
                if (sub.task) break;
                subItems.push(sub);
            }

            let monto, categoria, metodo, nota;
            subItems.forEach(s => {
                if (s.monto !== undefined) monto = Number(s.monto) || 0;
                if (s.Categoria !== undefined) categoria = s.Categoria;
                if (s.metodo !== undefined) metodo = s.metodo;
                if (s.nota !== undefined) nota = s.nota;
            });
            if (monto === undefined) continue;

            rows.push({
                monto, categoria, metodo, nota,
                texto: item.text || ""
            });
        }
    });
    return rows;
}

const pages = dv.pages('"Finances"')
    .where(p => p.tags && p.tags.includes("DailyExpense"))
    .array();

const totalGastos = extractRows(pages, "Gastos").reduce((a, b) => a + b.monto, 0);
const totalIngresos = extractRows(pages, "Ingresos").reduce((a, b) => a + b.monto, 0);

dv.table(
    ["Métrica", "Valor"],
    [
        ["Total ingresos", `$${totalIngresos.toFixed(2)}`],
        ["Total gastos", `$${totalGastos.toFixed(2)}`],
        ["Balance neto", `$${(totalIngresos - totalGastos).toFixed(2)}`],
        ["# Notas diarias", pages.length]
    ]
);
```

## Resumen mensual

```dataviewjs
const pages = dv.pages('"Finances"')
    .where(p => p.tags && p.tags.includes("DailyExpense"))
    .array();

const porMes = {};
pages.forEach(p => {
    const fecha = p.file.name;
    const mes = fecha.substring(0, 7);
    if (!porMes[mes]) porMes[mes] = { ingresos: 0, gastos: 0, notas: 0 };
    porMes[mes].notas += 1;
    if (!p.file.lists) return;
    const lists = Array.from(p.file.lists);
    for (let i = 0; i < lists.length; i++) {
        const item = lists[i];
        const subpath = (item.section && item.section.subpath) || item.section || "";
        if (!item.task) continue;

        const subItems = [];
        for (let j = i + 1; j < lists.length; j++) {
            const sub = lists[j];
            const subSubpath = (sub.section && sub.section.subpath) || sub.section || "";
            if (subSubpath !== subpath) break;
            if (sub.task) break;
            subItems.push(sub);
        }

        let monto;
        subItems.forEach(s => {
            if (s.monto !== undefined) monto = Number(s.monto) || 0;
        });
        if (monto === undefined) continue;

        if (subpath === "Gastos") porMes[mes].gastos += monto;
        else if (subpath === "Ingresos") porMes[mes].ingresos += monto;
    }
});

const rows = Object.keys(porMes).sort().reverse().map(mes => [
    `[[${mes}]]`,
    porMes[mes].notas,
    `$${porMes[mes].ingresos.toFixed(2)}`,
    `$${porMes[mes].gastos.toFixed(2)}`,
    `$${(porMes[mes].ingresos - porMes[mes].gastos).toFixed(2)}`
]);

dv.table(["Mes", "# Notas", "Ingresos", "Egresos", "Balance"], rows);
```

## Por categoría (acumulado)

```dataviewjs
const pages = dv.pages('"Finances"')
    .where(p => p.tags && p.tags.includes("DailyExpense"))
    .array();

const porCat = {};
pages.forEach(p => {
    if (!p.file.lists) return;
    const lists = Array.from(p.file.lists);
    for (let i = 0; i < lists.length; i++) {
        const item = lists[i];
        const subpath = (item.section && item.section.subpath) || item.section || "";
        if (subpath !== "Gastos") continue;
        if (!item.task) continue;

        const subItems = [];
        for (let j = i + 1; j < lists.length; j++) {
            const sub = lists[j];
            const subSubpath = (sub.section && sub.section.subpath) || sub.section || "";
            if (subSubpath !== "Gastos") break;
            if (sub.task) break;
            subItems.push(sub);
        }

        let monto, categoria;
        subItems.forEach(s => {
            if (s.monto !== undefined) monto = Number(s.monto) || 0;
            if (s.Categoria !== undefined) categoria = s.Categoria;
        });
        if (monto === undefined) continue;

        const cat = categoria || "Otros";
        porCat[cat] = (porCat[cat] || 0) + monto;
    }
});

const total = Object.values(porCat).reduce((a, b) => a + b, 0);
const rows = Object.entries(porCat)
    .sort((a, b) => b[1] - a[1])
    .map(([cat, monto]) => [
        cat,
        `$${monto.toFixed(2)}`,
        total > 0 ? `${((monto / total) * 100).toFixed(1)}%` : "0%"
    ]);

dv.table(["Categoría", "Total gastado", "% del total"], rows);
```

---

## Balance por método de pago

```dataviewjs
function extractPorMetodo(pages) {
    const porMetodo = {};
    pages.forEach(p => {
        if (!p.file.lists) return;
        const lists = Array.from(p.file.lists);
        for (let i = 0; i < lists.length; i++) {
            const item = lists[i];
            const subpath = (item.section && item.section.subpath) || item.section || "";
            if (!item.task) continue;

            const subItems = [];
            for (let j = i + 1; j < lists.length; j++) {
                const sub = lists[j];
                const subSubpath = (sub.section && sub.section.subpath) || sub.section || "";
                if (subSubpath !== subpath) break;
                if (sub.task) break;
                subItems.push(sub);
            }

            let monto, metodo;
            subItems.forEach(s => {
                if (s.monto !== undefined) monto = Number(s.monto) || 0;
                if (s.metodo !== undefined) metodo = s.metodo;
            });
            if (monto === undefined) continue;

            // Mapear método a bucket: Tarjeta/Transferencia → no-efectivo, resto → efectivo
            const metodoLower = (metodo || "").toLowerCase();
            const bucket = (metodoLower === "tarjeta" || metodoLower === "transferencia")
                ? "Tarjetas / Transferencia"
                : "Efectivo";

            if (subpath === "Gastos") {
                porMetodo[bucket] = (porMetodo[bucket] || 0) - monto;
            } else if (subpath === "Ingresos") {
                porMetodo[bucket] = (porMetodo[bucket] || 0) + monto;
            }
        }
    });
    return porMetodo;
}

const pages = dv.pages('"Finances"')
    .where(p => p.tags && p.tags.includes("DailyExpense"))
    .array();

const porMetodo = extractPorMetodo(pages);

const rows = [
    ["Tarjetas / Transferencia", `$${(porMetodo["Tarjetas / Transferencia"] || 0).toFixed(2)}`],
    ["Efectivo", `$${(porMetodo["Efectivo"] || 0).toFixed(2)}`]
];
const totalBalance = (porMetodo["Tarjetas / Transferencia"] || 0) + (porMetodo["Efectivo"] || 0);
rows.push(["**Total**", `**$${totalBalance.toFixed(2)}**`]);

dv.header(3, "💳 Balance actual");
dv.table(["Método de pago", "Balance"], rows);
dv.paragraph("*Cálculo: ingresos suman, gastos restan. Métodos `Tarjeta` y `Transferencia` se agrupan como no-efectivo.*");
```

## Notas diarias recientes

```dataview
TABLE
    sum(rows.monto) AS "Total del día"
FROM "Finances"
WHERE contains(tags, "DailyExpense")
GROUP BY file.link
SORT file.name DESC
LIMIT 30
```

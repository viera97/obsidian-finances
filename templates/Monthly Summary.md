---
Date: {{date}}
Time: {{time}}
Type: MonthlySummary
tags:
  - Finances
  - MonthlySummary
---

# Resumen mensual

> [[Finances Index]]

## Totales del mes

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
                monto,
                categoria: categoria || "Otros",
                metodo: metodo || "—",
                nota: nota || "",
                texto: item.text || ""
            });
        }
    });
    return rows;
}

const monthPrefix = dv.current().file.name.slice(0, 7);
const pages = dv.pages('"Finances"')
    .where(p => {
        if (!p.tags || !Array.isArray(p.tags)) return false;
        if (!p.tags.includes("DailyExpense")) return false;
        if (!p.file || !p.file.name) return false;
        return p.file.name.startsWith(monthPrefix);
    })
    .array();

const gastos = extractRows(pages, "Gastos");
const ingresos = extractRows(pages, "Ingresos");

const totalGastos = gastos.reduce((a, b) => a + b.monto, 0);
const totalIngresos = ingresos.reduce((a, b) => a + b.monto, 0);

dv.header(2, "💰 Resumen");
dv.table(
    ["Métrica", "Valor"],
    [
        ["Ingresos del mes", `$${totalIngresos.toFixed(2)}`],
        ["Egresos del mes", `$${totalGastos.toFixed(2)}`],
        ["Balance del mes", `$${(totalIngresos - totalGastos).toFixed(2)}`],
        ["Días registrados", pages.length],
        ["Gastos totales", gastos.length]
    ]
);
```

## Por categoría

```dataviewjs
const monthPrefix = dv.current().file.name.slice(0, 7);
const pages = dv.pages('"Finances"')
    .where(p => {
        if (!p.tags || !Array.isArray(p.tags)) return false;
        if (!p.tags.includes("DailyExpense")) return false;
        if (!p.file || !p.file.name) return false;
        return p.file.name.startsWith(monthPrefix);
    })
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

dv.table(["Categoría", "Total", "%"], rows);
```

## Gasto diario

```dataviewjs
const monthPrefix = dv.current().file.name.slice(0, 7);
const pages = dv.pages('"Finances"')
    .where(p => {
        if (!p.tags || !Array.isArray(p.tags)) return false;
        if (!p.tags.includes("DailyExpense")) return false;
        if (!p.file || !p.file.name) return false;
        return p.file.name.startsWith(monthPrefix);
    })
    .array();

const porDia = {};
pages.forEach(p => {
    const dia = p.file.name;
    porDia[dia] = 0;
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

        let monto;
        subItems.forEach(s => {
            if (s.monto !== undefined) monto = Number(s.monto) || 0;
        });
        if (monto === undefined) continue;
        porDia[dia] += monto;
    }
});

const rows = Object.keys(porDia).sort().map(dia => [
    dia,
    Number(porDia[dia].toFixed(2))
]);

dv.table(["Fecha", "Gasto"], rows);
```

## Detalle completo de gastos del mes

```dataviewjs
function extractGastosDelMes(pages) {
    const rows = [];
    pages.forEach(p => {
        if (!p.file || !p.file.lists) return;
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

            let monto, categoria, metodo, nota;
            subItems.forEach(s => {
                if (s.monto !== undefined) monto = Number(s.monto) || 0;
                if (s.Categoria !== undefined) categoria = s.Categoria;
                if (s.metodo !== undefined) metodo = s.metodo;
                if (s.nota !== undefined) nota = s.nota;
            });
            if (monto === undefined) continue;

            const match = (item.text || "").match(/^(\d{1,2}:\d{2})\s+(.*)$/);
            const hora = match ? match[1] : "";
            const desc = match ? match[2] : "";

            rows.push({
                dia: p.file.name,
                hora,
                categoria: categoria || "Otros",
                monto,
                metodo: metodo || "—",
                nota: nota || desc || ""
            });
        }
    });
    return rows;
}

const monthPrefix = dv.current().file.name.slice(0, 7);
const pages = dv.pages('"Finances"')
    .where(p => {
        if (!p.tags || !Array.isArray(p.tags)) return false;
        if (!p.tags.includes("DailyExpense")) return false;
        if (!p.file || !p.file.name) return false;
        return p.file.name.startsWith(monthPrefix);
    })
    .array();

const rows = extractGastosDelMes(pages)
    .sort((a, b) => b.monto - a.monto)
    .map(r => [r.dia, r.hora, r.categoria, `$${r.monto.toFixed(2)}`, r.metodo, r.nota]);

dv.table(["Fecha", "Hora", "Categoría", "Monto", "Método", "Nota"], rows);
```

## Días registrados

```dataviewjs
const monthPrefix = dv.current().file.name.slice(0, 7);
const pages = dv.pages('"Finances"')
    .where(p => {
        if (!p.tags || !Array.isArray(p.tags)) return false;
        if (!p.tags.includes("DailyExpense")) return false;
        if (!p.file || !p.file.name) return false;
        return p.file.name.startsWith(monthPrefix);
    })
    .array()
    .sort((a, b) => a.file.name.localeCompare(b.file.name));

dv.list(pages.map(p => p.file.link));
```

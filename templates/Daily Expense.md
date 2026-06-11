---
Date: {{date}}
Time: {{time}}
Type: Expense
tags:
  - Finances
  - DailyExpense
---

# {{date}} — Gastos del día

> [[Finances Index]]

## Resumen del día (calculado automáticamente)

```dataviewjs
function extractRows(pages, sectionName) {
    const rows = [];
    pages.forEach(p => {
        if (!p.file || !p.file.lists) return;
        const lists = Array.from(p.file.lists);

        // Iterar sobre las tareas padre y agregar sus sub-bullets como una sola fila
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

const dailyPages = dv.pages('"Finances"')
    .where(p => p.tags && p.tags.includes("DailyExpense") && p.file.name === dv.current().file.name)
    .array();

const gastos = extractRows(dailyPages, "Gastos");
const ingresos = extractRows(dailyPages, "Ingresos");

const totalGastos = gastos.reduce((a, b) => a + b.monto, 0);
const totalIngresos = ingresos.reduce((a, b) => a + b.monto, 0);
const balance = totalIngresos - totalGastos;

dv.header(2, "💰 Resumen");
dv.table(
    ["Métrica", "Valor"],
    [
        ["Ingresos", `$${totalIngresos.toFixed(2)}`],
        ["Egresos", `$${totalGastos.toFixed(2)}`],
        ["Balance", `$${balance.toFixed(2)}`],
        ["Gastos", gastos.length]
    ]
);

if (gastos.length > 0) {
    dv.header(3, "Detalle de gastos del día");
    dv.table(
        ["Hora", "Categoría", "Monto", "Método", "Descripción"],
        gastos.map(g => {
            const match = (g.texto || "").match(/^(\d{1,2}:\d{2})\s+(.*)$/);
            const hora = match ? match[1] : "";
            const desc = match ? match[2] : (g.nota || "");
            return [hora, g.categoria, `$${g.monto.toFixed(2)}`, g.metodo, desc];
        })
    );
}
```

## Gastos

- [ ] 09:00 Café de la mañana
    - [Categoria:: Comida]
    - [monto:: 0.00]
    - [metodo:: Efectivo]
    - [nota:: ]

## Ingresos

- [ ] 09:00 Sueldo
    - [Categoria:: Sueldo]
    - [monto:: 0.00]
    - [metodo:: Transferencia]
    - [nota:: ]

## Notas del día


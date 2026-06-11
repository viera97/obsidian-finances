# Obsidian Finances

Sistema de finanzas personales para Obsidian con cálculo automático de gastos, ingresos y balance mediante [Dataview](https://github.com/blacksmithgu/obsidian-dataview) y [Templater](https://github.com/SilentVoid13/Templater).

## Características

- 📊 **Resumen diario automático** — total de gastos, ingresos y balance calculados al instante
- 📅 **Resumen mensual** — duplicar el template del mes y los datos se agregan solos
- 🗂️ **Resumen global** — totales acumulados, desglose por categoría y por mes
- 💳 **Balance por método de pago** — agrupa entre efectivo y tarjetas/transferencias
- 📈 **Gráficas inline** — barras de progreso HTML con distribución por categoría, gasto diario y balance por método
- 🔌 **Sin código personalizado** — usa solo plugins populares de la comunidad
- 🏷️ **Campos inline** — Dataview lee `[Categoria:: Comida] [monto:: 12.50]` directamente del markdown
- 📝 **Plain text** — tus datos siguen siendo notas Markdown portables, sin base de datos

## Estructura

```
Obsidian_finances/
├── templates/
│   ├── Daily Expense.md       ← Template para notas diarias (YYYY-MM-DD.md)
│   └── Monthly Summary.md     ← Template para resúmenes mensuales (YYYY-MM.md)
├── example/                   ← Ejemplo de cómo queda en producción
│   ├── README.md
│   ├── Finances Index.md      ← Hub global
│   └── Finances/
│       └── 2026-06-11.md      ← Ejemplo de nota diaria con 2 gastos + 1 ingreso
├── README.md                  ← Este archivo
├── INSTALLATION.md            ← Guía detallada de instalación
└── .gitignore
```

## Inicio rápido (5 minutos)

### 1. Instala los plugins necesarios

En Obsidian: **Settings → Community plugins** → habilita:
- ✅ [Dataview](https://github.com/blacksmithgu/obsidian-dataview) (de blacksmithgu) ← **obligatorio**
- ✅ [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) (de liamcain) ← **obligatorio**
- ✅ [Charts](https://github.com/phibr0/obsidian-charts) (de phibr0) ← opcional, para gráficas
- ⚪ [Templater](https://github.com/SilentVoid13/Templater) (de SilentVoid13) ← opcional

### 2. Configura el plugin Core "Daily notes"

**Settings → Core plugins → Daily notes**:
- Habilítalo
- **New note location:** `Finances` (crea esta carpeta en tu vault)
- **Date format:** `YYYY-MM-DD`
- **Template for new daily notes:** copia el contenido de `templates/Daily Expense.md` a `Templates/Daily Expense.md` en tu vault y selecciónalo

### 3. Configura Dataview

**Settings → Dataview**:
- ✅ **Enable JavaScript Queries** ← obligatorio para los cálculos

### 4. (Opcional) Configura Templater

Si quieres que `{{date}}` y `{{time}}` se procesen al insertar templates:
- **Settings → Templater** → **Templates folder location:** `Templates`
- NO actives "Trigger Templater on new file creation" (lo maneja Daily notes)

### 5. Verifica

1. Abre `example/Finances/2026-06-11.md` en Reading mode
2. Debes ver el **💰 Resumen** con Egresos: $12.50
3. Clic en una fecha del panel **Calendar** → crea automáticamente la nota del día con el template

## Uso diario

### Crear la nota del día

**Opción A — Panel Calendar (recomendado):**
1. Sidebar derecho → ícono de calendario
2. Clic en la fecha
3. Se crea `Finances/YYYY-MM-DD.md` con el template aplicado

**Opción B — Manual:**
1. `Ctrl/Cmd + N` para nueva nota
2. Aplica el template `Daily Expense`
3. Renombra como `YYYY-MM-DD`

### Registrar un gasto

Cada gasto es un bloque de 1 tarea + 4 sub-bullets anidados:

```markdown
- [ ] 13:00 Almuerzo
    - [Categoria:: Comida]
    - [monto:: 12.50]
    - [metodo:: Tarjeta]
    - [nota:: Almuerzo de trabajo]
```

⚠️ **Reglas críticas:**
- Los campos van en **sub-bullets anidados** con **4 espacios de indentación** (NO TAB)
- Cada campo entre **corchetes** `[]` y con **doble dos puntos** `::`
- `monto` siempre con **número positivo**, sin símbolo de moneda
- **Línea en blanco** entre cada bloque de gasto

### Crear el resumen del mes

1. Duplica `templates/Monthly Summary.md` → mueve a `Finances/YYYY-MM.md`
2. Renombra el archivo (ej. `2026-07.md`)
3. Abre en Reading mode → debe mostrar el resumen del mes con los datos de las notas diarias

## Balance por método de pago

El `Finances Index.md` incluye una tabla de **balance actual** que agrupa tus movimientos por método de pago:

| Método de pago | Balance |
|---|---|
| Tarjetas / Transferencia | suma de ingresos con método `Tarjeta` o `Transferencia`, menos gastos con esos métodos |
| Efectivo | suma de ingresos con método `Efectivo`, menos gastos con método `Efectivo` |
| **Total** | suma de ambos buckets |

**Lógica:**
- Ingresos suman al balance
- Gastos restan del balance
- El match de método es case-insensitive (`tarjeta`, `TARJETA`, `Tarjeta` → mismo bucket)
- Otros métodos que no sean `Tarjeta` o `Transferencia` (ej. `Cripto`, `PayPal`) caen en "Efectivo" por defecto

> **Limitación importante:** este es un balance *teórico* que asume que partiste de $0. Si ya tenías dinero en tus cuentas/efectivo antes de empezar a registrar, necesitas un campo de "balance inicial" para reflejar la realidad. Ver `INSTALLATION.md` para más detalles.

## Cómo funciona

El cálculo se hace con bloques `dataviewjs` en cada nota. La lógica:

1. Dataview lee **todas las tareas** (items con `- [ ]`) en la nota
2. Para cada tarea, recoge los **sub-bullets anidados** (campos `Categoria`, `monto`, `metodo`, `nota`)
3. Suma los montos y los agrupa por categoría
4. Renderiza un panel de totales + tabla de detalle + gráficas

**No requiere mantenimiento** — los totales se actualizan automáticamente al refrescar Dataview (cada 2.5s por defecto, configurable).

## Gráficas

El `Finances Index.md` incluye 3 visualizaciones inline (HTML + CSS) generadas dinámicamente con Dataview:

- **📊 Distribución por categoría** — barras horizontales con porcentaje. La barra más larga = 100%.
- **📈 Gasto por día** — barras horizontales por día, ordenadas cronológicamente. Útil para detectar patrones diarios.
- **💳 Balance por método de pago** — dos barras (Tarjetas/Transferencia y Efectivo), en rojo si es negativo, en color de acento si es positivo. Muestra el balance total al final.

**Detalles técnicos:**
- **Sin plugin extra de charts** — solo `dv.paragraph(html)` con HTML inline
- **CSS variables de Obsidian** (`var(--interactive-accent)`, `var(--background-secondary)`) → se adaptan automáticamente a tu tema (claro/oscuro)
- **Barras proporcionales** — la barra más larga siempre ocupa el 100% del ancho, las demás se escalan proporcionalmente
- **Manejo de datos vacíos** — si no hay datos, muestra un mensaje en vez de un gráfico vacío
- **Por qué no usar el plugin Charts:** el plugin [Charts](https://github.com/phibr0/obsidian-charts) no procesa contenido generado dinámicamente por Dataview, por eso optamos por HTML inline. Si necesitas gráficos interactivos (hover, zoom), puedes complementar con Charts usando datos exportados a JSON estático.

## Categorías

Usa una de estas en el campo `Categoria::` para que el resumen mensual las agrupe correctamente:

| Categoría | Uso |
|---|---|
| `Comida` | Supermercado, restaurantes, café |
| `Transporte` | Gasolina, taxi, bus, mantenimiento |
| `Hogar` | Renta, servicios, limpieza |
| `Salud` | Farmacia, consultas, gym |
| `Ocio` | Streaming, salidas, hobbies |
| `Ropa` | Vestimenta, calzado |
| `Educación` | Cursos, libros, material |
| `Tecnología` | Equipos, software, suscripciones |
| `Otros` | Cualquier gasto no listado |

## Limitaciones conocidas

- Las categorías son case-sensitive: `Transporte` ≠ `transporte`
- El script de extracción usa `task=true` como filtro, así que tareas marcadas como hechas `[x]` **sí** se cuentan (puedes ajustar el script si prefieres excluirlas)
- Dataview normaliza las claves a la primera letra solo en algunas versiones; el script usa `Categoria` (mayúscula) consistentemente

## Licencia

MIT — úsalo, modifícalo, compártelo.

## Créditos

- [Dataview](https://github.com/blacksmithgu/obsidian-dataview) por blacksmithgu
- [Templater](https://github.com/SilentVoid13/Templater) por SilentVoid13
- [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) por liamcain
- [Obsidian](https://obsidian.md/) por la plataforma

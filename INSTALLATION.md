# Guía detallada de instalación

> Pasos exhaustivos. Si solo quieres empezar rápido, ve al [README principal](README.md).

## 1. Requisitos previos

- Obsidian v1.0 o superior
- Community plugins habilitados
- Vault donde quieras guardar tus finanzas

## 2. Instalar plugins

### Dataview (obligatorio)

1. Settings → Community plugins
2. Click en **"Browse"** o **"Turn on community plugins"**
3. Busca **"Dataview"** (de blacksmithgu)
4. Click **Install** y luego **Enable**

Settings → Dataview:
- ✅ **Enable JavaScript Queries** ← obligatorio
- ✅ **Enable Inline Dataview**
- ✅ **Enable Dataview in Code Blocks**

### Calendar (obligatorio)

1. Settings → Community plugins → Browse
2. Busca **"Calendar"** (de liamcain)
3. Install + Enable

### Templater (opcional)

Solo necesario si quieres procesamiento automático de `{{date}}` y `{{time}}`. Si no, el plugin **Daily notes** core de Obsidian ya maneja esto.

1. Settings → Community plugins → Browse
2. Busca **"Templater"** (de SilentVoid13)
3. Install + Enable
4. Settings → Templater:
   - **Template folder location:** `Templates`
   - ⚠️ **NO** actives "Trigger Templater on new file creation" (lo maneja Daily notes)

## 3. Crear estructura de carpetas

En tu vault:

```
mi-vault/
├── Finances/           ← Crear manualmente
│   └── (vacío por ahora)
└── Templates/          ← Crear manualmente si no existe
    └── (vacío por ahora)
```

## 4. Copiar templates

Copia el contenido de estos archivos de este repo a tu vault:

| Archivo en este repo | Destino en tu vault |
|---|---|
| `templates/Daily Expense.md` | `Templates/Daily Expense.md` |
| `templates/Monthly Summary.md` | `Templates/Monthly Summary.md` |

## 5. Configurar Daily notes (Core plugin)

Settings → Core plugins → habilita **Daily notes** y configura:

- **New note location:** `Finances`
- **Date format:** `YYYY-MM-DD`
- **Template for new daily notes:** `Templates/Daily Expense`

## 6. Verificar la instalación

### Test 1: crear nota del día

1. Sidebar derecho → ícono de Calendar
2. Clic en la fecha de hoy
3. Debe crearse `Finances/2026-06-XX.md` con:
   - Frontmatter con `Date:` y `Time:` correctos
   - Título `# YYYY-MM-DD — Gastos del día` (sin `<% %>`)
   - Bloque `dataviewjs` con totales en $0
   - Estructura de `## Gastos` y `## Ingresos` vacía

### Test 2: agregar un gasto

Edita la nota y agrega:

```markdown
## Gastos

- [ ] 13:00 Café de prueba
    - [Categoria:: Comida]
    - [monto:: 5.50]
    - [metodo:: Efectivo]
    - [nota:: ]
```

Cambia a Reading mode (`Ctrl/Cmd + E`). Debes ver:
- **Egresos:** $5.50
- **Balance:** -$5.50
- **# Gastos:** 1
- Tabla de detalle con Categoría: **Comida**

### Test 3: crear el Finances Index

Crea manualmente una nueva nota en la raíz del vault llamada `Finances Index.md` y pega el contenido de `example/Finances Index.md` de este repo. En Reading mode debe mostrar:
- Resumen global (vacío si es la primera vez)
- Sección "Resumen mensual" (vacía)
- Sección "Por categoría" (vacía)

## 7. Crear tu primer resumen mensual

1. Abre `Templates/Monthly Summary.md` en tu vault
2. `Ctrl/Cmd + D` para duplicar
3. Mueve la copia a `Finances/`
4. Renombra a `YYYY-MM` (ej. `2026-06`)
5. Abre en Reading mode → debe mostrar las secciones de resumen (vacías)

## 8. Solución de problemas

### Los totales quedan en $0.00

**Causa más común:** los sub-bullets no están indentados con 4 espacios (o usaste TAB).

**Verificación:**
1. Edita la nota en modo Source
2. Confirma que cada sub-bullet tiene exactamente 4 espacios de indentación
3. Recarga con `Ctrl/Cmd + R`

### Error de sintaxis JavaScript

**Causa:** copiaste el código pero se rompió el formato.

**Solución:** vuelve a copiar el contenido del template, asegurándote de que las tres comillas invertidas de los code blocks estén correctamente balanceadas.

### El template no se aplica al crear la nota

**Verificación:**
1. Settings → Core plugins → Daily notes → "Template for new daily notes" debe apuntar a `Templates/Daily Expense`
2. Verifica que el archivo exista en esa ruta
3. Reinicia Obsidian

### Las categorías no aparecen en el resumen

**Verificación:**
- Usa la mayúscula inicial: `Categoria:: Comida` (no `categoria`)
- Recarga con `Ctrl/Cmd + R` después de agregar gastos
- Verifica que Dataview tenga activado "Enable JavaScript Queries"

### El título de la nota muestra `<% tp.date.now(...) %>` literal

**Causa:** Templater está activando el template en vez de Obsidian Core.

**Solución:**
- Settings → Templater → desactiva "Trigger Templater on new file creation"
- O no uses Templater (Daily notes core maneja `{{date}}` nativamente)

## 9. Configuración avanzada

### Auto-refresh de Dataview

`data.json` de Dataview (en `.obsidian/plugins/dataview/`):
```json
{
  "refreshEnabled": true,
  "refreshInterval": 2500
}
```

Intervalo en milisegundos. 2500ms = 2.5 segundos.

### Desactivar categorías que no uses

Edita el template `Daily Expense.md` y elimina las categorías de la lista de referencia. El script las seguirá aceptando (es solo documentación visual), pero puedes ajustar el script `extractRows` para validar.

### Crear el resumen del próximo mes

Al inicio de cada mes:

1. `Ctrl/Cmd + D` sobre el resumen del mes anterior
2. Renombra a `YYYY-MM` del nuevo mes
3. Listo — los datos del nuevo mes se irán acumulando

### Añadir campos personalizados

Si quieres agregar un campo nuevo (ej. `prioridad:: alta`):

1. En el template, agrega el campo a cada bloque de gasto:
   ```markdown
   - [ ] 13:00 Café
       - [Categoria:: Comida]
       - [monto:: 5.50]
       - [metodo:: Efectivo]
       - [prioridad:: alta]
       - [nota:: ]
   ```

2. En el script `extractRows` de la nota, agrega una línea:
   ```javascript
   subItems.forEach(s => {
       if (s.monto !== undefined) monto = Number(s.monto) || 0;
       if (s.Categoria !== undefined) categoria = s.Categoria;
       // ... otros campos
       if (s.prioridad !== undefined) prioridad = s.prioridad;
   });
   ```

3. Agrega el campo al objeto `rows.push`:
   ```javascript
   rows.push({
       monto, categoria, metodo, nota, prioridad,
       texto: item.text || ""
   });
   ```

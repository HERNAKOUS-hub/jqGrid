**VIDEOTUTORIAL:** [Ver el videotutorial en Stream](https://tajamar365-my.sharepoint.com/:v:/r/personal/hernan_fernandez_tajamar365_com/_layouts/15/stream.aspx?id=%2Fpersonal%2Fhernan_fernandez_tajamar365_com%2FDocuments%2FJqGrid_Tecnico_completo.mp4&share=cQowIhNLk7k-TJ70D9fsI27lEgUBAYOD3paW6jMRY-3FTEUHzw&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0)

# De XML y JSON a una tabla editable: jqGrid para ingeniería de datos

## 1. Entrada

### El problema

Los datos de una empresa casi nunca llegan en un solo formato. Imagina que *Distribuciones Ibérica Norte* (empresa ficticia) tiene sus clientes repartidos en cuatro sistemas:

| Sistema | Fichero | Formato |
|---|---|---|
| CRM | `clientes.json` | JSON plano |
| Facturación | `clientes.xml` | XML con etiquetas |
| Tienda online | `clientes_anidado.json` | JSON anidado |
| Partner logístico | `clientes_atributos.xml` | XML con atributos |

La dirección comercial quiere **una sola tabla**, agrupada por ciudad y con totales, con los buenos clientes resaltados y los inactivos dados de baja. Y al final, los datos limpios en JSON, XML y CSV.

### Puntos importantes

- El mismo dato está en sitios distintos según el fichero.
- Al cargar el segundo fichero no se puede perder el primero.
- Una persona tiene que poder revisar y corregir los datos.

### Cómo lo vamos a resolver

Con **jqGrid** (en su versión libre, [free-jqgrid](https://github.com/free-jqgrid/jqGrid)), un plugin de jQuery que convierte datos JSON o XML en una tabla interactiva. En términos de ingeniería de datos, es la capa de consumo y revisión:

```
Fuentes (JSON / XML) → ingesta → normalización → revisión en jqGrid → entrega (JSON / XML / CSV)
```

## 2. Desarrollo: paso a paso

Los fragmentos de código están simplificados. El código completo está en el [repositorio](https://github.com/HERNAKOUS-hub/jqGrid).

### Paso 1. Preparar el proyecto

1. Entra en el repositorio y pulsa **Code → Download ZIP**.
2. Descomprime el ZIP y abre la carpeta `Practica_jqGrid`.
3. Abre `practica_jqgrid.html` con doble clic.

No hay que instalar nada ni levantar un servidor, pero necesitas internet porque las librerías se cargan desde una CDN, en este orden:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/jqueryui/1.12.1/themes/smoothness/jquery-ui.min.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.5/css/ui.jqgrid.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jqueryui/1.12.1/jquery-ui.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@4.15.5/js/jquery.jqgrid.min.js"></script>
```

![Tabla vacía al abrir la página](Practica_jqGrid/capturas/00-inicio.png)

### Paso 2. Definir la tabla

La tabla se describe con `colModel`: una entrada por columna.

```javascript
$("#grid").jqGrid({
  datatype: "local",                 // empieza vacía
  colModel: [
    { name: "id",      label: "ID", key: true, sorttype: "int" },
    { name: "nombre",  label: "Nombre", editable: true },
    { name: "email",   label: "Email",  editable: true, editrules: { email: true } },
    { name: "ciudad",  label: "Ciudad", editable: true },
    { name: "pedidos", label: "Pedidos",   sorttype: "int",    editable: true },
    { name: "total",   label: "Total (€)", sorttype: "number", editable: true }
  ],
  jsonReader: { root: "rows", page: "page", total: "total", records: "records", repeatitems: false },
  xmlReader:  { root: "rows", row: "row", page: "rows>page", total: "rows>total",
                records: "rows>records", repeatitems: false },
  loadonce: true,
  editurl: "clientArray",            // los cambios se guardan en memoria
  pager: "#pager"
});
```

- `key: true` marca la columna que identifica cada fila.
- `jsonReader` y `xmlReader` dicen dónde están las filas dentro del fichero.
- `repeatitems: false` indica que cada campo se busca por su nombre.

### Paso 3. Importar el JSON del CRM

Pulsa **1 · Importar JSON** y elige `clientes.json`. El fichero tiene esta forma:

```json
{
  "page": 1, "total": 1, "records": 6,
  "rows": [
    { "id": 1, "nombre": "Ana Torres", "email": "ana.torres@mail.com",
      "ciudad": "Madrid", "pedidos": 12, "total": 1840.5 }
  ]
}
```

El texto del fichero se entrega a jqGrid con `datatype: "jsonstring"`:

```javascript
$("#grid").jqGrid("setGridParam", { datatype: "jsonstring", datastr: texto })
          .trigger("reloadGrid");
```

![Clientes del CRM cargados](Practica_jqGrid/capturas/01-crm.png)

### Paso 4. Importar el XML de facturación

Pulsa **4 · Importar XML** y elige `clientes.xml`:

```xml
<rows>
  <page>1</page><total>1</total><records>4</records>
  <row>
    <id>11</id><nombre>Elena Soto</nombre><email>elena.soto@mail.com</email>
    <ciudad>Málaga</ciudad><pedidos>7</pedidos><total>865.4</total>
  </row>
</rows>
```

Funciona igual, cambiando a `datatype: "xmlstring"`. Como las etiquetas se llaman como las columnas, basta con `xmlReader`.

Un detalle importante: al importar, jqGrid **sustituye** los datos que había. Para acumular, guardamos las filas anteriores antes de importar y las volvemos a unir por `id` cuando termina la carga (`loadComplete`):

```javascript
var anteriores = null;

// antes de importar cada fichero:
anteriores = $("#grid").jqGrid("getGridParam", "data").slice();

// opción de la tabla:
loadComplete: function () {
  if (!anteriores) return;           // solo justo después de importar
  var previas = anteriores;
  anteriores = null;                 // evita que la unión se repita sin fin
  var actuales = $("#grid").jqGrid("getGridParam", "data").slice();
  var ids = {};
  actuales.forEach(function (f) { ids[f.id] = true; });
  previas.forEach(function (f) { if (!ids[f.id]) actuales.push(f); });
  setTimeout(function () {
    $("#grid").jqGrid("setGridParam", { datatype: "local", data: actuales })
              .trigger("reloadGrid");
  }, 0);
}
```

![CRM y facturación unidos](Practica_jqGrid/capturas/02-erp.png)

### Paso 5. Importar el JSON anidado de la tienda

Pulsa **1 · Importar JSON** y elige `clientes_anidado.json`. Aquí los datos están dentro de otros objetos:

```json
{ "id": 21,
  "cliente":   { "nombre": "Nuria Campos", "email": "nuria.campos@mail.com" },
  "direccion": { "ciudad": "Madrid" },
  "resumen":   { "pedidos": 8, "total": 2210.0 } }
```

No hace falta transformar el fichero: cada columna indica su ruta con `jsonmap`.

```javascript
var rutas = { nombre: "cliente.nombre", email: "cliente.email", ciudad: "direccion.ciudad",
              pedidos: "resumen.pedidos", total: "resumen.total" };
Object.keys(rutas).forEach(function (col) {
  $("#grid").jqGrid("getColProp", col).jsonmap = rutas[col];
});
```

![Tienda online añadida](Practica_jqGrid/capturas/03-tienda.png)

### Paso 6. Importar el XML con atributos del partner

Pulsa **4 · Importar XML** y elige `clientes_atributos.xml`. Los datos no van en etiquetas, sino en atributos:

```xml
<row id="31" nombre="Inés Molina" email="ines.molina@mail.com"
     ciudad="Zaragoza" pedidos="10" total="1890.0"/>
```

Se resuelve con `xmlmap`, una función que lee el atributo de cada fila:

```javascript
["id", "nombre", "email", "ciudad", "pedidos", "total"].forEach(function (col) {
  $("#grid").jqGrid("getColProp", col).xmlmap = function (fila) {
    return fila.getAttribute(col);
  };
});
```

Ya tienes los cuatro sistemas unidos: **18 clientes, 199 pedidos y 35.420,45 €**.

![Los cuatro sistemas unificados](Practica_jqGrid/capturas/04-partner.png)

### Paso 7. Revisar, dar de alta y dar de baja

1. Pulsa la cabecera de una columna para ordenar, o activa **filterToolbar** para filtrar.

   ![Revisión de los datos](Practica_jqGrid/capturas/05-revision.png)

2. Pulsa **2 · Añadir entrada** y crea a *Marina Quesada*: Madrid, 6 pedidos, 1250 €.

   ![Alta de un cliente](Practica_jqGrid/capturas/06-alta.png)

3. Da de baja a los inactivos (3 pedidos o menos): selecciona *Pedro Ruiz* y pulsa **5 · Eliminar entrada**; repite con *Sara León*.

   ![Baja de clientes inactivos](Practica_jqGrid/capturas/07-baja.png)

El formulario de alta y la eliminación son propios de jqGrid:

```javascript
$("#grid").jqGrid("editGridRow", "new");   // formulario de alta
$("#grid").jqGrid("delRowData", id);       // borra la fila
```

### Paso 8. Analizar

Marca en el panel **Agrupar por ciudad**, **Fila de totales** y **Resaltar total mayor que 2000**.

```javascript
grouping: true,
groupingView: { groupField: ["ciudad"], groupSummary: [true],
                groupText: ["<b>{0}</b> ({1} clientes)"] },
footerrow: true,
// en la columna pedidos y en la columna total:
summaryType: "sum",
// en la columna total, para resaltar:
cellattr: function (id, valor, fila) {
  return (+(fila || {}).total || 0) > 2000 ? ' style="background:#FFE08A"' : "";
}
```

![Agrupación, totales y resaltado](Practica_jqGrid/capturas/08-analisis.png)

### Paso 9. Entregar los ficheros

Pulsa **3 · Guardar JSON**, **Guardar XML** y **Exportar CSV**. Las tres opciones parten de las filas que jqGrid tiene en memoria:

```javascript
var filas = $("#grid").jqGrid("getGridParam", "data");
var texto = JSON.stringify({ page: 1, total: 1, records: filas.length, rows: filas }, null, 2);

var enlace = document.createElement("a");
enlace.href = URL.createObjectURL(new Blob([texto], { type: "application/json" }));
enlace.download = "clientes_guardado.json";
enlace.click();
```

![Entrega de los ficheros](Practica_jqGrid/capturas/09-entrega.png)

### Resultado esperado

Tras el alta y las dos bajas: **17 clientes, 200 pedidos y 36.425,20 €**. Madrid es la ciudad principal, con 6 clientes y 14.846,90 €.

## 3. Finalización

### Problemas que me encontré

- **Una librería no cargaba.** El JavaScript de free-jqgrid me daba error 404 desde una CDN; lo cargo desde jsDelivr.
- **Cada importación borraba la anterior.** Lo resolví uniendo las filas por `id` en `loadComplete`.
- **El alta guardaba un ID provisional.** Editando en memoria (`clientArray`), la fila nueva quedaba con un identificador como `_empty` o `jqg1`; hay que sustituirlo por el que escribe el usuario.
- **Los decimales se rompían.** Al usar el punto como separador de miles, los importes se leían mal; lo dejé vacío con `thousandsSeparator: ""`.
- **No todo combina.** El subgrid de pedidos y la agrupación no se llevan bien, así que al activar uno se desactiva el otro.

### Recomendaciones

- Usa `jsonmap` y `xmlmap` para adaptar la tabla al fichero, en vez de editar los ficheros a mano.
- Asegúrate de que los `id` no se repiten entre fuentes. Si pueden repetirse, usa una clave compuesta.
- Declara `sorttype` en las columnas numéricas.
- Con muchos datos, mueve la unión al servidor y entrega a jqGrid una API paginada.

### Para el debate

- jqGrid depende de jQuery. ¿Lo elegirías hoy frente a AG Grid, DataTables o TanStack Table?
- ¿Debe el navegador unificar datos, o eso es siempre trabajo del pipeline?
- ¿Ha sustituido JSON a XML, o sigue habiendo sectores donde el XML manda?

---

**Autor/a:** Hernán Fernández Torres  
**LinkedIn:** https://www.linkedin.com/in/hern%C3%A1n-fern%C3%A1ndez-torres-367072394/  
**Código / recursos utilizados / Otros datos de interés:** https://github.com/HERNAKOUS-hub/jqGrid · [Documentación de free-jqgrid](https://github.com/free-jqgrid/jqGrid)  
**Palabras clave para SEO:** jqGrid, free-jqgrid, JSON, XML, tabla editable, jQuery, ingeniería de datos, integración de datos, jsonmap, xmlmap, tutorial

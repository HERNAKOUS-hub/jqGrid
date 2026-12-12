# De XML y JSON a una tabla editable: jqGrid para ingeniería de datos

Demo con [free-jqgrid](https://github.com/free-jqgrid/jqGrid) que unifica en una sola tabla los clientes de cuatro sistemas que entregan formatos distintos, permite revisarlos y corregirlos, y los vuelve a exportar.

**Videotutorial:** [Ver en Stream](https://tajamar365-my.sharepoint.com/:v:/r/personal/hernan_fernandez_tajamar365_com/_layouts/15/stream.aspx?id=%2Fpersonal%2Fhernan_fernandez_tajamar365_com%2FDocuments%2FJqGrid_Tecnico_completo.mp4&share=cQowIhNLk7k-TJ70D9fsI27lEgUBAYOD3paW6jMRY-3FTEUHzw&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0)

## El caso

*Distribuciones Ibérica Norte* (empresa ficticia, con datos inventados) tiene sus clientes repartidos en cuatro ficheros:

| Fichero | Origen | Formato | Botón para cargarlo |
|---|---|---|---|
| `clientes.json` | CRM | JSON plano | 1 · Importar JSON |
| `clientes.xml` | Facturación | XML con etiquetas | 4 · Importar XML |
| `clientes_anidado.json` | Tienda online | JSON anidado | 1 · Importar JSON |
| `clientes_atributos.xml` | Partner logístico | XML con atributos | 4 · Importar XML |

La dirección comercial quiere una única tabla agrupada por ciudad, con totales, y los ficheros finales en JSON, XML y CSV.

## Cómo ejecutarlo

1. Descarga el repositorio (**Code → Download ZIP**) y descomprímelo.
2. Abre `practica_jqgrid.html` con el navegador. No hay que instalar nada, pero necesitas conexión a internet porque las librerías se cargan desde una CDN.
3. Importa los cuatro ficheros de la tabla anterior. Deben quedar **18 clientes**.

## Qué puedes probar

- **Importar:** la página detecta si el fichero es plano, anidado o usa atributos.
- **Editar:** añadir, modificar y eliminar clientes.
- **Analizar:** ordenar, filtrar, agrupar por ciudad, fila de totales, subgrid de pedidos y resaltado de importes.
- **Personalizar:** tamaño, colores, columnas visibles y filas por página.
- **Exportar:** guardar el resultado en JSON, XML o CSV.

## Conceptos de jqGrid que se usan

| Concepto | Para qué sirve |
|---|---|
| `colModel` | Define las columnas y sus reglas |
| `jsonReader` / `xmlReader` | Indican dónde están las filas dentro del fichero |
| `jsonmap` / `xmlmap` | Llevan campos anidados o atributos a su columna |
| `editurl: "clientArray"` | Guarda los cambios en memoria, sin servidor |
| `grouping` y `footerrow` | Agrupan y suman |

## Relación con la ingeniería de datos

```
Fuentes (JSON / XML) → ingesta → normalización → revisión en jqGrid → entrega (JSON / XML / CSV)
```

jqGrid actúa como capa de consumo y revisión. En un entorno real, la normalización se haría en el servidor y la tabla consumiría una API paginada.

## Autor

**Hernán Fernández Torres** · [LinkedIn](https://www.linkedin.com/in/hern%C3%A1n-fern%C3%A1ndez-torres-367072394/) · [GitHub](https://github.com/HERNAKOUS-hub)

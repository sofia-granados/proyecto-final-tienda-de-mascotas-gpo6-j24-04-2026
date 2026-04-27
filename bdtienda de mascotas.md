¡Claro! En el mundo de las bases de datos NoSQL (como MongoDB), la estructura es flexible, pero diseñar un buen esquema es clave para que tu tienda de mascotas funcione como reloj suizo.

Aquí tienes un ejemplo de cómo estructurarías una base de datos llamada `TiendaMascotas`.

---

## 1. Base de Datos: `TiendaMascotas`

En un modelo documental, no declaras tablas fijas, sino **colecciones** que agrupan documentos con propósitos similares.

### Colección: `Productos`
Esta colección almacena todo lo que vendes, desde sacos de comida hasta juguetes.

| Atributo | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `_id` | ObjectId | Identificador único generado por la base de datos. |
| `nombre` | String | Nombre del producto (ej. "Cama Iglú"). |
| `categoria` | String | Categoría (ej. "Accesorios", "Alimento"). |
| `precio` | Decimal / Double | Costo del producto. |
| `stock` | Int32 / Integer | Cantidad disponible en inventario. |
| `especies` | Array [String] | Para qué animales aplica (ej. ["Gato", "Perro pequeño"]). |
| `descripcion` | String | Detalle del producto. |

**Ejemplo de Documento:**
```json
{
  "_id": "64a7b...",
  "nombre": "Arena para Gato Premium",
  "categoria": "Higiene",
  "precio": 15.99,
  "stock": 45,
  "especies": ["Gato"],
  "descripcion": "Arena aglomerante con aroma a lavanda."
}
```

---

### Colección: `Mascotas`
Aquí registramos a los animales que están en adopción o a la venta en la tienda.



| Atributo | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `nombre` | String | Nombre de la mascota (si tiene). |
| `especie` | String | Perro, Gato, Ave, etc. |
| `raza` | String | Raza específica. |
| `edad_meses` | Int32 | Edad calculada en meses. |
| `vacunas` | Boolean | Indica si tiene el esquema al día. |
| `caracteristicas` | Object | Sub-documento con (color, peso, tamaño). |

**Ejemplo de Documento:**
```json
{
  "nombre": "Firulais",
  "especie": "Perro",
  "raza": "Golden Retriever",
  "edad_meses": 3,
  "vacunas": true,
  "caracteristicas": {
    "color": "Dorado",
    "peso_kg": 5.2,
    "personalidad": "Juguetón"
  }
}
```

---

### Colección: `Ventas`
Esta colección registra las transacciones y vincula productos con clientes.

| Atributo | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `fecha` | Date | Fecha y hora de la transacción. |
| `cliente` | Object | Datos básicos del comprador (nombre, email). |
| `items` | Array [Object] | Lista de productos comprados (referencia al ID y cantidad). |
| `total` | Decimal | Suma total de la venta. |
| `metodo_pago` | String | "Efectivo", "Tarjeta", "Transferencia". |

**Ejemplo de Documento:**
```json
{
  "fecha": "2023-10-25T14:30:00Z",
  "cliente": {
    "nombre": "Juan Pérez",
    "email": "juan.p@ejemplo.com"
  },
  "items": [
    { "producto_id": "64a7b...", "cantidad": 2, "subtotal": 31.98 }
  ],
  "total": 31.98,
  "metodo_pago": "Tarjeta"
}
```

---

### ¿Por qué usar este formato?
* **Escalabilidad:** Si mañana decides vender servicios de veterinaria, solo añades un campo `servicios` sin tener que reestructurar toda la tabla.
* **Rapidez:** Al usar **Objetos anidados** (como en `caracteristicas`), obtienes toda la info de un solo "viaje" a la base de datos en lugar de hacer múltiples cruces (*joins*).

¿Te gustaría que profundizáramos en cómo realizar una consulta específica para filtrar productos por precio o especie?

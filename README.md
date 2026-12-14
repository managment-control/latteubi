# latteubi

Ubicaciones de lattes en Listo's de Lima. Mapa de las tiendas que venden Latte (bebidas frías); solo aparecen las que tienen coordenadas.

**Mapa:** https://managment-control.github.io/latteubi/

Al tocar una tienda se abre su ficha con dos enlaces a Google Maps: **Cómo llegar** (ruta) y **Google Maps** (ver el lugar).

## Agregar o cambiar tiendas

Edita `tiendas.js` y agrega un bloque como este (las coordenadas se copian de Google Maps: clic derecho sobre el lugar → copiar las coordenadas):

```js
{
  "nombre": "NOMBRE DE LA TIENDA",
  "direccion": "Dirección",
  "lat": -12.000000,
  "lng": -77.000000
},
```

El mapa se actualiza solo uno o dos minutos después de guardar.

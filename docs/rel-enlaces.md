# Cómo leer varios valores de rel en un enlace

En una revisión de enlaces, guardar solo el primer valor de rel puede ocultar información. Este ejemplo conserva la relación comercial y la indicación nofollow.

```html
<a href="/oferta/" rel="nofollow sponsored">Ver oferta</a>
```

## Prueba en el navegador

En una página de prueba que contenga el enlace anterior, ejecuta este ejemplo en la consola.

```js
const enlace = document.querySelector('a[href="/oferta/"]')
const valores = new Set([...enlace.relList].map(v => v.toLowerCase()))
console.log(valores.has('nofollow'), valores.has('sponsored'))
```

El resultado esperado es `true true`. Invierte el orden de los valores y repite la prueba. El resultado debe ser el mismo.

| Entrada | nofollow | sponsored |
|---|---|---|
| `sponsored nofollow` | sí | sí |
| `ugc nofollow` | sí | no |
| Sin atributo rel | no | no |

## Límite de la comprobación

La prueba lee el DOM en ese momento. Si un script modifica el enlace después de la carga, el resultado puede diferir del HTML inicial. Estos valores por sí solos tampoco indican si una URL está indexada.

Para revisar enlaces en una página, consulta [MapaLocal Link Inspector](https://mapalocal.es/herramientas/link-inspector/).

Heorhii Lavrynenko · Consultor de marketing y GEO · Fundador de MapaLocal

# Cómo auditar una página con un analizador SEO gratuito

Dos páginas muestran el mismo taller de bicicletas de Alicante. Las dos tienen un título grande y el mismo horario. Sin embargo, solo una declara un encabezado principal en el HTML. ¿Cómo se comprueba la diferencia?

En esta prueba usamos el motor del [Analizador SEO de MapaLocal](https://mapalocal.es/herramientas/analizador-seo/) y dos archivos estáticos de un negocio ficticio. Puedes comprobar las señales en tu navegador sin instalar nada.

**[HTML inicial](../examples/seo-audit/index.html) · [HTML corregido](../examples/seo-audit/fixed.html)**

## Qué cambió

El 18 de diciembre de 2026 ejecutamos localmente las funciones de extracción y comprobación del analizador (`extractFacts` y `runChecks`) en Miniflare. Usamos Alicante como ciudad y `https://taller.example/alicante/` como URL final simulada en ambos casos. El extractor contó 52 palabras en cada archivo.

| Señal | Antes | Después |
| --- | --- | --- |
| Título de la pestaña | `Inicio`, 6 caracteres · mejorable | 53 caracteres con servicio y ciudad · ok |
| Meta description | Ausente · error | 128 caracteres · ok |
| H1 con texto | 0 · error | 1 · ok |
| URL canónica | Ausente · mejorable | Coincide con la URL simulada · ok |
| Idioma del documento | Ausente · mejorable | `es` · ok |
| Viewport | Ausente · error | `width=device-width, initial-scale=1` · ok |
| Alicante | Solo en el texto visible · mejorable | También en el título de la pestaña · ok |

Son las siete comprobaciones que cambiaron. Los estados describen las reglas del analizador. Por ejemplo, la longitud de un título por sí sola no indica si responde bien a una búsqueda.

## Dos cambios que se pueden pasar por alto

En la primera versión, el CSS hace que este párrafo parezca un encabezado:

```html
<p class="heading">Reparación de bicicletas en Alicante</p>
```

En la segunda, el mismo texto identifica la sección principal del documento:

```html
<h1>Reparación de bicicletas en Alicante</h1>
```

El otro cambio está en la pestaña del navegador. Si un cliente abre tres talleres a la vez, «Inicio» no le ayuda a identificar cuál ofrece el servicio que necesita. Elegimos un título que se entiende fuera de contexto:

```html
<title>Reparación de bicicletas en Alicante | Taller Ejemplo</title>
```

Este cambio explica dos filas de la tabla. El analizador evalúa la longitud del título y, cuando se indica la ciudad, comprueba también si figura en él. Cambiar solo el párrafo por un H1 habría dejado la segunda señal en «mejorable».

## Cómo repetir la comprobación en el navegador

1. Descarga los dos archivos con **Download raw file** en GitHub. Abre cada archivo localmente en una pestaña. La vista de código de GitHub tiene sus propias etiquetas y daría otros resultados.
2. En las herramientas de desarrollo de cada pestaña, abre la consola. Revisa y ejecuta este fragmento de solo lectura.
3. Compara las dos tablas. El ejemplo lee la URL canónica tal como está escrita en el HTML. La dirección local del archivo empieza por `file:` y no sirve como referencia canónica.

```js
(() => {
  const meta = name =>
    document.querySelector(`meta[name="${name}"]`)?.content.trim() ?? "";
  const titulo = document.title.trim();
  const h1 = [...document.querySelectorAll("h1")]
    .filter(n => n.textContent.trim());
  console.table({
    caracteresTitulo: titulo.length,
    caracteresDescripcion: meta("description").length,
    h1ConTexto: h1.length,
    canonica: document.querySelector('link[rel="canonical"]')
      ?.getAttribute("href") ?? "ausente",
    idioma: document.documentElement.lang || "ausente",
    viewport: meta("viewport") || "ausente",
    alicanteEnTitulo: /alicante/i.test(titulo)
  });
})();
```

**Resultado esperado en el primer archivo:** 6, 0, 0, dos campos ausentes, viewport ausente y `false`. En el segundo deben aparecer 53, 128, 1, la URL de prueba, `es`, el viewport y `true`.

## Cómo trasladarlo a una web real

Introduce una URL pública de tu negocio y su ciudad en el analizador. Guarda el resultado, revisa el HTML que entrega el servidor y repite la medición tras publicar los cambios. Si reutilizas el ejemplo, sustituye el dominio reservado `.example` por la URL preferida real. No pegues la dirección de la vista de GitHub en el analizador.

El motor lee el HTML recibido. La consola muestra el documento que hay en el navegador después de ejecutar JavaScript. Estos dos archivos no tienen scripts, pero en una tienda real una plantilla puede modificar el título después de cargar la página.

En la prueba local simulamos las señales de red. Por eso omitimos la puntuación global, la velocidad, las redirecciones y el estado del servidor. Tampoco se verificó la indexación en Google. El ejemplo sigue siendo breve y carece de teléfono y datos estructurados de negocio local. Añadir datos ficticios para subir la puntuación sería un error.

Las reglas asignan los estados. La IA del servicio ayuda a interpretar los resultados y ordenar las tareas. Antes de aplicar sus sugerencias, confirma que los servicios y la zona de atención coinciden con la realidad del negocio.

[Más herramientas para negocios](https://mapalocal.es/herramientas/) · [Otra prueba práctica sobre enlaces](rel-enlaces.md)

**[Heorhii Lavrynenko](https://mapalocal.es/equipo/heorhii-lavrynenko/)** · Consultor de marketing y GEO, fundador de MapaLocal · Comunitat Valenciana

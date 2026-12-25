# Cómo comprobar los céntimos de un presupuesto antes de enviarlo

En la [plantilla de presupuesto de MapaLocal](https://mapalocal.es/herramientas/plantilla-presupuesto/) introduce dos conceptos con precios sin IVA. Deja el descuento y la retención a cero. Son casos de prueba con datos ficticios para comparar la pantalla y el PDF.

| Concepto | Cantidad | Precio unitario | Importe |
|---|---:|---:|---:|
| Impresión | 3 | 19,95 € | 59,85 € |
| Embalaje | 2 | 4,75 € | 9,50 € |

Con un tipo de prueba del 21 % aplicado sobre la base conjunta de 69,35 €, la cuota redondeada al céntimo es 14,56 € y el total esperado es **83,91 €**.

## Una referencia reproducible con Python 3

```python
from decimal import Decimal as D, ROUND_HALF_UP

def comprobar(lineas, tipo):
    base = sum(n * D(precio) for n, precio in lineas)
    cuota = (base * D(tipo) / 100).quantize(D("0.01"), rounding=ROUND_HALF_UP)
    return base, cuota, base + cuota

pedido = [(3, "19.95"), (2, "4.75")]
assert comprobar(pedido, "21") == (D("69.35"), D("14.56"), D("83.91"))
assert comprobar(pedido, "0")[2] == D("69.35")
assert comprobar([(3, "19.95")], "21")[2] == D("72.42")
assert comprobar([(1, "0.50")], "21")[1] == D("0.11")
```

## Si hay un céntimo de diferencia

La impresión por separado da 12,57 € de cuota y el embalaje 2,00 €. Si sumas las cuotas redondeadas por línea obtienes 14,57 €. Al calcular sobre la base conjunta salen 14,56 €. Antes de registrar una incidencia comprueba dónde se aplica el redondeo.

Borra la segunda línea, vuelve a generar el PDF y comprueba que tanto la base como el total cambian. Anota el tipo aplicado, las líneas y el resultado en cada formato. Con eso se puede reproducir una discrepancia sin compartir datos de clientes.

Heorhii Lavrynenko · Consultor de marketing y GEO, fundador de MapaLocal


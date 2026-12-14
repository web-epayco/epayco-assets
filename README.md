# epayco-assets
Recursos graficos de ePayco.

## Carrusel de medios de pago (iframe)

`carousel/` sirve el carrusel de medios de pago de Davipay para insertar con un iframe en cualquier sitio:

```html
<iframe src="https://web-epayco.github.io/epayco-assets/carousel/?tema=claro"
  title="Medios de pago aceptados con Davipay" width="100%" height="68"
  style="border:0;overflow:hidden" loading="lazy"></iframe>
```

- `?tema=claro` para fondos claros y `?tema=oscuro` para fondos oscuros. El fondo es transparente.
- Una sola página sin dependencias (CSS y JS en línea) y los logos en `carousel/logos/claro` y `carousel/logos/oscuro`.
- Tiene botón de pausa, se detiene con el cursor o el foco encima y queda quieto con «reducir movimiento».
- Los códigos del carrusel anterior siguen funcionando: sin `tema` se lee `view=light|dark|both`
  (por defecto `both`) y cada carrusel va sobre su panel blanco u oscuro. El contenido se centra en el alto del iframe.

Los archivos se generan desde el repo del sitio (`recursos-graficos-v3/carrusel/armar.py`), a partir de la pieza
«logos de medios de pago extendidos». Para cambiar un logo, regenerarlos allá y copiar `out/` a `carousel/`.

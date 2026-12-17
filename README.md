![Sin Popunder: ve tu serie sin ventanas emergentes y pasa al episodio siguiente con un clic](docs/portada.png)

# Sin Popunder

**Extensión para Brave y Chrome que evita las ventanas emergentes de los sitios de anime y streaming.**
Le das al play y se reproduce, sin pestañas de publicidad de por medio.

[**⬇ Descargar**](https://github.com/camiloceacarvajal/sin-popunder/archive/refs/heads/main.zip) · [Instalar](#instalar) · [Preguntas](#preguntas) · [Detalles técnicos](docs/DETALLES.md)

## Qué cambia

| Sin la extensión | Con la extensión |
|---|---|
| Cada clic abre una pestaña de publicidad | No se abre nada |
| Hay que hacer clic 3 o 4 veces para darle al play | El primer clic llega al reproductor |
| El anuncio se lleva tu pestaña a otra página | Te devuelve a tu episodio |
| Al terminar, buscas a mano el episodio siguiente | Aparece un botón para pasar al siguiente |
| Eliges el mismo reproductor en cada episodio | Recuerda cuál usas y lo elige por ti |

No bloquea los anuncios de la página: solo evita que abran ventanas. Por eso el sitio no suele pedirte que «desactives el bloqueador».

## Instalar

1. [**Descarga el ZIP**](https://github.com/camiloceacarvajal/sin-popunder/archive/refs/heads/main.zip) y descomprímelo en una carpeta que no vayas a borrar.
2. Escribe `brave://extensions` en la barra de direcciones (en Chrome, `chrome://extensions`).
3. Enciende **Modo de desarrollador**, arriba a la derecha.
4. Pulsa **Cargar descomprimida** y elige la carpeta `sin-popunder-main`.

Listo. Entra a tu sitio y dale al play.

**¿Tu sitio no está en la lista?** Ábrelo, pulsa el icono de la extensión y luego **Añadir el sitio de esta pestaña**.

## El episodio siguiente

![Tarjeta «A continuación, Episodio 8» con el botón Reproducir sobre el video](docs/siguiente-episodio.png)

Poco más de un minuto antes del final aparece esta tarjeta. Pulsa **Reproducir** para saltar, o la **×** para seguir viendo los créditos. Si no la tocas, se va sola.

## El panel

<img src="docs/panel.png" width="330" align="right" alt="Panel de la extensión con el contador, los modos y las opciones">

Se abre con el icono de la extensión. Lo principal:

- **Silencioso:** no se abre ninguna ventana. Viene así.
- **Apoyo al sitio:** la publicidad se abre al fondo unos segundos y se cierra sola. Sirve si quieres que el sitio cobre su anuncio.
- **Pausar 5 minutos:** la apaga un rato, por si algo no carga.
- **Siguiente episodio:** cuánto antes avisa y si avanza sola.
- **Sitios vigilados:** los sitios donde actúa.

<br clear="right">

## Preguntas

<details>
<summary><b>¿Por qué pide permiso para todos los sitios?</b></summary>

El reproductor suele venir de otra dirección distinta a la del sitio, y la extensión necesita llegar hasta ahí. Solo actúa en los sitios de tu lista: en el banco o en el correo no hace nada.
</details>

<details>
<summary><b>¿Envía mis datos a alguna parte?</b></summary>

No. No se conecta a ningún servidor. La lista de sitios, el contador y el historial quedan en tu navegador.
</details>

<details>
<summary><b>Se sigue abriendo una ventana, ¿qué hago?</b></summary>

Revisa que el sitio esté en **Sitios vigilados**. Si está, mira **Últimas bloqueadas** en el panel y abre un [issue](https://github.com/camiloceacarvajal/sin-popunder/issues) con esas líneas.
</details>

<details>
<summary><b>¿Cómo la actualizo o la quito?</b></summary>

Para actualizar, descarga el ZIP otra vez, reemplaza la carpeta y pulsa la flecha circular de la extensión en `brave://extensions`. Para quitarla, usa el botón **Quitar** en esa misma página.
</details>

## Para quien programa

JavaScript sin dependencias, Manifest V3, 71 pruebas. La idea central: en vez de bloquear la ventana, le entrega al sitio una ventana falsa, así el anuncio cree que se abrió y no insiste. Está explicado en [docs/DETALLES.md](docs/DETALLES.md).

## Licencia

[MIT](LICENSE)

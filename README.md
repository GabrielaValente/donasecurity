# Donas Security | Landing page

Landing page estatica em HTML, CSS e JavaScript para publicar no GitHub Pages sem Node, build ou dependencias de instalacao.

## Como editar as fotos dos eventos

1. Adicione a foto em `assets/`, por exemplo `assets/evento-01.jpg`.
2. No `index.html`, procure `EVENTO 01` e substitua a `div` de classe `event-photo-placeholder` por:

```html
<img class="event-photo-real" src="assets/evento-01.jpg" alt="Descricao acessivel da foto">
```

3. Atualize o `figcaption` do mesmo cartao com titulo, cidade/data e legenda da participacao.
4. Os cartoes 04 a 11 ficam em uma lista expansivel (`details`).

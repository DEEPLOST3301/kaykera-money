# KAYKERA_MONEY

Marca clássica de geopolítica, tecnologia e conhecimento, assinada por Hermes. Blog estático de uma página (`index.html` + `logo.jpg`), sem framework e sem build.

## Nova publicação

Abra `index.html`, localize o array `POSTS` no `<script>` e adicione um objeto **no topo** (mais recente primeiro):

```js
{
  tag: "FILOSOFIA",          // etiqueta (use urgent: true para o selo vinho)
  date: "15 de dezembro de 2026",
  title: "Título da publicação",
  text: ["Primeiro parágrafo.", "Segundo parágrafo."],
  source: { label: "Veículo, data", url: "https://..." } // opcional
},
```

## Publicar

GitHub Pages: Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

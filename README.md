# Biblioteca de Criativos

Painel de referência de formatos de anúncio em vídeo, com guia de cada formato e checklist de produção (3 criativos por formato, 48 no total).

- `index.html`: o painel inteiro (HTML, CSS e JS sem dependências).
- `videos/`: um vídeo de referência por formato (o nome do arquivo é o id do formato).
- `capas/`: quadro de capa de cada vídeo.

O progresso da checklist fica salvo no navegador de quem abre (localStorage).

Para trocar um vídeo, substitua o arquivo em `videos/` mantendo o nome e gere a capa:

```bash
ffmpeg -ss 1.5 -i videos/NOME.mp4 -frames:v 1 -vf scale=360:-2 -q:v 5 capas/NOME.jpg
```

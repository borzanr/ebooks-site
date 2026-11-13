# ebooks.borzanti.com

Página única com os livros interativos (Poe e Drácula), feita para o link da bio das redes.
Montada em 13/11/2026.

## Links para usar
- TikTok (bio): `https://ebooks.borzanti.com/?src=tiktok`
- Outras origens: `?src=instagram`, `?src=youtube` e assim por diante. O valor vira `utm_source` no
  link da Play, com `utm_medium=bio`. Sem `?src=`, sai `utm_source=ebooks&utm_medium=web`.
- `?lang=pt` ou `?lang=en` forçam o idioma. Sem isso, a página segue o idioma do celular.

## Publicar (como os outros sites, no GitHub Pages)
1. Criar o repositório `ebooks-site` no GitHub e subir esta pasta.
2. Settings → Pages → branch `main`, pasta raiz. O domínio vem do arquivo `CNAME`.
3. No DNS do borzanti.com, criar `ebooks` como CNAME para `borzanr.github.io` (igual ao `poe`).
4. Esperar o certificado e marcar "Enforce HTTPS".

## Manutenção
- O lançamento mais novo fica em cima, com o selo NOVO/NEW. Quando sair o próximo livro, basta
  copiar um bloco `<a class="book">`.

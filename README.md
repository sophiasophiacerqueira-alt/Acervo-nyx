# Castelo de Vidro

Acervo de poemas, sonetos, prosa poética, cartas e esboços de história, com playlists ligadas a cada texto.

São dois arquivos, `index.html` e `banner.gif` (o banner animado do topo), sem instalação e sem servidor: basta abrir o `index.html` no navegador. Mantenha os dois na mesma pasta.

## Como usar

- **Abrir:** dê dois cliques no `index.html`.
- **Escrever:** “+ Novo texto”. Escolha a forma (poema, soneto, prosa, carta, esboço), a coleção e o ano. Para sonetos, o acervo confere se as estrofes estão em 4-4-3-3 ou 4-4-4-2.
- **Ler:** busca por título ou verso, filtros por forma e favoritos, letra maior ou menor, copiar texto.
- **Playlists:** crie, adicione músicas e ligue cada playlist a um poema.

## Onde ficam os textos

Os textos ficam guardados no navegador em que você usa o acervo (localStorage). Outro navegador ou outro aparelho começa com os textos iniciais.

Use **Exportar backup** para baixar um `.json` com tudo, e **Importar backup** para levar o acervo para outro navegador ou aparelho. Guarde os backups no Drive.

## Publicar no GitHub Pages

1. Crie um repositório e envie `index.html`, `banner.gif` e este `README.md`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em alguns minutos o acervo fica em `https://<seu-usuario>.github.io/<repositorio>/`.

Atenção: os textos iniciais estão escritos dentro do `index.html`. Num repositório público, qualquer pessoa pode lê-los. Se quiser que fiquem só com você, use um repositório privado (o GitHub Pages em repositório privado exige plano pago), ou apague os textos do bloco `SEED` no `index.html` antes de publicar e use “Importar backup” para carregar os seus.

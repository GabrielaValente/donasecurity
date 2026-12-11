# Donas Security | Landing page

Landing page estatica em HTML, CSS e JavaScript para publicar no GitHub Pages sem Node, build ou dependencias de instalacao.

## Estrutura

```text
index.html                 # pagina principal
styles.css                 # estilos, componentes e responsividade
script.js                  # interacoes do menu e ano no rodape
.nojekyll                  # evita processamento Jekyll no GitHub Pages
assets/
  logo-donas-security.png
  favicon.png
  encontro-donas-cafe.webp
  comunidade-donas.webp
  formatura-trilha.webp
  registro-formatura.jpg
```

## Publicar usando GitHub Pages (sem terminal)

1. Entre em https://github.com e crie um repositorio (por exemplo, `donas-security-site`).
2. Em `Add file` > `Upload files`, envie o **conteudo** desta pasta, sem adicionar uma pasta envoltoria. Verifique que `index.html` esta na raiz do repositorio ao lado de `styles.css` e `script.js`.
3. Clique em `Commit changes`.
4. Acesse `Settings` > `Pages`.
5. Em `Build and deployment`, marque `Source: Deploy from a branch`.
6. Em `Branch`, escolha `main` e `/ (root)`, e clique em `Save`.
7. Depois que o GitHub concluir a publicacao, encontre o endereco em `Settings` > `Pages` > `Visit site`. Para um repositorio de projeto, o endereco costuma ser `https://SEU-USUARIO.github.io/donas-security-site/`.

Veja a documentacao oficial: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Publicar usando terminal (alternativa)

Dentro da pasta do projeto:

```bash
git init
git add .
git commit -m "Publica site Donas Security"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/donas-security-site.git
git push -u origin main
```

Antes de executar, crie o repositorio vazio na sua conta e substitua `SEU-USUARIO`. Depois habilite o GitHub Pages em `Settings` > `Pages`, conforme acima.

## Conteudo ja incluido

- Trilha de estudos: 60 inscritas, 20 selecionadas e 5 concluintes em 2025.
- Donas Cafe: 8 encontros em 2025 + 7 em 2026 (informado ate o momento) = 15 encontros.
- 11 participacoes em eventos, com 11 espacos para fotos e legendas, sem dados de eventos inventados.
- Botao do Apoia.se: https://apoia.se/donasecurity
- Instagram: https://www.instagram.com/donasecurity/
- Contato: donasec.redes@gmail.com

## Como editar as fotos dos eventos

1. Adicione a foto em `assets/`, por exemplo `assets/evento-01.jpg`.
2. No `index.html`, procure `EVENTO 01` e substitua a `div` de classe `event-photo-placeholder` por:

```html
<img class="event-photo-real" src="assets/evento-01.jpg" alt="Descricao acessivel da foto">
```

3. Atualize o `figcaption` do mesmo cartao com titulo, cidade/data e legenda da participacao.
4. Os cartoes 04 a 11 ficam em uma lista expansivel (`details`).

## Antes de divulgar

- Confirme autorizacoes de uso publico das fotos.
- Troque os espacos reservados para fotos de eventos por registros reais.
- Atualize os totais de 2026 conforme ocorrerem novos encontros.
- Apos conhecer a URL definitiva, no `index.html`, altere `og:image` para um endereco HTTPS absoluto para melhorar a previa ao compartilhar em redes sociais.

Este site e um projeto estatico: todas as referencias locais usam caminhos relativos e devem funcionar em subpastas do GitHub Pages.

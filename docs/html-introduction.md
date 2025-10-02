# 📘 Material de Aula – HTML5

## 1. Introdução ao HTML

* **HTML (HyperText Markup Language)** é a linguagem padrão para criação de páginas web.
* Sua função é **estruturar o conteúdo** que será exibido no navegador (textos, imagens, links, vídeos, tabelas etc.).
* Não é linguagem de programação, e sim uma **linguagem de marcação**.
* O HTML funciona em conjunto com:

  * **CSS (Cascading Style Sheets)** → estilização.
  * **JavaScript** → interatividade.

---

## 2. História do HTML

* **1991** – Criado por Tim Berners-Lee (CERN).
* **1995** – HTML 2.0: padronização inicial.
* **1997** – HTML 3.2 e 4.0: novas tags, tabelas, frames.
* **1999** – HTML 4.01: amplamente usado.
* **2008** – Surge o HTML5 (com apoio do WHATWG/W3C).
* **2014** – HTML5 oficializado como padrão.
* **Principais novidades do HTML5:**

  * Novas **tags semânticas** (`<header>`, `<section>`, `<article>`, `<footer>`...).
  * Suporte nativo a **áudio, vídeo, canvas**.
  * **APIs integradas** (geolocalização, localStorage, WebSockets...).
  * Melhor acessibilidade e SEO.

---

## 3. Estrutura Básica de um Documento HTML5

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Primeira Página HTML5</title>
</head>
<body>
    <h1>Olá, mundo!</h1>
    <p>Este é meu primeiro documento em HTML5.</p>
</body>
</html>
```

**Explicação:**

* `<!DOCTYPE html>` → indica que é HTML5.
* `<html>` → raiz do documento.
* `<head>` → informações sobre a página (não aparecem no conteúdo).
* `<meta charset="UTF-8">` → suporte a acentos e caracteres especiais.
* `<body>` → onde fica o conteúdo visível.

---

## 4. Principais Tags do HTML5

### 4.1. Títulos e Parágrafos

```html
<h1>Título Principal</h1>
<h2>Subtítulo</h2>
<p>Um parágrafo de texto.</p>
```

* `<h1>` até `<h6>` → níveis de títulos.
* `<p>` → parágrafos.

---

### 4.2. Links e Imagens

```html
<a href="https://www.google.com" target="_blank">Ir para o Google</a>
<img src="imagem.jpg" alt="Descrição da imagem" width="300">
```

* `<a>` → cria links.
* `<img>` → insere imagens (sempre usar `alt` por acessibilidade).

---

### 4.3. Listas

```html
<ul>
  <li>Item de lista não ordenada</li>
  <li>Outro item</li>
</ul>

<ol>
  <li>Item 1 de lista ordenada</li>
  <li>Item 2</li>
</ol>
```

* `<ul>` → lista não ordenada (com marcadores).
* `<ol>` → lista ordenada (numerada).
* `<li>` → item da lista.

---

### 4.4. Tabelas

```html
<table border="1">
  <thead>
    <tr>
      <th>Nome</th>
      <th>Idade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Ana</td>
      <td>20</td>
    </tr>
  </tbody>
</table>
```

* `<table>` → tabela.
* `<thead>`, `<tbody>`, `<tfoot>` → seções.
* `<tr>` → linha.
* `<th>` → cabeçalho.
* `<td>` → célula.

---

### 4.5. Formulários

```html
<form action="/enviar" method="post">
  <label for="nome">Nome:</label>
  <input type="text" id="nome" name="nome" required>
  
  <label for="email">Email:</label>
  <input type="email" id="email" name="email">
  
  <label for="idade">Idade:</label>
  <input type="number" id="idade" name="idade">
  
  <input type="submit" value="Enviar">
</form>
```

* `<form>` → cria formulários.
* `<input>` → vários tipos: `text`, `email`, `password`, `number`, `date`, `checkbox`, `radio` etc.
* `<label>` → melhora acessibilidade.

---

### 4.6. Multimídia

```html
<video controls width="400">
  <source src="video.mp4" type="video/mp4">
  Seu navegador não suporta vídeo.
</video>

<audio controls>
  <source src="musica.mp3" type="audio/mpeg">
  Seu navegador não suporta áudio.
</audio>
```

* `<video>` e `<audio>` → suportam reprodução sem plugins externos.

---

### 4.7. Tags Semânticas (HTML5)

```html
<header>Topo do site</header>
<nav>Menu de navegação</nav>
<main>
  <section>
    <article>
      <h2>Notícia</h2>
      <p>Conteúdo do artigo...</p>
    </article>
  </section>
</main>
<aside>Conteúdo lateral</aside>
<footer>Rodapé</footer>
```

* `<header>` → cabeçalho.
* `<nav>` → navegação.
* `<main>` → conteúdo principal.
* `<section>` → seção temática.
* `<article>` → conteúdo independente (ex.: post de blog).
* `<aside>` → conteúdo secundário.
* `<footer>` → rodapé.

---

## 5. Boas Práticas

* Sempre usar **tags semânticas** para melhor SEO e acessibilidade.
* Usar **atributo `alt`** em imagens.
* Estruturar o código com **indentação**.
* Usar `lang="pt-BR"` no `<html>` para indicar idioma.
* Validar o HTML em: [https://validator.w3.org/](https://validator.w3.org/).

---

## 6. Exercícios para os Alunos

1. Criar uma página simples com título, parágrafo, imagem e link.
2. Montar uma lista de compras usando `<ul>` e `<ol>`.
3. Criar uma tabela com 3 colunas e 5 linhas.
4. Desenvolver um formulário de cadastro de usuário.
5. Criar um mini-site com cabeçalho, navegação, conteúdo principal e rodapé.

---

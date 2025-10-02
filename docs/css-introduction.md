# 🎨 Material de Aula – CSS3

## 1. Introdução ao CSS

* **CSS (Cascading Style Sheets)** é a linguagem usada para **estilizar** páginas web.
* O HTML organiza o **conteúdo**; o CSS define a **aparência** (cores, fontes, layouts, espaçamentos).
* Criado para separar **estrutura** (HTML) de **estilo** (CSS), facilitando manutenção e reaproveitamento.

---

## 2. História do CSS

* **1996** – CSS1: primeira versão oficial.
* **1998** – CSS2: adiciona posicionamento, z-index, media types.
* **1999–2000** – Popularização nos navegadores.
* **2011** – CSS3: modularização e grandes avanços.
* **Hoje**: CSS3 é padrão e continua em evolução (CSS4 não existe oficialmente; são apenas novos módulos adicionados ao CSS3).

**Principais novidades do CSS3:**

* Bordas arredondadas (`border-radius`).
* Sombras em textos e elementos (`box-shadow`, `text-shadow`).
* Gradientes (`linear-gradient`, `radial-gradient`).
* Animações e transições.
* Flexbox e Grid para layouts modernos.

---

## 3. Como usar o CSS

### Inline (no elemento HTML)

```html
<p style="color: blue;">Texto em azul</p>
```

### Interno (no `<style>` dentro do `<head>`)

```html
<head>
  <style>
    p { color: red; }
  </style>
</head>
```

### Externo (arquivo separado `.css`) → **melhor prática**

```html
<link rel="stylesheet" href="estilo.css">
```

```css
/* arquivo estilo.css */
p {
  color: green;
}
```

---

## 4. Seletores CSS

### Seletores Simples

```css
p { color: blue; }     /* Seleciona todas as tags <p> */
#idExemplo { color: red; }  /* Seleciona um elemento pelo ID */
.classeExemplo { color: green; } /* Seleciona elementos pela classe */
```

### Seletores Combinados

```css
div p { color: blue; }   /* Todos os <p> dentro de <div> */
div > p { color: red; }  /* Apenas <p> filhos diretos de <div> */
p:hover { color: orange; } /* Efeito hover */
```

---

## 5. Principais Propriedades de CSS

### 5.1. Cores e Fontes

```css
body {
  background-color: #f0f0f0; /* cor de fundo */
  color: #333;              /* cor do texto */
  font-family: Arial, sans-serif; /* família da fonte */
  font-size: 16px;          /* tamanho da fonte */
  text-align: center;       /* alinhamento */
}
```

### 5.2. Bordas e Espaçamento

```css
div {
  border: 2px solid black;  /* borda sólida */
  border-radius: 10px;      /* borda arredondada */
  margin: 20px;             /* espaço externo */
  padding: 15px;            /* espaço interno */
}
```

### 5.3. Dimensões

```css
img {
  width: 200px;   /* largura */
  height: auto;   /* altura proporcional */
  max-width: 100%; /* responsivo */
}
```

### 5.4. Background

```css
body {
  background-image: url('fundo.jpg');
  background-size: cover;   /* cobre toda a tela */
  background-repeat: no-repeat;
  background-attachment: fixed; /* efeito parallax */
}
```

---

## 6. Layouts Modernos

### 6.1. Flexbox

```css
.container {
  display: flex;
  justify-content: space-between; /* espaçamento horizontal */
  align-items: center;           /* alinhamento vertical */
}
```

### 6.2. Grid

```css
.container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr; /* 3 colunas */
  gap: 10px; /* espaçamento entre colunas/linhas */
}
```

---

## 7. Transições e Animações

### Transição

```css
button {
  background: blue;
  transition: background 0.3s;
}
button:hover {
  background: red;
}
```

### Animação

```css
@keyframes girar {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
img {
  animation: girar 5s infinite linear;
}
```

---

## 8. Responsividade (Media Queries)

```css
body {
  font-size: 18px;
}

@media (max-width: 768px) {
  body {
    font-size: 14px; /* fonte menor em telas pequenas */
  }
}
```

---

## 9. Boas Práticas

* Usar **classes** em vez de IDs para estilizar múltiplos elementos.
* Separar **HTML (estrutura)** e **CSS (estilo)** em arquivos distintos.
* Usar **cores contrastantes** para acessibilidade.
* Validar CSS em: [https://jigsaw.w3.org/css-validator/](https://jigsaw.w3.org/css-validator/).

---

## 10. Exercícios para os Alunos

1. Criar uma página HTML com parágrafos e mudar a cor do texto usando CSS.
2. Estilizar uma lista para parecer um menu horizontal.
3. Criar uma caixa com bordas arredondadas, sombra e fundo colorido.
4. Montar um layout com **Flexbox** contendo 3 colunas.
5. Fazer um botão que mude de cor ao passar o mouse.
6. Usar **media queries** para alterar o layout em telas pequenas.

---

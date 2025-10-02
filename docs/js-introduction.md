# ⚡ Material de Aula – JavaScript (ES6+)

## 1. Introdução

* **JavaScript (JS)** é uma linguagem de programação criada para dar **interatividade** às páginas web.
* Junto com **HTML (estrutura)** e **CSS (estilo)**, forma a **trindade da web**.
* Roda diretamente no **navegador** (lado do cliente), mas também no **servidor** (Node.js).
* É **interpretada, dinâmica e orientada a objetos**.

---

## 2. História do JavaScript

* **1995** – Criado por Brendan Eich na Netscape em apenas 10 dias.
* **1996** – Ganha suporte em outros navegadores.
* **1997** – Padronizado como **ECMAScript (ES)**.
* **2009** – Surge o **Node.js**, levando o JS para o backend.
* **2015** – Lançado o **ES6 (ECMAScript 2015)**, a maior atualização até hoje.
* Hoje: JavaScript é a **linguagem mais usada do mundo** segundo várias pesquisas (StackOverflow, GitHub).

---

## 3. Como usar JavaScript

### Inline (no HTML)

```html
<button onclick="alert('Olá!')">Clique aqui</button>
```

### Interno (em `<script>`)

```html
<script>
  console.log("Olá, mundo!");
</script>
```

### Externo (melhor prática – arquivo `.js`)

```html
<script src="script.js"></script>
```

---

## 4. Conceitos Básicos

### 4.1. Variáveis

```javascript
let nome = "Ana";     // variável mutável
const idade = 20;     // constante (não pode ser reatribuída)
var cidade = "SP";    // (forma antiga, evitar usar)
```

### 4.2. Tipos de Dados

* **String** → `"Olá"`
* **Number** → `10`, `3.14`
* **Boolean** → `true`, `false`
* **Array** → `["maçã", "banana", "uva"]`
* **Object** → `{nome: "Ana", idade: 20}`

### 4.3. Operadores

```javascript
let soma = 5 + 3;   // 8
let mult = 4 * 2;   // 8
let comp = 10 > 5;  // true
```

---

## 5. Estruturas de Controle

### Condicionais

```javascript
let idade = 18;

if (idade >= 18) {
  console.log("Maior de idade");
} else {
  console.log("Menor de idade");
}
```

### Laços

```javascript
for (let i = 0; i < 5; i++) {
  console.log("Número " + i);
}

let frutas = ["maçã", "banana", "uva"];
for (let fruta of frutas) {
  console.log(fruta);
}
```

---

## 6. Funções

```javascript
function soma(a, b) {
  return a + b;
}
console.log(soma(2, 3)); // 5

// Arrow function
const multiplicar = (a, b) => a * b;
console.log(multiplicar(4, 2)); // 8
```

---

## 7. Manipulação do DOM

* O **DOM (Document Object Model)** permite acessar e alterar elementos HTML com JS.

```html
<h1 id="titulo">Olá</h1>
<button onclick="mudarTexto()">Clique</button>

<script>
  function mudarTexto() {
    document.getElementById("titulo").innerText = "Texto alterado!";
  }
</script>
```

---

## 8. Eventos

```html
<button id="btn">Clique aqui</button>

<script>
  const botao = document.getElementById("btn");
  botao.addEventListener("click", () => {
    alert("Botão clicado!");
  });
</script>
```

---

## 9. Objetos e Arrays

### Objetos

```javascript
let pessoa = {
  nome: "Carlos",
  idade: 25
};
console.log(pessoa.nome); // Carlos
```

### Arrays

```javascript
let numeros = [1, 2, 3, 4];
numeros.push(5);   // adiciona elemento
console.log(numeros.length); // 5
```

---

## 10. Recursos Modernos (ES6+)

### Template Strings

```javascript
let nome = "Ana";
console.log(`Bem-vinda, ${nome}!`);
```

### Desestruturação

```javascript
let pessoa = { nome: "João", idade: 30 };
let { nome, idade } = pessoa;
console.log(nome, idade);
```

### Spread Operator

```javascript
let numeros = [1, 2, 3];
let novos = [...numeros, 4, 5];
console.log(novos);
```

---

## 11. Boas Práticas

* Usar sempre `let` e `const` em vez de `var`.
* Nomear variáveis e funções de forma clara.
* Separar **HTML, CSS e JS** em arquivos distintos.
* Usar `===` em vez de `==` (comparação estrita).
* Indentar e comentar o código.

---

## 12. Exercícios para os Alunos

1. Criar um programa que peça o nome do usuário e exiba uma mensagem de boas-vindas.
2. Criar um contador que vai de 1 a 10 usando `for`.
3. Fazer um botão que, ao clicar, troca a cor de fundo da página.
4. Criar um array de frutas e exibir todos os itens no console.
5. Criar uma função que receba dois números e retorne a soma.
6. Criar uma página com um input e botão: ao digitar algo no input e clicar, mostrar esse texto em um `<p>`.

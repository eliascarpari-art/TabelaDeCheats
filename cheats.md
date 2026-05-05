# Cheats Sheet: Desenvolvimento Web
**Autor:** Eliã Davi Scarpari

---

## 🧱 HTML5 


| Tag | Descrição |
| :--- | :--- |
| `<header>` | Topo ou cabeçalho de uma página ou seção. |
| `<nav>` | Bloco de links de navegação (menu). |
| `<main>` | Conteúdo principal e exclusivo da página. |
| `<section>` | Seção genérica de conteúdo relacionado. |
| `<article>` | Conteúdo independente e completo (post, notícia). |
| `<aside>` | Conteúdo lateral ou relacionado (barra lateral, anúncios). |
| `<div>` | Container genérico para agrupar elementos (sem valor semântico). |
| `<p>` | Cria um parágrafo de texto. |
| `<a>` | Cria um link. Atributo principal: `href`. |
| `<ul>` / `<li>` | Lista não ordenada e seus itens. |
| `<img>` | Insere uma imagem. Atributo: `src` e `alt`. |
| `<footer>` | Rodapé da página ou seção. |
| `<br>` | Quebra de linha forçada. |
| `<input>` | Campo para entrada de dados do usuário. |
| `<button>` | Cria um botão clicável. |

---

## 🎨 CSS3 
*O CSS controla a aparência visual dos elementos.*

### Texto e Cores
- `color: blue;`: Muda a cor do texto.
- `background-color: yellow;`: Muda a cor de fundo.
- `font-size: 16px;`: Define o tamanho da fonte.
- `font-family: 'Arial';`: Define o tipo da fonte.
- `font-weight: bold;`: Define o peso da fonte (negrito).
- `text-align: center;`: Alinha o texto ao centro.
- `text-decoration: none;`: Remove decorações (como sublinhado de links).

### Box Model e Layout
- `width` / `height`: Define largura e altura.
- `margin: 10px;`: Espaço externo ao elemento.
- `padding: 15px;`: Espaço interno (entre borda e conteúdo).
- `border: 1px solid black;`: Cria uma borda ao redor.
- `border-radius: 8px;`: Arredonda os cantos da borda.
- `display: block;`: Faz o elemento ocupar a largura total.
- `display: flex;`: Ativa o modo Flexbox para alinhamento avançado.

### Interatividade
- `opacity: 0.5;`: Define a transparência (0 a 1).
- `cursor: pointer;`: Muda o cursor para a "mãozinha" de clique.
- `.classe:hover { transform: scale(1.2); }`: Efeito de zoom ao passar o mouse.

---

## ⚡ JavaScript 

### Variáveis e Controle
- `let`: Variável com escopo de bloco (pode mudar).
- `const`: Constante (não pode ser reatribuída).
- `console.log()`: Exibe mensagens no console de inspeção.
- `if / else`: Estrutura condicional.
- `for`: Laço de repetição.
- `function`: Declaração de bloco de código reutilizável.

### Assincronismo e APIs
- `async / await`: Trabalha com tarefas que demoram (ex: carregar dados).
- `fetch()`: Faz requisições para URLs ou APIs.
- `method: 'GET' | 'POST' | 'DELETE'`: Tipos de requisição HTTP.
- `JSON.stringify()`: Converte Objeto JS em String JSON.
- `JSON.parse()`: Converte String JSON em Objeto JS.

### Manipulação do DOM
- `document.getElementById('id')`: Seleciona um elemento pelo ID.
- `.value`: Obtém o valor de um campo de entrada (input).
- `.innerText`: Altera o texto visível de um elemento.
- `.innerHTML`: Altera o conteúdo HTML interno.
- `.addEventListener('click', ...)`: Escuta eventos de clique.
- `.classList.add('classe')`: Adiciona uma classe CSS dinamicamente.

---

## 📱 Conceitos: PWA e Armazenamento
- **PWA (Progressive Web App):** Site que se comporta como um app nativo.
- **Service Worker:** Script que gerencia o modo offline e cache.
- **Manifest.json:** Arquivo com ícones e cores do app.
- **Cache Storage:** Guarda arquivos estáticos (HTML/CSS/JS).
- **IndexedDB:** Banco de dados robusto no navegador.
- **LocalStorage:** Armazena dados simples em chave-valor.
- **API:** Interface para comunicação entre sistemas.
- **HTTP / HTTPS:** Protocolos de transferência de dados (S = Seguro).

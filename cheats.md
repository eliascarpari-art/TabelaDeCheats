#### Autor : Eliã Davi Scarpari


# Cheats Sheet


### HTML

```
<header>Define o topo ou cabeçalho do site ou de uma seção</header>,

<h1>Define o título principal da página</h1>

<nav>,Define o bloco de links de navegação (o menu)</nav>

<main>,Envolve o conteúdo principal e exclusivo da página</main>

<section>Define uma seção específica de conteúdo dentro da página</section>

<article>Define um artigo ou post independente e completo</article>

<aside>Define uma barra lateral ou conteúdo relacionado como anúncios</aside>

<div>Uma caixa genérica usada para agrupar e organizar elementos</div>

<p>Cria um parágrafo para textos comuns</p>

<a>Cria um link para levar o usuário a outra página.</a>

<ul>,Cria uma lista com marcadores</ul>

<li>Define cada item dentro de uma lista</li>

<img>Comando para inserir uma imagem 

<footer>Define o rodapé no final da página</footer>

<br> Comando usado para pular linha

<input>Cria um lugar para o usuario digitar

<button>Cria um botao </button>




```
### CSS

```
color: blue; Muda a cor do texto.

background-color: yellow;  Muda a cor de fundo do elemento.

font-size: 20px;  Altera o tamanho da letra.

font-family: Arial;  Escolhe o tipo da fonte (estilo da letra).

font-weight: bold;  Deixa o texto em negrito.

text-align: center;  Centraliza o texto na página.

text-decoration: none;  Remove o sublinhado de links.

width: 100%;  Define a largura do elemento.

height: 500px;  Define a altura do elemento.

margin: 10px; Cria espaço do lado de fora do elemento.

padding: 15px; Cria espaço do lado de dentro (entre a borda e o texto).

border: 1px solid black; Cria uma linha de borda ao redor.

border-radius: 8px; Deixa as pontas da caixa arredondadas.

display: block; Faz o elemento ocupar a linha inteira.

display: flex; Ajuda a colocar elementos um ao lado do outro de forma organizada.

opacity: 0.5; Define a transparência (vai de 0 até 1).

cursor: pointer; Transforma a seta do mouse naquela "mãozinha" de clique.

.icone:hover {transform: scale(1.2);/} Faz o icone aumentar o tamanho quando estiver com o mouse encima.
```


### Java Script

```
let: Declara uma variável que pode ter seu valor alterado depois.

const: Declara uma constante (um valor que não muda).

console.log(): Imprime uma informação no console do navegador (ferramenta de teste).

if / else: Estrutura de decisão (Se algo for verdade, faça X, senão, faça Y).

for: Cria um laço de repetição (executa o mesmo código várias vezes).

function: Define um bloco de código que pode ser chamado a qualquer momento.

await: faz o código parar e esperar uma tarefa demorada terminar antes de continu

async: avisa que a função terá tarefas demoradas e permite o uso do await.

return: Faz uma função devolver um valor específico para quem a chamou.

document.getElementById('id'): Seleciona um elemento específico do HTML através do ID dele.

.value: Pega o que o usuário digitou dentro de um campo de texto (input).

.innerText: Altera ou lê o texto visível dentro de uma tag (como um <h1> ou <p>).

.innerHTML: Altera o conteúdo de uma tag, permitindo inserir outras tags HTML dentro dela.

.addEventListener('click', ...): Fica "vigiando" um elemento e executa uma ação quando o usuário clica nele.

.style.color: Altera a cor (ou qualquer outra propriedade CSS) de um elemento via código.

.classList.add('nome'): Adiciona uma classe CSS a um elemento para mudar o visual dele.

fetch(): O comando principal para fazer requisições (pedidos) para uma URL/API.

JSON.stringify(): Converte um objeto do JavaScript em texto puro (formato JSON) para enviar ao banco.

JSON.parse(): Pega o texto que veio do banco/servidor e o transforma de volta em um objeto JavaScript.

method: 'POST': Opção usada dentro do fetch para indicar que você quer enviar/salvar algo novo.

method: 'GET': Opção (padrão) para indicar que você quer buscar/ler informações.

method: 'DELETE': Opção usada para dizer ao servidor que você quer apagar um registro.

localStorage.setItem('chave', 'valor'): Salva um dado simples no navegador do usuário (não é um banco de dados real, mas funciona para testes).

localStorage.getItem('chave'): Recupera o dado que foi salvo no navegador anteriormente.

document.getElementById('id'): buscar uma tag para edição na pagina html.

```
## Outros Conceitos: PWA, Cache e Internet

```
PWA: Site que funciona como aplicativo de celular.

Service Worker: Script que permite o site rodar offline.

Manifest.json: Configura o ícone e nome do app.

Cache Storage: Salva arquivos (HTML/CSS) no navegador.

IndexedDB: Banco de dados real dentro do navegador.

LocalStorage: Salva dados simples no navegador.

API: Ponte de conversa entre site e servidor.

JSON: Formato de texto para envio de dados.

HTTP / HTTPS: Regras de segurança para internet.

```


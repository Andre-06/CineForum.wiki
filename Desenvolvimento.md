# Desenvolvimento

O CineForum é uma plataforma web projetada para entusiastas de cinema avaliarem, revisarem e descobrirem novos filmes. A estrutura do projeto é composta por várias páginas HTML e arquivos CSS que definem o estilo e a funcionalidade do site. A seguir, apresentamos a estrutura de páginas e do código, bem como as principais funcionalidades implementadas. 

## Estrutura de Páginas e Código

### Funcionalidades do projeto:
- Página Inicial: Introdução ao CineForum e seu propósito.
- Navegação: Navegação fácil para diferentes seções, incluindo Introdução, Em Alta, Catálogo e Crítica.
- Design Responsivo: Design totalmente responsivo, garantindo visualização otimizada em todos os dispositivos.
- Seção Em Alta: Exibe os filmes mais recentes em alta.
- Catálogo de Filmes: Um catálogo abrangente de filmes com avaliações e classificações dos usuários.
- Formulário de Envio de Críticas: Permite aos usuários enviar suas próprias críticas e avaliações de filmes.
- Botão Voltar ao Topo: Navegação rápida de volta ao topo da página.

### Tecnologias utilizadas:
- HTML5: Linguagem de marcação usada para criar a estrutura do site.
- CSS3: Estilos para o site, incluindo animações e design responsivo.
- Google Fonts: Fontes utilizadas para o texto no site.
- Storyset: Ilustrações SVG utilizadas no site.

### Estrutura de pastas:
- `assets/css/`: Contém todos os arquivos CSS.
    - `variables.css`: Variáveis CSS para estilização consistente.
    - `form.css`: Estilos para os elementos do formulário.
    - `classes.css`: Classes utilitárias para estilização comum.
    - `menu.css`: Estilos para o menu de navegação.
    - `sections.css`: Estilos para as diferentes seções da página.
    - `footer.css`: Estilos para o rodapé.
    - `media-querys.css`: Media queries para design responsivo.
    - `card.css`: Estilos para os cartões de filmes no catálogo.
    - `animations.css`: Animações CSS usadas no site.
- `assets/img/`: Contém todas as imagens utilizadas no site.
- `index.html`: O arquivo HTML principal para a página inicial.

## Técnicas utilizadas

### CSS Inline, Incorporado ou Externo
O projeto utiliza CSS incorporado para todos os elementos do site, por se tratar de algo mais genérico e não necessitar de um arquivo separado. Também se utiliza CSS inline em todos os caracteres de estrelas, pelo fato delas não terem a cor dourada e ser mais fácil de estilizar. Por fim, utiliza-se o CSS Externo na maior parte do projeto, dividindo os estilos em grupos e arquivos distintos.

**Exemplos:**

CSS Inline:
```html
<p class="nickname">M4theus</p>
<div class="stars" style="color: gold">★★★★★</div>
<p class="synopsis">
```

CSS Incorporado:
```html
<!-- CSS Incorporado dos elementos da página -->
<style>
   * {
       margin: 0;
       padding: 0;
       box-sizing: border-box;
   }
</style>
```

CSS Externo:
```html
<link rel="stylesheet" href="assets/css/variables.css">
<link rel="stylesheet" href="assets/css/form.css">
<link rel="stylesheet" href="assets/css/classes.css">
```

### Cores, Plano de Fundo, Textos, Fontes
As cores são definidas utilizando variáveis CSS para garantir consistência. Já o plano de fundo é usado nas seções com um seletor para apenas as filhas de número ímpares. E as fontes e textos são definidas de forma geral no corpo do HTML, mas também caso a caso com as classes.

**Exemplos:**

Variáveis e cores:
```css
:root {
   --primary-color: #0A1128;
   [...]
   --gray-color: #d5d5d5;
   --gap: 5rem;
}
form ::placeholder {
   color: var(--gray-color);
}
```

Plano de fundo:
```css
.sections section:nth-child(2n - 1) {
   background-color: black;
   color: var(--white);
   ::selection {
       color: var(--black);
       background-color: var(--white);
   }
}
```

Textos e fontes:
```css
body {
   font-family: 'Open Sans', sans-serif;
   overflow-x: hidden;
}
h1, h2, h3, h4, h5, h6 {
   font-family: 'Montserrat', sans-serif;
}
```

### Formatação Visual, Posicionamento
A formatação visual e o posicionamento são realizados utilizando Flexbox e Grid Layout. Por exemplo, a classe `.grid-template` utiliza Grid Layout para organizar os elementos e a classe `.navigation` que utiliza uma Flexbox no menu.

**Exemplos:**

Grid Layout:

```css
.grid-template {
   display: grid;
   grid-gap: 2rem;
   grid-template-columns: 1fr 1fr 1fr;
   counter-reset: grid-counter;
}
.grid-text-image {
   display: grid;
   grid-template-columns: 1fr 1fr;
   grid-template-rows: 1fr;
   grid-template-areas:
       'text-content img';
   grid-gap: var(--gap);
}
```

Flexbox:

```css
.navigation {
   display: flex;
   justify-content: center;
   overflow: hidden;
   white-space: nowrap;
}
```

### Cascata, Especificidade e Herança

A especificidade e herança são gerenciadas cuidadosamente para evitar conflitos de estilo. Por exemplo, estilos específicos para o rodapé são definidos em `footer.css`. A cascata também é usada, por exemplo, ao definir os elementos gerais, acima dos mais específicos. E a herança pode ser observada no color da tag `footer`, que é herdada da tag pai: 

**Exemplos:**

Especificidade:

```css
h3 {
   font-size: 5rem;
}
.card-back h3 {
   position: absolute;
   top: 5rem;
   font-size: 2rem;
   color: black;
}
```

Herança:
```css
footer {
   color: white;
   text-decoration: none;
}

footer a {
   color: inherit;
}
```

### Efeitos e Transição
Efeitos e transições são aplicados para melhorar a interatividade. Por exemplo, a transição de rotação de um cartão é definida da seguinte forma: 

**Exemplos:**

Rotação do cartão:

```css
.card-inner {
   [...]
   transform-style: preserve-3d;
   transition: transform 600ms;
}
.card:hover .card-inner {
   transform: rotateY(180deg) scale(1.075);
}
```

### Animação, Media Type Queries, Responsividade 
Para garantir a responsividade, foram utilizados media queries que adaptam o layout do site para diferentes tamanhos de tela. Essas media queries são aplicadas de acordo com a resolução do dispositivo, ajustando a largura da tela e outras propriedades conforme necessário.
O uso de animações e transições CSS aprimora a interatividade e a experiência do usuário. Elas são aplicadas a diversos elementos, como os cartões de filmes e o botão "Voltar ao Topo".

**Exemplos:**

Media queries para responsividade:

```css
@media (max-width: 1160px) {
   .grid-template {
       grid-template-columns: 1fr 1fr;
   }
   .grid-text-image {
       grid-template-areas:
           "img img"
           "text-content text-content";
   }
}
@media (max-width: 960px) {
   .grid-template {
       grid-template-columns: 1fr;
   }
}
@media (max-width: 767px) {
   .grid-text-image {
       grid-template-areas:
           "img"
           "text-content";
   }
}
```

Animações CSS:

```css
@keyframes slideInFromLeft {
   0% {
       transform: translateX(-100%);
       opacity: 0;
   }
   100% {
       transform: translateX(0);
       opacity: 1;
   }
}
@keyframes slideInFromRight {
   0% {
       transform: translateX(100%);
       opacity: 0;
   }
   100% {
       transform: translateX(0);
       opacity: 1;
   }
}
.slideInFromLeft {
   animation: 1s ease-out 0s 1 slideInFromLeft;
}
.slideInFromRight {
   animation: 1s ease-out 0s 1 slideInFromRight;
}
```

Com esta estrutura de páginas e códigos, o CineForum se apresenta como uma plataforma robusta, moderna e interativa, que cumpre com os requisitos de design responsivo e experiência do usuário. A aplicação das técnicas de CSS avançadas garante um site visualmente atraente e funcional.

## Deployment

O deploy do projeto CineForum foi realizado utilizando o serviço de hospedagem Render. Render é uma plataforma moderna que facilita o deploy de aplicações web, oferecendo uma integração simples com repositórios GitHub e ferramentas para CI/CD (Continuous Integration/Continuous Deployment).

### Passos para o Deploy no Render

1. **Criação da Conta no Render:** Acesse o [site do Render](https://render.com/) e crie uma conta gratuita.
2. **Conexão com o GitHub:** Após criar a conta, conecte seu repositório GitHub com o Render.
3. **Novo Serviço Web:** Clique em "New Web Service" e selecione o repositório do projeto CineForum.
4. **Configuração do Serviço:** Configure o serviço com as seguintes especificações:
   - **Nome:** CineForum
   - **Branch:** Escolha a branch principal (geralmente "main" ou "master").
   - **Build Command:** Comando para construir a aplicação (se necessário).
   - **Start Command:** Comando para iniciar a aplicação.
5. **Deploy Automático:** Ative o deploy automático para que cada nova alteração na branch selecionada dispare um novo deploy no Render.

### Acessando o Projeto

O projeto CineForum está disponível publicamente através do link abaixo. Sinta-se à vontade para visitar e explorar a plataforma:

[CineForum - https://cineforum-1jtf.onrender.com](https://cineforum-1jtf.onrender.com)

Com o deploy no Render, garantimos que a aplicação esteja sempre acessível e atualizada, proporcionando uma experiência contínua e sem interrupções para os usuários.


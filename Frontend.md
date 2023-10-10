<html><body>
<!--StartFragment--><h3><strong>HTML/CSS</strong></h3>
<ul>
<li><a href="https://www.youtube.com/watch?v=Ejkb_YpuHWs&amp;list=PLHz_AreHm4dkZ9-atkcmcBaMZdmLHft8n">https://www.youtube.com/watch?v=Ejkb_YpuHWs&amp;list=PLHz_AreHm4dkZ9-atkcmcBaMZdmLHft8n</a></li>
</ul>
<h2>Node.js</h2>
<ul>
<li><a href="https://learn.microsoft.com/en-us/azure/app-service/quickstart-nodejs">https://learn.microsoft.com/en-us/azure/app-service/quickstart-nodejs</a></li>
<li><a href="https://azure.microsoft.com/pt-br/products/cosmos-db">https://azure.microsoft.com/pt-br/products/cosmos-db</a></li>
</ul>
<p>Antes de saber mais sobre o Next e React, é importante etender o que é o Node.js já que é importante tê-lo na hora da instalação.</p>
<ul>
<li>O node.js é uma runtime de JavaScript</li>
</ul>
<p>Ou seja, uma biblioteca usada por u compilador durante a execução do programa;</p>
<p>Possibilitando criar softwares JS no lado do servidor;</p>
<ul>
<li>“Ponte” – vê e escreve JS e executa o código em C++ para garantir alta performance (isso porque foi construída na V8 engine da google, que é escrita em C++);</li>
</ul>
<h2>Npm</h2>
<p>O que é npm:</p>
<ul>
<li><strong>Gerenciador de pacotes</strong> do Node (exemplo- no python utilizamos o pip, cada linguagem que roda em servidor costuma ter um gerenciador de pacotes para conseguir baixar bibliotecas de terceiros)</li>
<li>Maioria dos projetos que irá criar vão ser iniciados pelo npm (node package manager)</li>
<li>Executar determinados <strong>scripts</strong> no nosso programa, vários comandos são executados por meio de um (esse é o conceito de scripts do npm)</li>
<li>Os módulos externos ficam em uma pasta <strong>node_modules</strong> (pasta padrão de projeto, é onde as bibliotecas de terceiros vão ficar)</li>
</ul>
<p>Não vai ser influenciável no projeto, debe ser descartável, ou seja, a cada instalação do projeto baixamos todos os pacotes novamente e não vai alterar o código</p>
<h2>Next</h2>
<ul>
<li><a href="https://nextjs.org/docs">https://nextjs.org/docs</a></li>
</ul>
<p><strong>React</strong> é a biblioteca para construção de aplicações frontend com Javascript.</p>
<p><strong>Next</strong> veio para ter um framework, uma estrutura que construa sua aplicação, framework React para aplicação.</p>
<p>Criação de conteúdo estático e do lado do servidor.</p>
<p>Trabalha com três tipos de renderização:</p>
<ul>
<li>Cliente</li>
<li>Server</li>
<li>Estático</li>
</ul>
<h2><strong><a href="https://nextjs.org/docs#main-features">Principais Características</a></strong></h2>
<p>Alguns dos principais Next.js as características incluem:</p>


Recurso | Descrição
-- | --
https://nextjs.org/docs/app/building-your-application/routing | Um sistema de arquivos baseado roteador construído no topo de Componentes de Servidor que oferece suporte a layouts, aninhada de roteamento, o carregamento de estados, tratamento de erros, e muito mais.
https://nextjs.org/docs/app/building-your-application/rendering | Do lado do cliente e o Processamento do lado do Servidor com os Componentes de Cliente e Servidor. Mais otimizada com a Estática e a Dinâmica de Processamento no servidor com Next.js. Streaming na Borda e Node.js tempos de execução.
https://nextjs.org/docs/app/building-your-application/data-fetching | Simplificado de busca de dados com async/await em Componentes de Servidor, e um longo fetch API para solicitação de memoization, o cache de dados e revalidação.
https://nextjs.org/docs/app/building-your-application/styling | Suporte para o seu estilo preferido métodos, incluindo CSS Módulos, Tailwind CSS, e CSS-no-JS
https://nextjs.org/docs/app/building-your-application/optimizing | Imagem, tipos de Letra, e o Script de Otimizações para melhorar o seu aplicativo do Núcleo Web órgãos vitais e Experiência do Usuário.
https://nextjs.org/docs/app/building-your-application/configuring/typescript | Suporte melhorado para Transcrito, com o melhor tipo de verificação e mais eficiente de compilação, bem como os usos Transcrito Plugin e tipo verificador.


<h3><em><strong>Criando o Projeto:</strong></em></h3>
<ul>
<li>Node instalado (node –version)</li>
<li><strong>mkdir</strong> – criar pasta</li>
<li><strong>cd</strong> nomePasta</li>
<li><strong>npx create-next-app nomeProjeto</strong> (não instala global)</li>
<li><strong>cd</strong> nome Projeto</li>
<li><strong>code .</strong></li>
<li><strong>npm run dev</strong></li>
</ul>
<p><strong>Primeiro Componente:</strong></p>
<h2><em><strong>React:</strong></em></h2>
<ul>
<li>
<p><a href="https://react.dev/learn">https://react.dev/learn</a></p>
</li>
<li>
<p><a href="https://medium.com/tableless/o-guia-completo-do-react-e-o-seu-ecossistema-b31a10ecd84f">https://medium.com/tableless/o-guia-completo-do-react-e-o-seu-ecossistema-b31a10ecd84f</a></p>
</li>
<li>
<p>npx create-react-app nomeProjeto</p>
</li>
</ul>
<p><strong>React</strong> é a biblioteca para construção de aplicações frontend com Javascript.</p>
<p>Tipo de aplicação conhecido como SPA (Single Page Aplication) – Aplicação de página única, ou seja, um arquivo html para sua aplicação inteira e o resto é gerado pelo Javascript.</p>
<p>→ Muda apenas o que precisa ser mudado</p>
<p>Quando um componente precisa ser alterado, por exemplo, e essa alteração irá impactar os componentes filhos, o React controla quais alterações foram feitas e em quais componentes e renderiza o DOM do navegador somente com o que foi alterado.</p>
<p>Exemplo:</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/65c785bb-a14a-4cbd-8523-53f8da3987ca/4.png" alt="4.png"></p>
<p>Primeiro é necessário saber oque é DOM:</p>
<p>Quando uma página da web é carregada, o navegador cria uma hierarquia dos objetos chamada de Modelo de Documento por Objetos → Document Object Model</p>
<ul>
<li>Os aplicativos React são feitos de componentes:</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/a7abee04-0968-4eca-ae52-dd86f99ddde9/3.png" alt="3.png"></p>
<ul>
<li>Os componentes React são funções JavaScript que retornam marcação.</li>
</ul>
<p>→ Permitem dividir a interface em partes independentes, reutilizáveis e pensar em cada parte isoladamente.</p>
<ul>
<li>O React não é um <em>framework</em>, mas uma biblioteca (<em>library</em>).</li>
<li>O React serve para criar interfaces visuais (<a href="https://en.wikipedia.org/wiki/User_interface">UI</a>).</li>
</ul>
<p>Exemplos criando um componente:</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/b167ddf2-2c68-4853-9974-c74a31f3cbf2/Untitled.png" alt="Untitled"></p>
<p>Renderizando Componentes →</p>
<p>Chamada de tag:</p>
<p>Os atributos são passados para dentro de propriedade e depois para o componente, e lá será como um objeto, e no DOM quando for renderizar ira passar conforme foi “pedido”.</p>
<ul>
<li>As propriedades são só somente leitura, não se pode alterar, somente exibir as informações na tela</li>
</ul>
<p><em>Exemplo:</em></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/d8dd9bf3-f5b4-454a-bb11-775d90cefdaf/Untitled.png" alt="Untitled"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/be59ac57-223d-4b87-b0f9-dd5598918ea0/Untitled.png" alt="Untitled"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/853b67f0-0913-4195-b76a-ba911e646634/Untitled.png" alt="Untitled"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/262708ba-0e52-470a-89f2-28378d1bc9a9/Untitled.png" alt="Untitled"></p>
<p>As propriedades (props) são só somente leitura, não se pode alterar, exibir as informações na tela</p>
<p>Compondo Componentes</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/5de731ec-8c9b-41cf-a9cd-50ba0768440a/Untitled.png" alt="Untitled"></p>
<p>Como são reutilizáveis, podemos chamar vários componentes passando apenas parâmetros diferentes</p>
<p>React e o seu ecossistema:</p>
<ul>
<li>React</li>
<li>JSX</li>
<li>ES2015</li>
<li>Webpack</li>
<li>Flux/Redux</li>
<li>axios/fetch</li>
<li>Jest/Mocha</li>
</ul>
<p>Para criar as aplicações em React vamos utilizar um executor de scripts do Node, que é o <strong>npx</strong> (executar o script que está no repositório do npm, que inicia os pacotes)</p>
<ul>
<li>Comando: <strong>npx create-react-app nomeProjeto –</strong> nova aplicação sendo gerada</li>
<li>Para iniciar: <strong>npm start</strong> (roda o script dentro do package json que vai iniciar a aplicação)</li>
</ul>
<p><strong>Estrutura base</strong></p>
<ul>
<li><strong>Node_modules:</strong> onde as dependências do projeto ficam</li>
<li><strong>Public:</strong> assets estáticos e HTMl de inicialização</li>
<li><strong>Src:</strong> onde vamos programar nossas apps</li>
<li><strong>Src/index.js:</strong> arquivo de inicialização do React (como funciona o carregamento – index é linkado ao html e esse html chama o js que chama o react)</li>
<li><strong>Src/App.js:</strong> componente principal da aplicação</li>
</ul>
<p><strong>JSX:</strong></p>
<p>JSX é uma extensão de sintaxe do JavaScript, que nos permite escrever HTML dentro do JavaScript.</p>
<p>Usado para descrever a interface dos nossos componentes.</p>
<p>Exemplo:</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/5cc5449d-7d83-49da-90be-453c28bd1928/Untitled.png" alt="Untitled"></p>
<p><strong>Atributos com JSX:</strong></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/4b3e531b-8ed9-437c-92ff-76d07b683904/Untitled.png" alt="Untitled"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/acb0e1b6-861b-4a5a-9d82-3bb70c15eb78/Untitled.png" alt="Untitled"></p>
<p><strong>PROPS X STATE</strong></p>
<p>Para entender melhor o props:</p>
<p>Exemplo → Hello World</p>
<pre><code class="language-jsx">import React from 'react';

export default function HelloWorld() {
  return (
    &lt;h1&gt;Hello World&lt;/h1&gt;
  );
}
</code></pre>
<p>Imaginando que precisamos mudar a mensagem ‘World’ para alguma outra que
for enviada dinamicamente, podemos reescrever esse componente usando as
<em>props</em> dessa forma:</p>
<pre><code class="language-jsx">import React from 'react';

export default function HelloWithProps(props) {
  return (
    &lt;h1&gt;Hello {props.name}&lt;/h1&gt;
  );
}
</code></pre>
<p>E com isso feito, podemos chamar esse componente dentro de outros assim:</p>
<pre><code class="language-jsx">import React from 'react';

import HelloWithProps from './hello-with-props';

export default function App() {
  return (
    &lt;div&gt;
      &lt;HelloWithProps name=&quot;World&quot; /&gt;
      &lt;HelloWithProps name=&quot;Brazil&quot; /&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<p>Além disso, podemos fazer uma validação das <em>props</em> que são passadas no componente para evitar <em>bugs</em> desnecessários e facilitar no desenvolvimento da aplicação usando os <a href="https://www.npmjs.com/package/prop-types">PropTypes</a>:</p>
<pre><code class="language-jsx">import React from 'react';
import PropTypes from 'prop-types';

export default function HelloWithProps(props) {
  return (
    &lt;h1&gt;Hello {props.name}&lt;/h1&gt;
  );
}

HelloWithProps.propTypes = {
   name: PropTypes.string.isRequired,
};
</code></pre>
<p>Agora, informamos explicitamente ao React para apenas aceitar a <em>prop</em> quando ela for uma <em>string</em>.
Se qualquer outra coisa for passada para esse componente, a aplicação
irá falhar e receberemos uma mensagem de erro nos avisando o porquê.</p>
<p>State → Estado</p>
<p>State peretence ao componente, pode alterar mas dentro do componente</p>
<p>É possível passar o estado de um componente para o outro através do props (propriedade)</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/a4aa8d4b-f5ae-4e21-8219-9725b0ba8c3e/Untitled.png" alt="Untitled"></p>
<p><strong>Dica:</strong></p>
<p><strong>Extensão – ES7 + React/Redux/React-Native snippets</strong> (criar códigos com alguns atalhos)</p>
<ul>
<li><a href="https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf">Windows</a>: Ctrl+P</li>
</ul>
<p><strong>Exemplo:</strong></p>
<ul>
<li>
<p>Hello World – React app</p>
</li>
<li>
<p><a href="https://www.youtube.com/watch?v=hd2B7XQAFls">https://www.youtube.com/watch?v=hd2B7XQAFls</a></p>
</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/cd076bc7-cf73-4946-8688-902b22419acf/Untitled.png" alt="Untitled"></p>
<h2>Vi<em><strong>te:</strong></em></h2>
<ul>
<li>
<p><a href="https://pt.vitejs.dev/guide/">https://pt.vitejs.dev/guide/</a></p>
</li>
<li>
<p>npm create vite@latest – executa os scripts do vite na sua última versão</p>
</li>
<li>
<p>cd nomeProjeto</p>
</li>
<li>
<p>npm install</p>
</li>
<li>
<p>npm run dev</p>
</li>
</ul>
<p><strong>Exemplo:</strong></p>
<ul>
<li>Hello World – Vite</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/2d7362b4-dcb1-4859-8863-c5aa77987d16/Untitled.png" alt="Untitled"></p>
<!-- notionvc: 24f2f2e1-c5c5-4909-a36a-7a1732218476 --><!--EndFragment-->
</body>
</html>### **HTML/CSS**

- https://www.youtube.com/watch?v=Ejkb_YpuHWs&list=PLHz_AreHm4dkZ9-atkcmcBaMZdmLHft8n

## Node.js

- https://learn.microsoft.com/en-us/azure/app-service/quickstart-nodejs
- https://azure.microsoft.com/pt-br/products/cosmos-db

Antes de saber mais sobre o Next e React, é importante etender o que é o Node.js já que é importante tê-lo na hora da instalação.

- O node.js é uma runtime de JavaScript

Ou seja, uma biblioteca usada por u compilador durante a execução do programa;

Possibilitando criar softwares JS no lado do servidor;

- “Ponte” – vê e escreve JS e executa o código em C++ para garantir alta performance (isso porque foi construída na V8 engine da google, que é escrita em C++);

## Npm

O que é npm:

- **Gerenciador de pacotes** do Node (exemplo- no python utilizamos o pip, cada linguagem que roda em servidor costuma ter um gerenciador de pacotes para conseguir baixar bibliotecas de terceiros)
- Maioria dos projetos que irá criar vão ser iniciados pelo npm (node package manager)
- Executar determinados **scripts** no nosso programa, vários comandos são executados por meio de um (esse é o conceito de scripts do npm)
- Os módulos externos ficam em uma pasta **node_modules** (pasta padrão de projeto, é onde as bibliotecas de terceiros vão ficar)

Não vai ser influenciável no projeto, debe ser descartável, ou seja, a cada instalação do projeto baixamos todos os pacotes novamente e não vai alterar o código

## Next

- https://nextjs.org/docs

**React** é a biblioteca para construção de aplicações frontend com Javascript.

**Next** veio para ter um framework, uma estrutura que construa sua aplicação, framework React para aplicação.

Criação de conteúdo estático e do lado do servidor.

Trabalha com três tipos de renderização:

- Cliente
- Server
- Estático

## **[[Principais Características](https://nextjs.org/docs#main-features)](https://nextjs.org/docs#main-features)**

Alguns dos principais Next.js as características incluem:

| Recurso | Descrição |
| --- | --- |
| https://nextjs.org/docs/app/building-your-application/routing | Um sistema de arquivos baseado roteador construído no topo de Componentes de Servidor que oferece suporte a layouts, aninhada de roteamento, o carregamento de estados, tratamento de erros, e muito mais. |
| https://nextjs.org/docs/app/building-your-application/rendering | Do lado do cliente e o Processamento do lado do Servidor com os Componentes de Cliente e Servidor. Mais otimizada com a Estática e a Dinâmica de Processamento no servidor com Next.js. Streaming na Borda e Node.js tempos de execução. |
| https://nextjs.org/docs/app/building-your-application/data-fetching | Simplificado de busca de dados com async/await em Componentes de Servidor, e um longo fetch API para solicitação de memoization, o cache de dados e revalidação. |
| https://nextjs.org/docs/app/building-your-application/styling | Suporte para o seu estilo preferido métodos, incluindo CSS Módulos, Tailwind CSS, e CSS-no-JS |
| https://nextjs.org/docs/app/building-your-application/optimizing | Imagem, tipos de Letra, e o Script de Otimizações para melhorar o seu aplicativo do Núcleo Web órgãos vitais e Experiência do Usuário. |
| https://nextjs.org/docs/app/building-your-application/configuring/typescript | Suporte melhorado para Transcrito, com o melhor tipo de verificação e mais eficiente de compilação, bem como os usos Transcrito Plugin e tipo verificador. |

### ***Criando o Projeto:***

- Node instalado (node –version)
- **mkdir** – criar pasta
- **cd** nomePasta
- **npx create-next-app nomeProjeto** (não instala global)
- **cd** nome Projeto
- **code .**
- **npm run dev**

**Primeiro Componente:**

## ***React:***

- https://react.dev/learn
- https://medium.com/tableless/o-guia-completo-do-react-e-o-seu-ecossistema-b31a10ecd84f

- npx create-react-app nomeProjeto

**React** é a biblioteca para construção de aplicações frontend com Javascript.

Tipo de aplicação conhecido como SPA (Single Page Aplication) – Aplicação de página única, ou seja, um arquivo html para sua aplicação inteira e o resto é gerado pelo Javascript.

→ Muda apenas o que precisa ser mudado

Quando um componente precisa ser alterado, por exemplo, e essa alteração irá impactar os componentes filhos, o React controla quais alterações foram feitas e em quais componentes e renderiza o DOM do navegador somente com o que foi alterado.

Exemplo:

![4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/65c785bb-a14a-4cbd-8523-53f8da3987ca/4.png)

Primeiro é necessário saber oque é DOM:

Quando uma página da web é carregada, o navegador cria uma hierarquia dos objetos chamada de Modelo de Documento por Objetos → Document Object Model

- Os aplicativos React são feitos de componentes:

![3.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/a7abee04-0968-4eca-ae52-dd86f99ddde9/3.png)

- Os componentes React são funções JavaScript que retornam marcação.

→ Permitem dividir a interface em partes independentes, reutilizáveis e pensar em cada parte isoladamente.

- O React não é um *framework*, mas uma biblioteca (*library*).
- O React serve para criar interfaces visuais ([[UI](https://en.wikipedia.org/wiki/User_interface)](https://en.wikipedia.org/wiki/User_interface)).

Exemplos criando um componente:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/b167ddf2-2c68-4853-9974-c74a31f3cbf2/Untitled.png)

Renderizando Componentes →

 Chamada de tag:

Os atributos são passados para dentro de propriedade e depois para o componente, e lá será como um objeto, e no DOM quando for renderizar ira passar conforme foi “pedido”.

- As propriedades são só somente leitura, não se pode alterar, somente exibir as informações na tela

*Exemplo:*

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/d8dd9bf3-f5b4-454a-bb11-775d90cefdaf/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/be59ac57-223d-4b87-b0f9-dd5598918ea0/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/853b67f0-0913-4195-b76a-ba911e646634/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/262708ba-0e52-470a-89f2-28378d1bc9a9/Untitled.png)

As propriedades (props) são só somente leitura, não se pode alterar, exibir as informações na tela

Compondo Componentes

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/5de731ec-8c9b-41cf-a9cd-50ba0768440a/Untitled.png)

Como são reutilizáveis, podemos chamar vários componentes passando apenas parâmetros diferentes

React e o seu ecossistema:

- React
- JSX
- ES2015
- Webpack
- Flux/Redux
- axios/fetch
- Jest/Mocha

Para criar as aplicações em React vamos utilizar um executor de scripts do Node, que é o **npx** (executar o script que está no repositório do npm, que inicia os pacotes)

- Comando: **npx create-react-app nomeProjeto –** nova aplicação sendo gerada
- Para iniciar: **npm start** (roda o script dentro do package json que vai iniciar a aplicação)

**Estrutura base**

- **Node_modules:** onde as dependências do projeto ficam
- **Public:** assets estáticos e HTMl de inicialização
- **Src:** onde vamos programar nossas apps
- **Src/index.js:** arquivo de inicialização do React (como funciona o carregamento – index é linkado ao html e esse html chama o js que chama o react)
- **Src/App.js:** componente principal da aplicação

**JSX:**

JSX é uma extensão de sintaxe do JavaScript, que nos permite escrever HTML dentro do JavaScript.

Usado para descrever a interface dos nossos componentes. 

Exemplo:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/5cc5449d-7d83-49da-90be-453c28bd1928/Untitled.png)

**Atributos com JSX:**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/4b3e531b-8ed9-437c-92ff-76d07b683904/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/acb0e1b6-861b-4a5a-9d82-3bb70c15eb78/Untitled.png)

**PROPS X STATE**

Para entender melhor o props:

Exemplo → Hello World

```jsx
import React from 'react';

export default function HelloWorld() {
  return (
    <h1>Hello World</h1>
  );
}
```

Imaginando que precisamos mudar a mensagem ‘World’ para alguma outra que
 for enviada dinamicamente, podemos reescrever esse componente usando as
 *props* dessa forma:

```jsx
import React from 'react';

export default function HelloWithProps(props) {
  return (
    <h1>Hello {props.name}</h1>
  );
}
```

E com isso feito, podemos chamar esse componente dentro de outros assim:

```jsx
import React from 'react';

import HelloWithProps from './hello-with-props';

export default function App() {
  return (
    <div>
      <HelloWithProps name="World" />
      <HelloWithProps name="Brazil" />
    </div>
  );
}
```

Além disso, podemos fazer uma validação das *props* que são passadas no componente para evitar *bugs* desnecessários e facilitar no desenvolvimento da aplicação usando os [[PropTypes](https://www.npmjs.com/package/prop-types)](https://www.npmjs.com/package/prop-types):

```jsx
import React from 'react';
import PropTypes from 'prop-types';

export default function HelloWithProps(props) {
  return (
    <h1>Hello {props.name}</h1>
  );
}

HelloWithProps.propTypes = {
   name: PropTypes.string.isRequired,
};
```

Agora, informamos explicitamente ao React para apenas aceitar a *prop* quando ela for uma *string*.
 Se qualquer outra coisa for passada para esse componente, a aplicação 
irá falhar e receberemos uma mensagem de erro nos avisando o porquê.

State → Estado

State peretence ao componente, pode alterar mas dentro do componente

É possível passar o estado de um componente para o outro através do props (propriedade)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/a4aa8d4b-f5ae-4e21-8219-9725b0ba8c3e/Untitled.png)

**Dica:**

**Extensão – ES7 + React/Redux/React-Native snippets** (criar códigos com alguns atalhos)

- [[Windows](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf): Ctrl+P

**Exemplo:**

- Hello World – React app

- https://www.youtube.com/watch?v=hd2B7XQAFls

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/cd076bc7-cf73-4946-8688-902b22419acf/Untitled.png)

## Vi***te:***

- https://pt.vitejs.dev/guide/

- npm create vite@latest – executa os scripts do vite na sua última versão
- cd nomeProjeto
- npm install
- npm run dev

**Exemplo:**

- Hello World – Vite

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e62b490-7718-419d-b185-02e2c7add3ce/2d7362b4-dcb1-4859-8863-c5aa77987d16/Untitled.png)
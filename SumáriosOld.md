Aula 02 - JS Intro; Scopes; ¶  Editar   Remover
14-09-2017 10:00 - 1h 30m E.2.23
Standard de uma linguagem de script. ECMA – 262
Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objectivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6
Análise das características da linguagem de programação Javascript como: dinâmica, untyped, e interpretada.

Ambiente de desenvolvimento:

Modo use strict
ESLint -- Javascript linter
Editor e.g. Visual Code, Notepad, InteliJ, etc.
let e const – variáveis que NÃO podem ser usadas fora do bloco em que foram declaradas. Temporal Dead Zone
var - scope da função onde é declarada. Recomendação de NÃO usar.
Código das aulas no Github
Aula 03 - Tipos, Objectos e Funções ¶  Editar   Remover
18-09-2017 10:00 - 1h 30m E.2.23
Sistema de tipos EcmaScript edição 6: Object e Primitivos (todos os outros que não são Object)
Tipos Primitivos: Undefined, Null, Boolean, Number, String.
operador typeof e instanceof
Objecto Literal: { prop1: valor1, prop: valor2, …}
propriedades são membros de um objecto que armazenam valores.
Uma propriedade que armazena uma função é um método
Introspecção sobre objectos em Javascript (comparação com Reflexão via .Net ou Java):

Enumeração sobre nomes das propriedades de um objecto – for(var key in objRef)
Aceder a uma propriedade com nome dado por uma expressão: obj[exp]
Chamar um método com nome dado por uma expressão: obj[exp]()
Dinâmica -- Adicionar e remover propriedades em Tempo de Execução:

obj.nova_prop -- adicionar uma propriedade que não existe
delete obj.prop -- remover uma propriedades existente
Funções são first-class objects -- as funções têm todas funcionalidades que tem qualquer outro objecto JavaScript:
Podem ser atribuídas a variáveis
Podem ser passadas por parâmetro
Podem ter propriedades definidas pelo programador (campos ou métodos)
Funções têm uma capacidade adicional sobre os objectos que é poderem ser invocadas.
Aula 04 -- apply(), call(), constructor e prototype ¶  Editar   Remover
18-09-2017 10:00 - 1h 30m E.2.23
As funções são declaradas como literais que criam um valor função. 3 formas:
função com nome e.g. function foo() {}
função sem nome e.g. function () {} (função anónima)
arrow function e.g. () => {} (função anónima)
Uma função tem uma propriedade name que guarda o nome declarado na função.
Funções anónimas têm a propriedade name igual "" string vazia.
O nome da variável que refere uma função != da propriedade name dessa função
Todas as funções recebem dois parâmetros implícitos: this e arguments
arguments é uma colecção com o mesmo comportamento de array mas sem os seus métodos.
O número de argumentos, não tem que coincidir com o número de parâmetros

4 formas de chamar uma função:

Como uma função -- this igual a undefined
Como um método -- this igual ao target e.g. target.methodName()
Como construtor -- this igual ao objecto criado e.g. new funcName()
com apply() ou call()
Função Construtora
Chamada realizada com o operador prefixo new
O operador new altera o significado do this que refere o objecto criado;
O construtor retorna implicitamente o novo objecto (this) a não ser que haja retorno explícito;
Função Construtora --- tem uma propriedade explícita prototype.
Objecto ––– constructor –––> função Construtora (código) ––– prototype –––> objecto Protótipo.
Aula05 - Proptotype; Arrays; ¶  Editar   Remover
21-09-2017 10:00 - 1h 30m E.2.23
O protótipo tem a semântica do padrão de desenho Prototype
O protótipo serve de “modelo” à criação de novos objectos
Cada objecto tem uma propriedade implícita que refere o seu protótipo.
Exemplos de actualização do prototype e reflexo nos objectos com esse prototype
__proto__ -- !!!!Não standard!!!!!!
Object.create(prototipo) -- cria um novo objecto cujo protótipo é o parâmetro recebido
Object.setPrototypeOf()
Object.getPrototypeOf()
Utilização de Function::call() para chamar um construtor "base"
Properties Lookup (o objecto tem precedência sobre o protótipo)
Primeiro procura no objecto uma propriedade com o nome igual
Caso não encontre, então procura no prototype uma propriedade com esse nome
prototype chain
Sobreposição de propriedades e comportamento do prototype chain
Arrays literais: [“elem1”, , “elem2”] -- a posição 1 fica com o elemento undefined;
crescem automaticamente, como List do Java ou .Net;
não são tipificados;
os elementos são obtidos por uma chave numérica, ou em string, tal como para as outras propriedades.
A principal diferença para os objectos é que têm uma propriedade length.
Exemplos de utilização: filter, foreach, push, pop, map
Aula 06 - Node.js introdução ¶  Editar   Remover
25-09-2017 10:00 - 1h 30m E.2.23
package.json
npm init
npm install <pkg> --save -- download módulo <pkg> e actualiza package.json
repositório local node_modules -- Adicionar ao .gitignore
npm install -- download das bibliotecas especificadas em package.json

CommonJS -- definição do formato dos módulos.

require(‘nome’) -- incorpora um módulo Node na forma de um objecto.
module.exports
fs = require('fs') -- módulo file system
Exemplos de utilização da API síncrona de sync-request:
req('GET', 'http://example.com').getBody().toString()
Exemplo de acesso a uma Restful API: http://api.football-data.org/v1/soccerseasons/
Utilização de JSON como formato de codificação da mensagem.
JSON.stringfy e JSON.parse
github.com/maxogden/art-of-node

Aula 07 - Modelo Assíncrono ¶  Editar   Remover
25-09-2017 20:00 - 1h 30m E.2.23
Distinção entre modelo de chamada síncrono versus assíncrono. Exemplos.
Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada síncrono vs assíncrono.
Exemplificação em .Net de uma sequência de pedidos Http de forma Síncrona versus Assíncrona através de System.Net.WebClient
Exemplificação em Node Js de uma sequência de pedidos Http de forma Síncrona versus Assíncrona através dos módulos sync-request vs request.
Idiomatic Node.js callback convention -- (err, data) => void
Node.js: Google's V8 JavaScript engine + event loop + low-level I/O API;
Event Loop para executar operações (na forma de callbacks) quando um evento ocorre.
Felix Geisendörfer: “everything runs in parallel except your code.”
Vários callbacks podem responder a um mesmo evento, mas só um é executado em cada instante – sequencialmente.
Os callbacks NÃO são interrompidos por outros callbacks, nem correm em paralelo com outros callbacks.
Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente single-threaded.
Todas as operações de IO do Node.js podem ser executadas em paralelo e.g. ler ficheiros; peidos HTTP,….
As operações de IO usam técnicas non-blocking.
Aula 08 - Node.js callbacks ¶  Editar   Remover
28-09-2017 10:00 - 1h 30m E.2.23
Revisão do modelo Assíncrono baseado em Callback
Menção a outras formas de utilização de um modelo de chamada assíncrono (tratado na UC de Programação Concorrente):
Promises
async/await
Características do modelo de callback do node.js:
(err, data) => void
O callback é o último parâmetro passado a um método assíncrono.
Idioma: if(err) return cb(err)
Em caso de sucesso: cb(null, data)
Implementação de uma API assíncrona baseada em callback
Aula 09 - Laboratório ¶  Editar   Remover
03-10-2017 10:00 - 1h 30m LS2
Esclarecimento de dúvidas sobre o workshop "Learn You Node"

Aula 10 - Laboratório ¶  Editar   Remover
03-10-2017 20:00 - 1h 30m LS2
Esclarecimento de dúvidas sobre o workshop "Learn You Node"

Aula 11 - Arquitectura da Web ¶  Editar   Remover
09-10-2017 10:00 - 1h 30m E.2.23
Web Agents
Características do HTTP: nível aplicacional; stateless; pedido-resposta; o protocolo subjacente deve suportar entrega fiável – e.g. TCP.
Implementação de um servidor TCP e exemplos de interacção via telnet, curl, browser.
Sintaxe de um pedido e resposta HTTP;
Alguns headers; Host; content-type; content-length;
Comando, ou Request Method: GET, POST, PUT, DELETE.
Construção de um servidor HTTP em Node JS
Demonstração de pedidos e resposta HTTP via telnet, curl, browser.
Códigos de resposta
Exemplos de inconsistências:
no fecho, ou não, da ligação HTTP;
no content-type
MIME Types e.g. text/xhtml, image/png, etc (RFC2046)
URIs, recursos e sua representação
Schemes, e.g. scheme http://--DNS e protocolo http
URIs aliases e URIs colision
Fragment Identifier
Desreferenciar um URI.
DNS – Domain Name System
Aula 12 - Aplicação Web ¶  Editar   Remover
09-10-2017 20:00 - 1h 30m E.2.23
API WEB: Servidor HTTP; Routing; dados em Json ou XML;
App WEB: Servidor HTTP; Routing; user-interface em HTML;
HTML: estrutura e significado do conteúdo
Elementos, Tags e Atributos;
Nós de texto
Estrutura obrigatória de um Documento HTML:
<!DOCTYPE html>
<html>, <body>
<head>
<meta charset="utf-8">
self-closing elements
Organização de uma aplicação em: UI, domínio e fonte de dados (e.g. BD, Web API, etc)
Início da implementação da footballWebApp
Definição da API de footballService: getLeagues(), getLeagueTable() e getTeam();
Cuidado na abordagem de uma API assíncrona.
IO => async => API async => métodos com callback
Aula 13 -- App Web e testes unitários ¶  Editar   Remover
12-10-2017 10:00 - 1h 30m E.2.23
Revisão da divisão da Web APP em 3 responsabilidades: Servidor HTTP => Router => action() -- View (e.g HTML)
Enquadramento da Web App numa organização em 3 níveis: Web APP <=> Domínio <=> Fonte de Dados (e.g. BD, ficheiros, Web API, etc..)
Construção da Web APP footballWebApp:
Suporte para acções assíncronas => chamada com callback.
Passagem dos parâmetros da query-string à acção.
Requisitos dos testes unitários à aplicação footballWebApp:
Idempotentes
Excluir as views
Testar o domínio
Introdução aos testes unitários em Javascript e Node.js
Dificuldades em testar uma API assíncrona.
Como determinar a conclusão do teste?
Introdução ao nodeunit, métodos: expect(), done(),equal…(), ok() e ifError()a
Aula 14 ¶  Editar   Remover
16-10-2017 10:00 - 1h 30m E.2.23
Concluir a aplicação footballWebApp:

Criar uma função que faça o mapeamento dos parâmetros recebidos em query-string com os argumentos passados na chamada a action. Usar esta função no router para eliminar a criação das lambdas auxiliares.
Implementar uma função htmlifyArray(arr) que retorna uma string HTML com a representação em tabela do array arr.
Closure:

Por cada chamada a uma função é criado um novo conjunto de variáveis com o contexto dessa função;
As funções internas têm acesso às variáveis locais (parâmetros, ou não);
NESTE caso, o ciclo de vida das variáveis externas é prolongado (apenas se for usada a função interna).
Aula 15 -- Views ¶  Editar   Remover
16-10-2017 20:00 - 1h 30m E.2.23
View -- templates das representações HTML: leaguesViews.hbs, leagueTableView.hbs, TeamView.hbs
handlebars semantic templates
const handlebars = require('handlebars')
const template = handlebars.compile(source)
const html = template(data)
data -- objecto contexto -- referência na view através de {{.}}
Instruções de controlo de fluxo na view handlebars :
{{#each property-array}} … {{/each}}
{{#if }} ...{{else }}
Aula 16 -- Domínio, Modelo, Serviços, Data Source e Mock ¶  Editar   Remover
19-10-2017 10:00 - 1h 30m E.2.23
Revisão do fluxo : route => action =>service => data source
Agregação de dados de diferentes fontes num mesmo serviço.
Exemplo: getTeam() -- agregar detalhes de uma equipa e lista dos seus jogadores.
Pedidos ao data source em Paralelo <versus> Sequência
Implementação de getTeam() com pedidos em sequência.
Utilização implícita de uma entidade de domínio que junta dados da equipa com os seus jogadores.
Definição explícita de uma entidade (e.g. Team) através de uma função construtora.
Reestruturação de footballService para que seja configurável na dependência com request
conceito de Mock
Implementação de um mock para request que obtém os dados de um ficheiro.
Aula 17 - Laboratório ¶  Editar   Remover
23-10-2017 10:00 - 1h 30m LS2
Esclarecimento de dúvidas do Trabalho 1

Aula 18 - Laboratório ¶  Editar   Remover
23-10-2017 20:00 - 1h 30m LS2
Esclarecimento de dúvidas do Trabalho 1

Aula 19 - CSS ¶  Editar   Remover
26-10-2017 10:00 - 1h 30m E.2.23
CSS: linguagem de apresentação para definir a aparência do conteúdo
CSS: Selector, Properties e Values
Sintaxe: selector{propriedade:valor; ...}
inline, internal e external styles.
Default styles. CSS resets e.g. Eric Meyers reset
HTML5, semântica e vantagens;
Elementos sem semântica: <div> e <span>
Elementos block e inline
Box Model
Margin, Border e Padding
GetBootstrap
<link href="bootstrap.min.css" rel="stylesheet">
Estilos adequados para dispositivos móveis
Responsive, mobile first e sistema de grelha fluído;
Contentores
.container (fixed-width) ou .container-fluid
Aula 20 - Laboratório ¶  Editar   Remover
01-11-2017 10:00 - 1h 30m LS2
Esclarecimento de dúvidas do Trabalho 1

Aula 21 - Laboratório ¶  Editar   Remover
01-11-2017 20:00 - 1h 30m LS2
Esclarecimento de dúvidas do Trabalho 1

Aula 22 - Organização do Servidor Web ¶  Editar   Remover
02-11-2017 20:00 - 1h 30m E.2.23
Reorganização do código do Servidor Web. Objectivos:
Eliminar idioma if/else
Estruturar o Servidor Web em Componentes (designados Middlewares) que possam ser reutilizados
Middleware - Componente de SW que pode ser agregado com outros Middlewares formando um Stack para atendimento de pedidos e respostas.
Exemplos de tecnologias baseadas em Middleware Pipeline: express, connect, OWIN, ...
Especificação da API de um módulo connect-naif para construção de um Stack de Middleware
Implementação do esqueleto do módulo connect-naif
Middleware:
função com o descritor (req, resp, next) => void
faz uma acção e no final ou 1) passa ao próximo ou 2) termina o Pipeline
API do connect:
const connect = require('./connect-naif.js') -- retorna uma função
const pipe = connect() -- cria a instancia de um Pipeline
pipe.use((req, resp) => {….}) -- adiciona um Middleware ao Pipeline
http.createServer(pipe) -- adiciona o Pipeline como handler do servidor HTTP
Aula 23 - Implementação de um módulo connect ¶  Editar   Remover
06-11-2017 10:00 - 1h 30m E.2.23
Resolução do TPC06 implementação de um módulo connect-naif
Adição de sobrecarga ao método use(pathname, middleware)
Adaptação da aplicação footballWebApp para utilização do módulo connect-naif
Implementação de middleware para:
parsing do req.url e adição de query a req
adição da função utilitária send() a resp
Actualização da função utilitária view() para fazer cache dos templates.
Composição de pipeline de middlewares noutros middlewares
Aula 24 -- connect ¶  Editar   Remover
06-11-2017 20:00 - 1h 30m E.2.23
Substituição do connect-naif pelo connect
Adição do middleware serve-favicon
Middleware de erro: (err, req, resp, next) => void e utilização de next(err)
express-generator:
suporte para diferentes view engines já existentes: --hbs (Handlebars), --ejs (Jade)
Aula 25 - express ¶  Editar   Remover
09-11-2017 10:00 - 1h 30m E.2.23
express:

Extensão do connect
connnect + funcionalidades:
Routing -- API com suporte para cada método HTTP, e.g. app.get(path, …), app.post(path, …), etc
Integração com View Engine -- res tem um método render(viewName, context)
resp.send() -- inclui chamada ao end() no fim e assume um content-type HTML
resp.json() -- serializa (JSON.stringify) objecto em JSON e assume contente-type JSON.
Composição de pipelines através de express.Router:

A router object is an isolated instance of middleware and routes. You can think of it as a “mini-application,” capable only of performing middleware and routing functions. Every Express application has a built-in app router.
express-generator:

Divisão da aplicação em:
app.js -- Instância de express como Pipeline de Middlewares
routes -- ”sub-pipelines” (instâncias de Router) que agregam um conjunto de rotas.
bin\www -- servidor HTTP que usa app.js como listener
Utilização de res.locals

Adaptação do footballWebApp à estrutura do express-generator

Aula 26 -- Route parameters, Layout, Partials ¶  Editar   Remover
13-11-2017 10:00 - 1h 30m E.2.23
Passagem de parâmetros/dados por:
query-string
corpo do pedido
route parameters
Adaptação de footballWebApp para servir recursos estáticos (e.g. css)
express.static(..)
layout.hbs
partial views e hbs.registerPartials
construção de uma partial com as Ligas Favoritas em footballWebApp
Aula 27 -- Forms, Cookies e Sessão ¶  Editar   Remover
13-11-2017 20:00 - 1h 30m E.2.23
SEMÂNTICAS distintas do POST e GET:
POST submete dados – não é idempotente e pode produzir um novo URI
GET idem-potente – dois pedidos de GET iguais e consecutivos têm o mesmo resultado.
PUT e DELETE são idempotentes.
Elemento FORM. Atributos:

action que identifica o endpoint/handler
enctype: application/x-www-form-urlencoded, multipart/form-data quando o formulário inclui um <input type=“file”>
Implementar a Adição de Liga aos Favoritos em footballWebApp

Introdução à manutenção de estado no cliente (browser) através de Cookies
Parametrização de cookies com: expires, domain e path
Módulo node js cookie-parser
Exempos de utilização:
Leitura: req.cookies
Escrita: resp.cookie(nome, valor)
Setup Mw de manutenção de sessão: app.use(session({...}))
Introspecção do objecto req.session
Aula 28 -- Autenticação, Passport ¶  Editar   Remover
16-11-2017 10:00 - 1h 30m E.2.23
Autenticação inclui:

Credenciais ---> Identidade de um utilizador
Identificação de um utilizador em pedidos HTTP seguintes – COOKIE ---> user.
passport inclui:

authenticate(stratName) - retorna um Mw que: credenciais ---> user
use(stratName, StrategyObject) -- adiciona uma estratégia com o identificador dado por stratName
função login em req -- req.login() - que estabelece uma sessão de login (em Cookies) (usado pelo Mw do ponto 1.)
session() - retorna um middleware que: COOKIE ---> user
initialize() - retorna um middleware que adiciona login() e logout() a req.
Fluxo de autenticação na aplicação web segue os passos:

Browser: post /login: submissão das credenciais ao servidor
Um midleware atende o pedido 1. : parsing dos parâmetros e passa a userService
userService: credenciais ----> user
Se SUCESSO então user ----> COOKIE, através de req.login()
redirect()
Mw dado por passport.session(): obtem o user a partir do COOKIE e grava na propriedade req.user.
Setup do processo de autenticação em footballWebApp:

view login.hbs e layout.hbs com info de profile do utilizador.
BD de utilizadores /data/usersDb.json
usersService.js -- API acesso à BD de utilizadores: find(), authenticate() e save()
Setup dos Middlewares de manutenção de sessão passport:
app.use(session({...}))
app.use(passport.initialize()) -- adiciona login() e logout() a req.
app.use(passport.session()) -- session -> user id -> deserialize(id) -> user -> req.user
Configurar:
passport.serializeUser(): user --> id
passport.deserializeUser():id ---> user
Middleware para copiar req.user para res.locals a usar na informação de perfil.
Aula 29 -- Laboratório ¶  Editar   Remover
22-11-2017 10:00 - 1h 30m LS1
Esclarecimento de dúvidas do Trabalho 1

Aula 30 -- Laboratório ¶  Editar   Remover
22-11-2017 20:00 - 1h 30m LS1
Esclarecimento de dúvidas do Trabalho 1

Aula 31 -- CouchDB ¶  Editar   Remover
23-11-2017 10:00 - 1h 30m E.2.23
Susbtituição do build-routes.js pelo package npm connect-controller

Base de Dados CouchDB :

Criação de uma BD tasks- PUT /tasks
Adição de uma nova task - PUT /tasks/:taskid ou POST /tasks. Task a criar vai no corpo do pedido HTTP com o Content-Type: application/json.
Atualização de uma task - PUT /tasks/:taskid. Task a criar vai no corpo do pedido HTTP com o Content-Type: application/json.
Remoção de uma task - DELETE /tasks/:taskid
Análise Status codes HTTP retornados
Futon -- Web GUI Administration Panel -- http://127.0.0.1:5984/_utils/
Aula 32 - Flash Messages ¶  Editar   Remover
27-11-2017 10:00 - 1h 30m E.2.23
Passagem de informação ao /login em caso de falha de autenticação.
Utilização do estado de sessão.
Alteração da view login.hbspara apresentar a flash message
Utilização do módulo connect-flash
Métodos req.flash(key, value) e req.flash(key) para leitura (remove da sessão após leitura).
Revisão Arquitectura de uma aplicação Web
Distinção entre Javascript servidor versus cliente (Frontend)
Tag HTML script
Aula 34 - DOM ¶  Editar   Remover
27-11-2017 20:00 - 1h 30m E
DOM -- Define a estrutura lógica dos documentos e a forma de acesso e manipulação
Estrutura de objectos que espelha a estrutura do documento original.
Tudo é Node: Attr, Element e Document
Criação de nós. document: createElement(), createTextNode();
Construir a estrutura em árvore. Node: appendChild() e removeChild()
Formatação. Element: setAttribute(name, value)
Obter elementos. document: document::getElementById() e document::querySelector()
Propriedade DOM de manipulação de elementos:
innerHtml -- String com conteudo HTML dos elementos descendentes
appendChild() -- adiciona um nó DOM à lista de descendentes.
Análise comparativa do innerHtml += ... <versus> appendChild(...)
Aula 35 -- Events, AJAX ¶  Editar   Remover
30-11-2017 10:00 - 1h 30m E.2.23
Event – EventHandler and EventListener

interface EventTarget:Node{ 
     void  addEventListener( String type, EventListener listener, bool Capture/Buble);
}
node.["on" + type] = callback;
1º fase de captura: percorre a árvore desde a raiz até ao nó destinatário
2ª fase bubble: o inverso.
Event.preventDefault() - cancela a captura;
Event.stopPropagation() - cancela a propagação bubble;
XMLHttpRequest -- suporte do browser para AJAX. API nativa do browser para realização de pedidos HTTP.
var xhr = new XMLHttpRequest()
onreadystatechange – evento
open(<verbo>, < uri>) – definição do endpoint pedido HTTP
send() – envio do pedido HTTP
status – propriedade com o código da resposta HTTP
responseText – propriedade com o corpo da resposta HTTP
readyState – propriedade com o estado de pedido e resposta AJAX:
0: (Unset) - O método send() ainda não foi invocado
1: (Opened) - o método send() foi invocado, encontrando-se o pedido a ser processado
2: (Headers Received) - o método send() foi completado e a resposta recebida
3: (Loading) - A resposta está a ser processada
4: (Complete) - A resposta foi processada e pode ser consultada
Aula 36 - Laboratório ¶  Editar   Remover
11-12-2017 10:00 - 1h 30m LS1
Esclarecimento de dúvidas do Trabalho 3
Aula 37 - Laboratório ¶  Editar   Remover
11-12-2017 20:00 - 1h 30m LS1
Esclarecimento de dúvidas do Trabalho 3

Aula 38 - Exercícios ¶  Editar   Remover
15-12-2017 10:00 - 1h 30m E.2.23
Resolução do Grupo 2 do exame 2ª Época (14 de Julho de 2017)
Aula 39 - Laboratório ¶  Editar   Remover
20-12-2017 10:00 - 1h 30m E.2.23
Esclarecimento de dúvidas do Trabalho 3

Aula 40 - Laboratório ¶  Editar   Remover
20-12-2017 20:00 - 1h 30m LS2
Esclarecimento de dúvidas do Trabalho 3

Aula 41 - Exercícios ¶  Editar   Remover
21-12-2017 20:00 - 1h 30m E
Resolução do exame 2ª Época (14 de Julho de 2017)
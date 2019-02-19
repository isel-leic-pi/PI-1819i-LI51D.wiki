# Aulas

* [Aula 01 (11-09-2018) - Apresentação](#aula-01)
* [Aula 02 (13-09-2018) - Introduçao; Scopes](#aula-02)
* [Aula 03 (18-09-2018) - Scopes, Tipos e Funções](#aula-03)
* [Aula 04 (20-09-2018) - Funções: Declaração, definição e argumentos](#aula-04)
* [Aula 05 (25-09-2018) - Funções: Invocação, `apply()`, `call()`, constructor e prototype](#aula-05)
* [Aula 06 (27-09-2018) - Arrays](#aula-06)
* [Aula 07 (02-10-2018) - Node.js: Introdução](#aula-07)
* [Aula 08 (04-10-2018) - Networking](#aula-08)
* [Aula 09 (09-10-2018) - Networking - part 2](#aula-09)
* [Aula 10 (11-10-2018) - Npm e Tests com Mocha](#aula-10)
* [Aula 11 (16-10-2018) - Comandos e repositório de dados. Web: Uri](#aula-11)
* [Aula 12 (18-10-2018) - Protocolo HTTP](#aula-12)
* [Aula 13 (23-10-2018) - HTTP e ElasticSearch](#aula-13)
* [Aula 14 (25-10-2018) - Aula prática - Laboratório 1](#aula-14)
* [Aula 15 (30-10-2018) - Aula prática: Trabalho - Parte 1](#aula-15)
* [Aula 16 (06-11-2018) - Aula prática: Trabalho - Parte 1](#aula-16)
* [Aula 17 (08-11-2018) - Aula prática: Trabalho - Parte 1](#aula-17)
* [Aula 18 (13-11-2018) - TPC5. Aula prática: Trabalho - Parte 1](#aula-18)
* [Aula 19 (15-11-2018) - Aula prática: Trabalho - Parte 1](#aula-19)
* [Aula 20 (20-11-2018) - Módulo Express](#aula-20)
* [Aula 21 (22-11-2018) - Cookies HTTP](#aula-21)
* [Aula 22 (27-11-2018) - Promises e `async` / `await`](#aula-22)
* [Aula 23 (29-11-2018) - Utilização de `async` / `await` e módulo node-fetch na aplicação de gestão de tarefas](#aula-23)
* [Aula 24 (04-12-2018) - HTML e CSS](#aula-24)
* [Aula 25 (06-12-2018) - JavaScript de cliente. Modelo de objetos criado pelo _browser_](#aula-25)
* [Aula 26 (11-12-2018) - Aula 25 - JavaScript de cliente. Modelo de objetos criado pelo _browser_](#aula-25)

---

## <a name="aula-01">Aula 01 - Apresentação</a>
_11-09-2018 (08:00/11h00 - G.2.09)_

**Sumário**
* Apresentação da disciplina de Programação na Internet -- PI
* Regras de avaliação
* Bibliografia
* Documentação suplementar: [nodeschool.io](https://nodeschool.io/) e [github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)

---
* Evolução histórica de PI e crescendo da importância do Javascript. Evolução da tecnologia de servidor até ao **Node.Js**.
* Arquitectura Cliente <=> Servidor
* Distinção entre tecnologia Web de cliente (browser) e servidor.
* V8 JavaScript Engine projecto open-source de uma máquina virtual da Google, parte integrante do Browser Chrome, lançado em 2008.
* **V8** como um **Ambiente Virtual de Execução** com as mesmas características de outros ambientes como JVM, ou CLR.
* Os componentes são distribuídos em código fonte JavaScript, podendo o JavaScript ter também uma perspectiva de linguagem intermédia como target de compiladores de linguagens como o Scala, Clojure, entre outras.
* O ambiente Node.js concilia a **máquina virtual V8 + modelo de distribuição e reutilização de componentes** -- **NPM** package manager
---
**Recursos**

* [Node.js](https://nodejs.org/)
* [V8 wiki](https://github.com/v8/v8/wiki)
* [npm](https://www.npmjs.com/)
* [nodeschool.io](https://nodeschool.io/)
* [TPC 01](TPC#tpc-01)

----
## <a name="aula-02">Aula 02 - Introduçao; Scopes</a>
_13-09-2018 (11:00/12h30 - G.2.08)_

* Standard de uma linguagem de script. **ECMA – 262**
* Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objectivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6
* Análise das características da linguagem de programação Javascript como: dinâmica, funcional, untyped, e interpretada.
* let e const – variáveis que NÃO podem ser usadas fora do bloco em que foram declaradas. Temporal Dead Zone
* var - scope da função onde é declarada. Recomendação de NÃO usar.
---
**Recursos**
* [devdocs.io](http://devdocs.io/) - Documantação sobre as diversas tecnologias tratadas na UC
* [ECMA-262](https://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf) - Especificação/norma da linguagem JavaScript (aka. ECMAScript)
* [TPC 02](TPC#tpc-02)

---

## <a name="aula-03">Aula 03 - Scopes, Tipos e Funções</a>
_18-09-2018 (08:00/11h00 - G.2.09)_

* Ambiente de desenvolvimento:
   * Editor e.g. Visual Code, Notepad++, InteliJ, etc.
   * Modo use strict
   * **ESLint** -- Javascript linter
* Scopes:
   * `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
   * `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.   
* Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
* Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
* operador `typeof` e `instanceof`
* Objetos
  * Um **objeto** em JavaScript é um contentor de pares nome-valor!
  * **Objecto Literal**: `{ prop1: valor1, prop: valor2, …}`
  * **propriedades** são membros de um objecto que armazenam valores.
  **Objeto


* Uma propriedade que armazena uma função é um **método**

Introspecção sobre objectos em Javascript  (comparação com Reflexão via .Net ou Java):

   * Enumeração sobre nomes das propriedades  de um objecto – `for(var key in objRef)`
   * Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
   * Chamar um método com nome dado por uma expressão: `obj[exp]()`

***

* **Funções**
  * São **first-class objects** -- as funções têm todas funcionalidades que tem qualquer outro objecto JavaScript:
    * Podem ser atribuídas a variáveis
    * Podem ser passadas por parâmetro
    * Podem ter propriedades definidas pelo programador (campos ou métodos)

  * Têm uma capacidade adicional sobre os objectos que é poderem ser **invocadas**.
---
**Recursos**
* [strict mode](http://devdocs.io/javascript/strict_mode)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/53209f76c97d3ca52c84d156211dfc585fce652c)

---
## <a name="aula-04">Aula 04 - Funções: Declaração, definição e argumentos</a>
_20-09-2018 (11:00/12h30 - G.2.08)_

* As funções são declaradas como literais que criam um valor função. 3 formas:
  * função sem nome - definição de função - e.g. `function () {}` (função anónima)
  * função com nome - declaração de função - e.g. `function foo()` {}
  * _arrow function_ e.g. `() => {}` (função anónima)
* Uma função tem uma propriedade `name` que guarda o nome declarado na função.
* Funções anónimas têm a propriedade `name` igual a _string_ vazia (`""`).
* O nome da variável que refere uma função != da propriedade name dessa função
* Todas as funções recebem dois parâmetros implícitos: `this` e `arguments`
* `arguments` é uma colecção com o mesmo comportamento de _array_ mas sem os seus métodos
* O número de argumentos, não tem que coincidir com o número de parâmetros

---
**Recursos**
[Eloquant JavaScript - Chapter 3: Functions](https://eloquentjavascript.net/03_functions.html)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/3e0f6cf1e73eb231272f1c104f58a438fb8333b4)


---

## <a name="aula-05">Aula 05 - Funções: Invocação, `apply()`, `call()`, constructor e prototype</a>
_25-09-2018 (08:00/11h00 - G.2.09)_

* 4 formas de chamar uma função:
  1. Como uma função -- this igual a undefined
  2. Como um método -- this igual ao target e.g. `target.methodName()`
  3. Como construtor -- this igual ao objecto criado e.g. `new funcName()`
  4. com apply() ou call()

* Função Construtora - Chamada realizada com o operador prefixo `new`
     * O operador `new` altera o significado do `this` que refere o objecto criado;
     * O construtor retorna implicitamente o novo objecto (`this`) a não ser que haja retorno explícito;
     * Função Construtora --- tem uma propriedade explícita `prototype`.
     *  Utilização de `Function::call()` para chamar um construtor "base"

* Nas _arrow functions_ este comportamento altera-se: **o `this` de uma _arrow function_ é sempre o `this` que existia no momento da definição**. Sendo assim o `this` não muda dependendo da forma como a função é chamada

* _Prototypes_
  * Objecto ––– `constructor` –––> função Construtora (código) ––– `prototype` –––> objecto Protótipo.
  * O protótipo tem a semântica do padrão de desenho Prototype
  * O protótipo serve de “modelo” à criação de novos objectos
  * Cada objecto tem uma propriedade implícita que refere o seu protótipo.
  * Exemplos de actualização do `prototype` e reflexo nos objectos com esse `prototype`
  * __proto__ -- !!!!Não standard!!!!!!
  * `Object.create(prototipo)` -- cria um novo objecto cujo protótipo é o parâmetro recebido
  * `Object.setPrototypeOf()`
  * `Object.getPrototypeOf()`
  * _Properties Lookup_ (**o objecto tem precedência sobre o protótipo**)
    * Primeiro procura no objecto uma propriedade com o nome igual
    * Caso não encontre, então procura no prototype uma propriedade com esse nome
prototype chain
  * Sobreposição de propriedades e comportamento do _prototype chain_

---
**Recursos**
* [Eloquant JavaScript - Chapter 6: The Secret Life of Objects](https://eloquentjavascript.net/06_object.html)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/51b80d7d11b7dddbd5232c48550587c20afb1b14)
* [TPC 03](TPC#tpc-03)

## <a name="aula-06">Aula 06 - Arrays</a>
_27-09-2018 (11:00/12h30 - G.2.08)_

* Arrays literais: [“elem1”, , “elem2”] -- a posição 1 fica com o elemento undefined;
* Crescem automaticamente, como List do Java ou .Net;
* Não são tipificados;
* Os elementos são obtidos por uma chave numérica, ou em string, tal como para as outras propriedades.
* A principal diferença para os objectos é que têm uma propriedade length.
* A maioria das funções par manipulação de _arrays_ estão no seu prototype. Exemplos de utilização: `filter`, `foreach`, `push`, `pop`, `map`

---
**Recursos**
* [Data Structures: Chapter 4: Objects and Arrays](https://eloquentjavascript.net/04_data.html)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/39535f26e9b46b151916be031c381c7ed4e6642a)

---

## <a name="aula-07">Aula 07 - Node.js: Introdução</a>
_02-10-2018 (08:00/11h00 - G.2.09)_

* Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;
* **Event Loop** para executar **operações** (na forma de **callbacks**) quando um **evento** ocorre. 
* _Felix Geisendörfer_: “everything runs in parallel except your code.”
* Vários **callbacks** podem responder a um mesmo evento, **mas só um** é executado em cada instante – **sequencialmente**.
* Os **callbacks NÃO são interrompidos por outros callbacks**, nem correm em paralelo com outros callbacks.
* Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente _single-threaded_.
* Todas as operações de I/O do Node.js podem ser executadas em paralelo e.g. ler ficheiros; pedidos HTTP,….
* As operações de I/O usam técnicas **non-blocking**.

---

Distinção entre os modelos:
* single-threaded com IO bloqueante
* _multi-threaded_ 
* single-threaded com IO não-bloqueante assíncrono

Distinção entre modelo de chamada **síncrono** versus **assíncrono**.
* Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada síncrono vs assíncrono.

* Exemplo de bloqueio da thread principal Node.js
---
* Módulos em Node.js
  * `require(‘nome’)` -- incorpora um módulo Node na forma de um objecto.
  * **módulo** -- biblioteca Javascript que disponibiliza funcionalidades.
  * `fs = require('fs')` -- módulo _file system_

* `process.argv` - _arguments vector_ -- argumentos da linha de comando.
* **template strings** -- suporte para _expression interpolation_ `=>` `${expression}`
* **Idiomatic Node.js callback convention** -- `(err, data) => void`:
  * Sucesso: `err` é `null` ou `undefined`
  * Falha: `err` tem um objecto `Error`
  
---

**Recursos** 

* [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
   * Capítulo 1 - How Node.js Applications Work
   * Capítulo 2 
     * Programming for the Node.js Event Loop
     * Reading and Writing Files Asynchronously

* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/76494f6683732bbf6fa8a40e9e55a5070cfeb7c6)

---

## <a name="aula-08">Aula 08 - Networking</a>
_04-10-2018 (11:00/12h30 - G.2.08)_

* Serviços de Rede: 1) **ligam** _endpoints_ e 2) **transmitem** dados entre os endpoints.
* Serviços Socket TCP, servidor - cliente:
  * servidor - _bind_ num porto com número.
  * clientes - _connect_ ao porto do servidor.
  
* _Networking_, modulo `require(‘net’)`
* `server = require(‘net’).createServer(socket => void )`
* `server.listen(port)` -- vincula o port especificado
* `Socket` é do tipo `EventEmitter` e permite escutar nos eventos. e.g. `socket.on('close', () => void)`
* Ex: servidor envia ao cliente notificações de:
   * início de escuta sobre o ficheiro
   * alterações sobre o ficheiro
* Implementação do servidor e teste a partir de uma consola com **telnet**

* Definição dos handlers dos eventos do servidor: `onNewConnection`, `onFileChanged` e `onConnectionClose`.
* Captura de contexto nos handlers `onFileChanged` -- **Closure**.
* Utilização de `bind()`.

---

**Recursos** 

* [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  * Capítulo 3 - Listening for Socket Connections
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/1effd7cd24a018189c9fdaf3a80524b7383354e4)

---

## <a name="aula-09">Aula 09 - Networking - part 2</a>
_09-10-2018 (08:00/11h00 - G.2.09)_


* Implementação de um protocolo baseado em JSON
* `JSON.stringfy` e `JSON.parse`
* Implementação do `tcp-client`
* `client = require('net').connect(port) `
* `client.on('error',  err => console.log('ERROR: ' + err.message))`
* `client.on('data', data => { ... }`

***

* Limites dos **Eventos** `!=` Limites das **Mensagens**
* Exemplo de erros: 
  1. Evento `data` com 2 mensagens JSON
  2. Mensagem JSON dividida em 2 ocorrências do Evento `data`.
* Reestruturação do Cliente `file-watcher-client`: 
  1. _Buffering incoming data_ (objecto `StreamJsonParser`)
  2. _Handle each message_
* `file-watcher-client` `<---- msg ---` `:LdjMessages` `<--- data ---` `:Socket`
* Especificação do módulo `ldj-messages` que extende `EventEmitter`
* `EventEmitter` - canal de eventos e gestão de _listeners_ desses eventos.
* `EventEmitter` método `emit(eventName[, ...args])`
* `Socket` `----|>` `Stream` `----|>` `EventEmitter`

* Definição de um módulo en Node.js
  * É exportado o que estiver em `module.exports``
  * Esta propriedade é iniciada com um objeto vazio.
  * Podem ser acrescentadas propriedades a esse objeto: Exº `module.exports.prop1 = ...`
  * O objeto pode ser substituído por um novo: Exº `module.exports = ...`
  * É comim módulos retornarem um objeto função: Exº `module.exports = function() { }`

---

**Recursos** 

* [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  * Capítulo 3 - Extending Core Classes in Custom Modules
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/d481047122ebdd2b70e95e90a09edf22b0739a57)


## <a name="aula-10">Aula 10 - Npm e Tests com Mocha</a>
_11-10-2018 (11:00/12h30 - G.2.08)_

* Node Package Manager (`npm`)
  * É constituido por 3 componentes
    * [website](https://npmjs.com/)
    * [Command Line Interface (CLI)](https://docs.npmjs.com/cli/npm)
    * [Registry](https://docs.npmjs.com/misc/registry)
  * npm CLI
    * `npm init`- Cria um ficheiro package.json 
    * `npm install mocha --save-dev --save-exact` - instala o módulo `mocha` como dependencia de desencolvimento e grava a versão exata.

* Mocha
  * _Framework_ de testes para JavaScript, que pode ser executa em Node.js ou no _browser_ 

  * Os ficheiros com testes são designados de **_spec files_**
  * Um conjunto de testes (_suite_) é definido pela função `describe`
  * Cada teste é definido pela função `it`
  * Execução dos testes: `./node_modules/.bin/mocha` - Executa todas as _specs_ na pasta `test`
---

**Recursos** 

* [npm documentation](https://docs.npmjs.com/)
* [Mocha](https://mochajs.org/)
* [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  * Capítulo 3 - Developing Unit Tests with Mocha
* Código da aula
  * [Commmit1](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/fe8cb5a3c60feeb39f6ea829bce6a3234ac88cf4)
  * [Commmit2](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/604dcc823cc81bc796d143d3784dcc898cdf4522)
  * [Commmit3](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/0daeabdacad44de368c037cdffcb23bf36771b2a)
* [TPC 04](TPC#tpc-04)

---
## <a name="aula-11">Aula 11 - Comandos e repositório de dados. Web: Uri</a>
_16-10-2018 (08:00/11h00 - G.2.09)_

* Implementação de uma aplicação em Node.js que executa comandos através da interpretação dos argumentos da linha de comando, utilizando o módulo `Commander`

* _World Wide Web_
  * Perspectiva Histórica
  * Princípios da _World Wide Web_
    * Identificação - URI
    * Interação - HTTP
    * Formatos - HTML, Json, Texto, etc.

* URI (Uniform Resource Identifier) - Identificador único de um recurso
  * URN (Uniform Resource Name) - Identifica o recurso por nome
  * URL ( Uniform Resource Locator) - Identifica o recurso indicando a forma de acesso e a sua localização 

* URL 
  * Sintaxe:

  ```
  URI = scheme:[//[userinfo@]host[:port]]path[?query][#fragment]
  ```
---

**Recursos** 

* [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  * Capítulo 6 - Commanding Databases 
    * Introducing Elasticsearch
    * Creating a Command-Line Program in Node.js
with Commander
* [Módulo Commander](https://www.npmjs.com/package/commander)
* [Information Management: A Proposal](https://www.w3.org/History/1989/proposal.html)
* [Architecture of the World Wide Web, Volume One](https://www.w3.org/TR/webarch/)
* [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)
* [URL](https://en.wikipedia.org/wiki/URL)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/7cd2bc3d763ebd5d3a7235d39e316c9fc375e850)

---
## <a name="aula-12">Aula 12 - Protocolo HTTP</a>
_18-10-2018 (11:00/12h30 - G.2.08)_

* HTTP (_Hypertext Transfer Protocol_) 
  * Características do HTTP: 
    * nível aplicacional
    * **_stateless_**
    * pedido-resposta 
    * o protocolo subjacente deve suportar entrega fiável – e.g. TCP.
  * Sintaxe de um pedido e resposta HTTP:
    `<Request Line>\r\n`
    `[<HeaderFields>\r\n]+`

    * `Request Line: <RequestMethod> <Uri> <HttpVersion>`
      * RequestMethod: 'GET´| ´POST` | `PUT` | `DELETE`, ...
      * Uri: Uri absoluto para o recurso ou apenas a componente da _path_ e seguintes
      * HTTP/1.1
    * HeaderFields: Pares <Name>: <Value> 
      * Headers pedido: _Host_, _Accept_, etc
      * Headers resposta: _Server_, _Set-Cookie_, _Cache-Control_
      * Headers entidade (podem ser usados nos pedidos e respostas): _Content-Type_, _Content-Length_, _Content_Encoding_


  * **Schemes**, e.g. _scheme_ `http://`--DNS e protocolo http
  * Pedidos e resposta HTTP via _telnet_:
```
> set crlf
> open www.example.com 80
> PRES ENTER
> GET / HTTP/1.1
> Host: www.example.com
> duas vezes CRLF
```
* Demonstração de pedidos e resposta HTTP via _curl_ e _browser_;
* Gamas de códigos de estado HTTP: 100, 200, 300, 400 e 500.
* HTTP status code `200 ok` e `201 Created`.
* Parâmetros em _query-string_
* **URIs**, **recursos** e sua **representação**. 
* Exemplo do mesmo *recurso* com duas representações XML ou json:
  * [api.worldweatheronline.com/past-weather.ashx?format=xml](http://api.worldweatheronline.com/premium/v1/past-weather.ashx?q=37.017,-7.933&date=2018-04-01&enddate=2018-04-30&tp=24&format=xml&key=2b47b86dfc2a4212b9f95738181610)
  * [api.worldweatheronline.com/past-weather.ashx?format=json](http://api.worldweatheronline.com/premium/v1/past-weather.ashx?q=37.017,-7.933&date=2018-04-01&enddate=2018-04-30&tp=24&format=json&key=2b47b86dfc2a4212b9f95738181610)

---
**Recursos**
* [RFC 2616 - HTTP1.1](https://www.w3.org/Protocols/rfc2616/rfc2616.html)
* HTTP @ Devdocs.io
  * [HTTP home](http://devdocs.io/http/)
  * [Protocolo HTTP Overview](http://devdocs.io/http/overview)

-----
## <a name="aula-13">Aula 13 - HTTP e ElasticSearch</a>
_23-10-2018 (08:00/11h00 - LH3)_

* RESTFull API - baseada em HTTP + recursos identificados por URI
  * HTTP GET - retorna um recurso
  * HTTP PUT - criar/actualiza um recurso identificado por um URI
  * HTTP DELETE - remove um recurso
  * HTTP POST - quando o URI não é conhecido

* Definição dos métodos HTTP:

|Método   | Seguro   | Idempotente  |   
|---------|----------|--------------|
| GET     |    X     |   X          |
| PUT     |          |   X          |
| DELETE  |          |   X          |
| POST    |          |              |


* Definição de API REST para aplicação de gestão de notas


|Método   | Uri          | Descrição               | Exemplo      
|---------|--------------|-------------------------|----------------
|  GET    | /notes       |   Listar notas          | GET /notes
|  GET    | /notes/:id   |   Detalhes de uma nota  | GET /notes/1       
|  DELETE | /notes/:id   |   Apagar uma nota       | DELETE /notes/1
|  PUT    | /notes/:id   |   Atualizar uma nota    | PUT /notes/1
|  POST   | /notes       |   Criar uma nota        | POST /notes

-----
**ElasticSearch**

* ElasticSearch - _schema-free_ + RESTful + NoSQL
* ElasticSearch - Armazena e indexa documentos JSON via HTTP
* _run_: `> elasticsearch`
* RESTFull API
* Elastic - Recursos = Documentos JSON
* Documentos JSON URI = `elastic host``/``indice``/``type`
   * `curl http://localhost:9200/_cat` -- informação do cluster
   * `curl http://localhost:9200/_cat/indices` -- listar índices
   * `curl http://localhost:9200/_all` -- detalhes de todos os índice
   * `curl http://localhost:9200/notes` -- detalhes de um índice, e.g. `notes`
   * `curl http://localhost:9200/notes/_search` -- listar documentos de um índice, e.g. `notes`
   * `curl http://localhost:9200/notes/note/pg1001` -- detalhes de um documento com `_id` = `pg1001` e `type` = `note`
* Manipular: 
   * `curl -X PUT http://localhost:9200/notes` -- Criar um índice, e.g. `notes`
   * `curl -X DELETE http://localhost:9200/notes/note/n001` -- Apagar o documento com `_id` = `n001`
   * `curl -X POST` versus `PUT` para criar um documento com o conteúdo do ficheiro `The-Art-of-War.json`.

```
> curl -X PUT --data "@note1.json" -H "Content-Type: application/json" http://localhost:9200/notes/note/n01
> curl -X POST --data "@note2.json" -H "Content-Type: application/json" http://localhost:9200/notes/note
```
* Postman
  * Criação de coleções de pedidos
  * Definição de variáveis em _environments_

---
**Recursos**

* [Http Method Definition](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)
* [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
* ElasticSearch
  * [Principais Conceitos](https://www.elastic.co/guide/en/elasticsearch/reference/current/_basic_concepts.html)
  * [API Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs.html)
* Postman 
  * [Postman site](https://www.getpostman.com/)
  * [Coleção ElasticSearch](Docs/ElasticSearch.postman_collection.json) - Formato para importação no Postman
  * [Environment ElasticSearch](Docs/ElasticSearch-Localhost.postman_environment.json) - Formato para importação no Postman
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/48d89f7b92b2ad4b1e7306ffab3905df9b29febd)

---

## <a name="aula-14">Aula 14 - Aula prática</a>
_25-10-2018 (11:00/12h30 - G.2.08)_

* Aula prática

---

**Recursos**

* [Guião para o laboratório 1](Laboratórios#lab-01)

---
## <a name="aula-15">Aula 15 - Aula prática: Trabalho - Parte 1</a>
_30-10-2018 (08:00/11h00 - LH3)_


* Aula prática de apoio à realização da 1ª parte do trabalho prático
* Guião para a aula:
  1. Ler [notícia 2](https://github.com/isel-leic-pi/PI-1819i-LI51D/wiki/Not%C3%ADcias#noticia#02) e realizar o que aí está descrito.
  1. Implementar o ponto 1 definido no enunciado e apresntar a solução ao docente, antes de iniciar qualquer implementação
  1. Criar uma coleção no Postman com o nome Foca
     1. Adicionar a essa colação um pedido para cada uma das rotas definidas em 1 (neste momento não será possível realizar estes pedidos, mas ficam já definidos e guradados na coleção Foca).
  1. Criar a estrutura do projeto com os seguintes ficheiros:
     * `package.json`
     * `foca-server.js`
     * `web-api/foca-web-api.js`
     * `services/foca-service.js`
     * `data/football-data.js`
     * `data/foca-db.js`
     * `tests/foca-web-api-tests.js`
     * `tests/foca-service-tests.js`

---
**Recursos**

* [Trabalho prático - Parte 1](Trabalhos#parte1)

---

## <a name="aula-16">Aula 16 - Aula prática: Trabalho - Parte 1</a>
_06-11-2018 (08:00/11h00 - LH3)_

* Aula prática de apoio à realização da 1ª parte do trabalho prático

---
**Recursos**

* [Trabalho prático - Parte 1](Trabalhos#parte1)

---

## <a name="aula-17">Aula 17 - Aula prática: Trabalho - Parte 1</a>
_08-11-2018 (11:00/12h30 - G.2.08)_

* Aula prática de apoio à realização da 1ª parte do trabalho prático

---
**Recursos**

* [Trabalho prático - Parte 1](Trabalhos#parte1)

---

## <a name="aula-18">Aula 18 - TPC5. Aula prática: Trabalho - Parte 1</a>
_13-11-2018 (08:00/11h00 - LH3)_

* Implementação do TPC 5
* Aula prática de apoio à realização da 1ª parte do trabalho prático

---
**Recursos**

* [Trabalho prático - Parte 1](Trabalhos#parte1)
* [TPC 5](TPC#tpc-05)

---
## <a name="aula-19">Aula 19 - Aula prática: Trabalho - Parte 1</a>
_15-11-2018 (11:00/12h30 - G.2.08)_

* Aula prática de apoio à realização da 1ª parte do trabalho prático

---
**Recursos**

* [Trabalho prático - Parte 1](Trabalhos#parte1)

 ---

## <a name="aula-20">Aula 20 - Módulo Express</a>
_20-11-2018 (08:00/11h00 - LH3)_

* Módulo Express:
  * _Middlewares_
    * São funções que têm acesso ao objeto `Request` (`req`) e `Response` (`res`) e a função `next`, no cíclo de atendimento de um pedido HTTP.
    * função com o descritor `(req, resp, next) => void`
    * Podem realizar as seguintes tarefas:
      * Executar código 
      * Alterar os objetos `Request` e `Response`
      * Terminar o pedido (enviando a resposta)
      * Invocar o _middleware_ seguinte
    * _Built-in middlewares_
      * `express.static` - serve conteúdos estático 
      * `express.json` - _parsing_ de _payloads_ JSON
      * `express.urlencoded` - _parsing_ de _URL-encoded payloads_

  * _Routing_
    * Determina como a aplicação responde a um pedido para um _endpoint_
    * Registo de rotas/_endpoints_
      * Método HTTP
      * _path_
      * _handler_ - função que é invocada quando há um pedido para a rota registada
  * Passagem de parâmetros/dados por:
    * _route parameters_
    * query-string
    * corpo do pedido
  * Acesso ao corpo do pedido HTTP `req.body`
    * É necessário um _middleware_ para cada `content-type`
    * Utilização do _middleware built-in_ `express.json()`

* Implementação da aplicação de gestão de tarefas utilizando o módulo express.
* Implementação de um middleware que mede e mostra na consola o tempo que demora o processamento de cada pedido HTTP, utilizando duas estratégias:
  * Substituição do método `end` do objeto `Response`
  * Registo no evento `finsh` do objeto `Response`

---
**Recursos**

* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/6a9e654f165ee46bf1ee97fc3fff9b8f0c1bd092)
* [Módulo Express](http://expressjs.com/)
  * [_Middlewares_](http://expressjs.com/en/guide/writing-middleware.html)
  * [Routing_](http://expressjs.com/en/guide/routing.html)
* [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  * Capítulo 7 - Developing RESTful Web Services
    * Advantages of Express
    * Serving APIs with Express

---

## <a name="aula-21">Aula 21 - _Cookies_ HTTP</a>
_22-11-2018 (11:00/12h30 - G.2.08)_

* Utilização do Middleware morgan para logging  

* Introdução à manutenção de estado no cliente (browser) através de _Cookies_ HTTP
  * Mecanismo do protocolo HTTP para que as aplicações possam manter estado do cliente, armazenando informação no cliente na forma de pares nome=valor.
  > It remembers stateful information for the stateless HTTP protocol.
  * Criação do _Cookie_: _Header_ `Set-Cookie` na resposta HTTP
  * Envio de Cookies: _Header_ `Cookie` no pedido HTTP
  * Parametrização de _cookies_ com: `expires`, `domain` e `path`

* Utilização de _cookies_ com o módulo Express  
  * Módulo node.js `cookie-parser`
  * Exempos de utilização:
    * Leitura: req.cookies
    * Escrita: resp.cookie(nome, valor)

* Aplicação de gestão de tarefas "lembra-se" da última tarefa a que o utilizador acedeu.
  
---
**Recursos**

* [Cookies](https://devdocs.io/http/cookies)
* [Módulo `cookie-parser`](http://expressjs.com/en/resources/middleware/cookie-parser.html)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/6a9e654f165ee46bf1ee97fc3fff9b8f0c1bd092)
* [Módulo Morgan](https://github.com/expressjs/morgan)

---

## <a name="aula-22">Aula 22 - Promises e `async` / `await`</a>
_27-11-2018 (08:00/11h00 - LH3)_

* Execução de uma função termina com: conclusão (_sucesso_) `^` excepção (_falha_);
* Modelos assíncronos: 
  1. _callback_ `(err, data) => {...}` -- `err` e `data` traduzem os 2 casos de _sucesso_ ou _falha_.
  2. `EventEmitters` usam dois eventos distintos `.on('error')` e `.on('data')`.
  3. `Promise` é um objecto que encapsula os dois possíveis resultados: _sucesso_ ou _falha_
  4. `async` / `await` -- semelhante ao idioma síncrono.
* Uma `Promise` pode:
  * ser concluída com sucesso (`resolved`) ou falha (`rejected`)
  * adicionar um callback a cada caso através de `.then()` ou `.catch()`
  * ter um dos 3 estados: `pending`, `resolved`, ou  `rejected`
* Exemplo `delay(timeout, success)`
* `then()` como um `map()` ou `flatMap()`
* `Promise.all()` substituição do `parallel()`
* Transformar a API do serviço `bundle` de _callback_ para `Promise`

* `async` / `await` -- construção da linguagem que permite ter uma chamada assíncrona, escrita num idioma semelhante ao síncrono.
  * O código que fica a seguir a um `await` é executado na dontiuação da Promisse
  * `await`só pode ser chamado em funções `async`

---

* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/e03c92bad43a6f3dd9b83b2a04987372699bc707)
* [Promise](https://devdocs.io/javascript-promise/)
* [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  * Capítulo 7 - 
    * Simplifying Code Flows with Promises
    * Emulating Synchronous Style with async and await

---

## <a name="aula-23">Aula 23 - Utilização de `async` / `await` e módulo node-fetch na aplicação de gestão de tarefas</a>
_29-11-2018 (11:00/12h30 - G.2.08)_

* Aplicação de gestão de tarefas reimplementade de modo a usar
  * Modelo assincrono através das construções `async` / `await`
  * Utilização do módulo `node-fetch` para realizar pedidos HTTP.

* _Midleware_ `express.static` para servir conteúdos estáticos. 
  
---
**Recursos**

* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/50f76f10173659a2a2abb3b7f486f50f59e3a71c)
* [Módulo node-fetch](https://www.npmjs.com/package/node-fetch)
* [Midleware express.static](https://expressjs.com/en/4x/api.html#express.static)

---

## <a name="aula-24">Aula 24 - HTML e CSS</a>
_04-12-2018 (08:00/11h00 - LH3)_

* _Hypertext Markup Language (HTML)_
  * Define a estrutura e sgnigicado (semântica) dos documentos
  * Elementos, marcas (_Tags_) e Atributos
  * Nós de texto
  * Estrutura obrigatória de um Documento HTML:
    * `<!DOCTYPE html>`
    * `<html>`
    * `<body>`
    * `<head>`
    * `<meta charset="utf-8">`
  * _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
  * Elementos para organização semântica: `<caption>`, `<thead>`, `<nav>`, etc

___

* _Cascading Style Sheets (CSS)_
  * Linguagem de apresentação para definir a aparência do conteúdo
  * CSS: _Selector_, _Properties_ e _Values_
  * Sintaxe: `selector{propriedade:valor; ...}`
  * Seletores simples:
    * Tipo (elemento): `p`
    * Classe: `.someClass`
    * Id: `#someId`
    * Atributos: `[attr] [attr=value] [attr~=value] [attr|=value] [attr^=value] [attr$=value] [attr*=value]`
  * Seletores Combinados
    * Descendentes: `p span`
    * Filhos: `p > span`
  * Pseudo-classes
    * `selector:pseudo-class`: `tr:nth-child(odd)` e `tr:nth-child(even)`

**Recursos**

* [Learn to Code HTML & CSS](https://learn.shayhowe.com/html-css/)
  * Capítulos 1, 2, 3 e 4˛
* [CSS Selectors](https://devdocs.io/css/css_selectors)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/9a6c53befcb33c9afb3a053064d005946e0f0ffb)

---

## <a name="aula-25">Aula 25 - JavaScript de cliente. Modelo de objetos criado pelo _browser_</a>
_06-12-2018 (11:00/12h30 - G.2.08)_

* Document Object Model (DOM)
  * Define a estrutura lógica, forma de acesso e manipulação de documentos.
  * Obter elementos. `document`: 
    * `document::getElementById()` e `document::querySelector()`
  * `document.body`
  * Propriedade DOM de manipulação de elementos: 
    * `innerHtml` -- `String` com conteudo HTML dos elementos descendentes
    * `innerText` -- `String` com apenas com o texto (sem HTML) dos elementos descendentes
  * Registo em eventos: `node.["on" + type] = callback`
    * `onclck` - ocorre quando o utilizador clica na zona retangular que o nó ocupa
    * `onload` - ocorre quando o nó e todos os recursos dependentes são  'carregados' pelo _browser_
    * `window.onload` - ocorre quando toda a página é carregada (documento + recursos referênciados)

**Recursos**

* [Document Object Model: Introduction](https://devdocs.io/dom/document_object_model/introduction)
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/1b35d8cf822e02c206baab9e27a6bcafa39baa4c)

---

## <a name="aula-26">Aula 26 - </a>
_11-12-2018 (08:00/11h00 - LH3)_

* Eventos DOM
  * `Event` – _EventHandler_ and _EventListener_

```javascript
    interface EventTarget: Node { 
         void  addEventListener(String type, EventListener listener, bool Capture/Buble);
    }
```

* Fases de propagação do evento: 
  * 1º fase de captura: percorre a árvore desde a raiz até ao nó destinatário
  * 2ª fase bubble: o inverso.
* * `node.["on" + type] = callback` - regista evento no destinatátio
* `Event.preventDefault()` - cancela a captura;
* `Event.stopPropagation()` - cancela a propagação bubble;

* CSS
  * _inline_, _internal_ e _external_ styles.
  * Default styles. CSS resets e.g. Eric Meyer's reset

* _front-end_ -- conjunto de recursos HTML, CSS e JavaScript, processados pelo browser que produzem a UI.

* Distinção entre rotas: 
  * RESTFul -- respostas com _payload_ em JSON e.g. `/api/tasks`
  * Servem recursos estáticos e.g. `/public`
* `AJAX` -- _Asynchronous JavaScript And XML_
* `XMLHttpRequest` -- suporte do browser para AJAX. 
* `fetch()` alternativa com API baseada em `Promise`
* `fetch()` utilização em `tasksSearch.js` para pedido à rota `/api/tasks/search`

**Recursos**

* [DOM Events](https://devdocs.io/dom/document_object_model/events)
* [Handlebars]
* [Código da aula](https://github.com/isel-leic-pi/PI-1819i-LI51D/commit/9a6c53befcb33c9afb3a053064d005946e0f0ffb)

---

## <a name="aula-27">Aula 27 - webpack</a>
_06-12-2018 (11:00/12h30 - G.2.08)_

* Webpack -- _bundle your assets_
* _Combines **assets** into a single javascript file - **bundle.js**_ 
* Vantagens: 
  * Reutilização de módulos node.js entre cliente (font-end) e servidor(back-end)
  * _Transpiling_ para versões anteriores JS
  * Reduzir o número de pedidos HTTP
* `webpack.config.js`: `module.exports = { entry: './src/index.js' };`
* `webpack.config.js` `--->` `entry`  `--->` _root file_
* `webpack.config.js`: `output`, `loaders`, `plugins`
   * **loader** -- resolve o `require` no _front-end_
      * Exemplo: `style-loader` e `css-loader`
   * Modelo de **plug-ins**. Exemplo: `html-webpack-plugin`
      * `html-webpack-plugin` -- `plugins: [new HtmlWebpackPlugin()]`
* `html-loader` -- resolução de fontes imagens. 
* `devtool: 'source-map'`

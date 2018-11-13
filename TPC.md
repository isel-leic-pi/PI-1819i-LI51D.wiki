## <a name="tpc-01">TPC 01</a> ##

* Instalar o [node.js](https://nodejs.org)
* Instalar o workshop [Javascripting do nodeschool.io](https://github.com/sethvincent/javascripting)
* Resolver o maior número de exercícios do workshop Javascripting 


## <a name="tpc-02">TPC 02</a> ##
* Instalar e resolver os exercícios do workshop [learnyounode do nodeschool.io](https://github.com/workshopper/learnyounode)

## <a name="tpc-03">TPC 03</a> ##
* Instalar e resolver os exercícios do workshop [Planet Proto](https://github.com/sporto/planetproto)
* Instalar e resolver os exercícios do workshop [Functional Javascript](https://github.com/timoxley/functional-javascript-workshop)

## <a name="tpc-04">TPC 04</a> ##
* Utilizando a _framework_ [Mocha](https://mochajs.org/), adicione mais testes unitátrios que verificam o correto comportamento dos aspetos relevantes de _File Watcher Service_.
* Adicionar suporte para o cliente definir os ficheiros que pretende receber notificações de alteração. Desencolva os respetivos testes unitários que comprovam o correto funcionamento desta funcionalidade.

## <a name="tpc-05">TPC 05</a> ##

1. Implementar o módulo `parallel.js` que exporta a função utilitária `parallel(tasks, callback)` -- _Run the `tasks` array of functions in parallel. If any of the functions pass an error to its callback, the main `callback` is immediately called with the value of the error. Once the `tasks` have completed, the results are passed to the final `callback` as an array._

2. Implementar testes unitátios utilizando a framework Mocha
   1. Implementar um teste unitário para o módulo anterior baseado no seguinte exemplo:

```javascript
const tasks = [
    cb => setTimeout(() => cb(null, 'one'), 200),
    cb => setTimeout(() => cb(null, 'two'), 100)
]
parallel(tasks,(err, results) => {
    // the results array will equal ['one','two'] even though
    // the second function had a shorter timeout.
})
```

    2. Implementar testes unitários que simulem situações de sucesso e erro, utilizando a API desenvolvida no trabalho.
   
3. Utilizar esta função na implementação do 1º trabalho prático
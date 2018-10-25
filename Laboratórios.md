
<a name="lab-01">#Laboratório 1</a>

A implementação do trabalho do Laboratório 3 deve ser entregue no Github no repositório privado do grupo na organização isel-leic-pi. Nesse repositório devem colocar toda a implementação numa directoria com o nome lab3, pelo que o ficheiro `task-service.js` deve ficar localizado no seguinte path: `lab3/lib/task-service.js`.

Devem ainda criar a tag `lab3` referente a esta entrega. **Apenas serão considerados entregues os trabalhos que cumpram estes requisitos**.

## 0. Setup 

1. Instalar o ElasticSearch (Requer JRE >= 8)

2. Criar um shortcut para execução de `elasticsearch.bat` em modo **Administrator**. 

3. Executar alguns dos comandos apresentados na [aula14](https://github.com/isel-leic-pi/PI-1819i-LI51D/wiki/Sum%C3%A1rios#aula-13) para inserção de objectos `task` num índice `tasks/task`.

**NOTA**: deve ter a variável de ambiente `JAVA_HOME` bem definida e a referir a directoria de instalação do JRE ou JDK com a mesma arquitectura da instalação do ElasticSearch. Ou seja, se instalou o ElasticSearch para 64 bits no Windows (localizado em `C:\Program Files`) então o `JAVA_HOME` deve referir uma directoria de instalação do JRE ou JDK com arquitectura a 64 bits, localizado em `C:\Program Files` e **NÃO** em `C:\Program Files (x86)`.

## 1. Implementar uma biblioteca `task-service.js`

Implemente numa biblioteca `task-service.js` a classe `TaskService` para gestão de tarefas armazenadas numa base de dados ElasticSearch. Os documentos `task` seguem uma organização semelhante à usada na aula 13.


Implemente na classe `TaskService` os seguintes membros e o respectivo **teste unitário** pela ordem apresentada. **Não passe à implementação do membro seguinte, sem que o anterior esteja validado por um teste unitário**. 
1. construtor com parâmetros `host` e `index` que formam o URI dos recursos na base de dados ElasticSearch.
3. método de instância `getTask(id, cb)`
4. método de instância `findBy(prop, value, cb)` -- devolve um _array_ com as **tarefas** que tenham a propriedade `prop` com o valor `value`. Use o path `_search?q=prop:value`.
5. método de instância `delete(id, cb)`
6. método de instância `insert(title, description, local, cb)` -- o callback `cb` tem a assinatura `(err, _id) => void` onde `_id` é o identificador único da tarefa gerado pelo ElasticSearch na inserção do documento com o método `POST`
7. método de instância `update(task, cb)`


## 3. Implemente uma aplicação consola para executar operações sobre `task-service.js`.

Use o módulo `commander` descrito na secção “_6.1 Creating a Command-Line Program in Node.js with Commander_” do livro de referência. 

A aplicação deve ter comandos para: listar tarefas, ver detalhes de uma tarefa, apagar, inserir e actualizar uma tarefa.


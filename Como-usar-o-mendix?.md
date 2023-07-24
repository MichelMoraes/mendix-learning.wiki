**## # Como expor um EndPoint ?**

Caso a implementação faça apenas uma consulta no banco de dados, cria-se apenas as estruturas de GESTÃO e de GATEWAY.

Para expor uma API é necessário criar uma estrutura afim de seguir a arquitetura implementada.

Primeiro é necessário criar alguns itens em um diretório com o prefixo GESTAO

No exemplo que vamos ver abaixo, foi implementado o GestaoGradeHoraria, servirá para determinadas ações com passagem de parâmetro tipoProduto com a finalidade de recuperar no banco de dados um objeto com a grade horária para execução de determinadas transações. 

Após isso, será necessário em alguns casos, em Domain Model, criar as entidades, marcar se são persistentes ou não. 

Em Security, crie um usuário. 

Em Mapping crie IM ( Import mappings ) e EM ( Export Mappings) .

Em Microflow crie o microflow que irá executar a tarefa, por exemplo uma busca no banco de dados, etc

Em Microservice, crie o microservice que será exposto com seus respectivos métodos HTTP, nesse item você apontará o IM que servira para a passagem do parâmetro que chega na REQUEST.

Em Resource crie o MD ( message definition ) item que faz o ‘de para’ de entidades e objetos de InBound e OutBound

![image](https://github.com/MichelMoraes/mendix-learning/assets/13774108/a7291d50-e35b-4c85-86d8-e7482f2a8aba)

 

As requisições do front passam pelo Gateway onde é verificado a existência de token de autenticação.
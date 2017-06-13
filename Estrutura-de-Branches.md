# _Branches_ e o mundo mágico do _Sandbox_

## O que é um _branch_?
Ao trabalhar com um time de desenvolvimento em um sistema, é comum termos diversos membros trabalhando em uma mesma funcionalidade ou termos que alterar uma funcionalidade já dada como pronta - arrumar bugs, por exemplo. Para evitar **avacalhar** com algo que já está pronto, podemos criar um _branch_. Um _branch_ serve como uma caixa de areia, criando uma cópia do estado atual do repositório onde se pode alterar sem a preocupação de estragar uma parte importante do sistema. Uma vez que as alterações propostas em um branch estiverem testadas e funcionando, é possível realizar a operação _merge_ com o _branch_ "original", ou seja, inserir as alterações na versão estável da funcionalidade.

## O Sistema de Branches para o nosso projeto

Para devs, testers e demais membros do time, segue algumas explicações sobre o esquema de branches e deste repositório em geral:
* O branch _master_ **nunca** deve ser alterado diretamente. Nele está/estará contido a versão estável do sistema, que ja foi aprovada tanto nos testes unitários como também nos integrados.
* O branch _development_ deve ser o ambiente onde os testers realizarão os testes integrados dos módulos já aprovados no teste unitário. Uma vez que tais módulos também sejam aprovados no teste integrado, os testers poderão realizar um _merge_ desse branch com o _master_.
* Os demais branches do repositório são espaços destinados aos devs (eu ou alguem que queira arrumar/ajudar) para desenvolver os módulos (classes) do sistema. Além disso, aqui serão realizados os testes unitários. Uma vez aprovados, os módulos nesse branch sofrerão _merge_ com _development_, e ficarão disponíveis para o teste integrado.

Basicamente, a hierarquia é a seguinte:

**master <-- development <-- branch1,branch2,etc.**

**That's all folks!**



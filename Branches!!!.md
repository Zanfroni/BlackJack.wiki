Welcome to the BlackJack wiki!

Para devs, testers e demais membros do time, segue algumas explicações sobre o esquema de branches e deste repositório em geral:
* O branch _master_ **nunca** deve ser alterado diretamente. Nele está/estará contido a versão estável do sistema, que ja foi aprovada tanto nos testes unitários como também nos integrados.
* O branch _development_ deve ser o ambiente onde os testers realizarão os testes integrados dos módulos já aprovados no teste unitário. Uma vez que tais módulos também sejam aprovados no teste integrado, os testers poderão realizar um _merge_ desse branch com o _master_.
* Os demais branches do repositório são espaços destinados aos devs (eu ou alguem que queira arrumar/ajudar) para desenvolver os módulos (classes) do sistema. Além disso, aqui serão realizados os testes unitários. Uma vez aprovados, os módulos nesse branch sofrerão _merge_ com _development_, e ficarão disponíveis para o teste integrado.

Basicamente, a hierarquia é a seguinte:

**master <-- development <-- branch1,branch2,etc.**

**That's all folks!**



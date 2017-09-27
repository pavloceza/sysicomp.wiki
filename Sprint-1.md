## Papéis
* Scrum master: José Carlos R.
* Desenvolvedores: Thiego Barros e Paulo Cesar Q.
* Testador: Marcos Hiroshi

## Planing 13/09
**Sprint BackLog**: Correção do banco de dados\*, migrar as funcionalidades "Pesquisar por alunos egressos" e "Visualizar quantidade de alunos".   
**Alterações no planejamento**: O cronograma eladorado foi recusado pelo Product Owner Bruno Gadelha. Ele propôs que o projeto fosse desenvolvido na seguinte ordem: Módulo Aluno \> Docente \> Publicações \> Projeto.  
\***Observações:** _O Product BackLog "Correção do banco de dados" foi removido mas adicionado novamente na reunião da entrega do projeto (Release). Ele foi removido pois, a partir de uma conversa com o PO David Fernandes, foi verificado que esta funcionalidade está fora do escopo do projeto já que atualizar a base de dados é trabalho dos Docentes, usuário do sistema, no momento em que eles realizam a submissão dos CSV de alimentação do banco. E foi adicionado novamente porque é possível encontrar uma outra solução, sem ser a descrita anteriormente_

## Class Meeting 19/09
**O que foi feito até o dia 19/09**?
* Paulo Cezar e Thiego Barros (devs.): Configuração e padronização do layout; Encontrado a solução do impedimento [Sprint 1 #I03] (não foi resolvido ainda, apenas encontrado a solução).
* Marcos Hiroshi (tester): Elaborado os casos de testes referentes a funcionalidade "[Sprint 1 #A01] Pesquisar por alunos egressos"; Configurado o ambiente; Corrigido uma parte do plano de teste.

**O que pretende-se fazer a partir do dia 19/09?**
* Paulo Cezar e Thiego Barros (devs.): Solucionar o impedimento [Sprint 1 #I03]; Desenvolver as funcionalidades "[Sprint 1 #A01] Pesquisar por alunos egressos" e "[Sprint 1 #A02] Visualizar quantidade de alunos".
* Marcos Hiroshi (tester): Elaborar o caso de teste da funcionalidade "[Sprint 1 #A02] Visualizar quantidade de alunos"; Testar as funcionalidades "[Sprint 1 #A01] Pesquisar por alunos egressos" e "[Sprint 1 #A02] Visualizar quantidade de alunos"; Reportar os issues encontrados no git.

**Foi encontrado algum impedimento?**
* Marcos Hiroshi (tester): Trabalhar em paralelo com os desenvolvedores. 

## Class Meeting 21/09
**O que foi feito até o dia 21/09**?
* Paulo Cezar e Thiego Barros (devs.): Solucionaram o impedimento [Sprint 1 #I03]; Implementaram partes das funcionalidades "[Sprint 1 #A01] Pesquisar por alunos egressos" e "[Sprint 1 #A02] Visualizar quantidade de alunos".
* Marcos Hiroshi (tester): Elaborado o caso de teste da funcionalidade "[Sprint 1 #A02] Visualizar quantidade de alunos"; Reportou issues no GitHub; Teste de compatibilidade e integração iniciado; Plano de teste corrigido (teste de desempenho excluído).

**O que pretende-se fazer a partir do dia 21/09?**
* Paulo Cezar e Thiego Barros (devs.): Desenvolver as funcionalidades "[Sprint 1 #A01] Pesquisar por alunos
egressos" e "[Sprint 1 #A02] Visualizar quantidade de alunos".
* Marcos Hiroshi (tester): Testar as funcionalidades "[Sprint 1 #A01] Pesquisar por alunos
egressos" e "[Sprint 1 #A02] Visualizar quantidade de alunos"; Reportar
os issues encontrados no git.

**Foi encontrado algum impedimento?**
* Paulo Cezar e Thiego Barros (devs.): É necessário a autorização do professor David para alterar o banco de dados, esta alteração é necessária para incluir uma nova tabela referente a funcionalidade "Visualizar quantidade de alunos". 

**Observações:** _Os desenvolvedores estão trabalhando em desenvolvimento pareado (Pair-Programming)_

## Release
A **estória 1** foi implementada com sucesso:
[Estória #01] Eu, como usuário, desejo visualizar a quantidade de alunos da graduação dos cursos de SI e CC e a quantidade de alunos de pós-graduação. Peso: 8;

Já a **estória 2**, a partir da conversa com o Gadelha ontem, verificamos que é possível entregar essa estória. Ela não foi entregada conforme explicada no e-mail anterior:
[Estória #02] Eu, como usuário, desejo visualizar as informações consistentes (correção da base de dados). Peso: 8;

A **estória 3** está imparcialmente completa, está acontecendo a listagem dos alunos conforme seu nível de especialização e curso mas a pesquisa não está filtrando os dados, isto está acontecendo devido a um bug do framework Yii2:
[Estória #03] Eu, como usuário, desejo pesquisar os alunos egressos da graduação e pós-graduação (migrar a funcionalidade). Peso: 13.

Algumas atividades foram implementadas e não foram descritas nas estórias (por serem muito básicas) mas são inerentes ao projeto, são elas: padronização do layout, acesso ao home e redirecionamento das páginas segundo o módulo selecionado (aluno, docente, projeto e publicação).

Pontuação atingida: 18 de 29 (estória 1 entregue e estória 2 entregada incompleta). As correções ficarão pro Sprint 2, de acordo com o Plannig do dia 24/09.

Evidências dos testes (apenas a listagem da estória 3 e a quantificação da estória 2):

[Quantifica&ccedil;&atilde;o dos alunos - Matriculados](https://i.imgur.com/gaysrIu.jpg)  
[Quantifica&ccedil;&atilde;o dos alunos - Egressos](https://i.imgur.com/4SlxV2V.jpg)  
[Listagem de alunos](https://i.imgur.com/16Yr4Cy.jpg)

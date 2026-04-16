1- Qual a diferença entre git init e git clone?
 git init cria um repositório Git vazio na pasta atual, começando o controle de versão ali.
 git clone copia um repositório que já existe (tipo do GitHub) pro seu computador, trazendo histórico, commits e branches.

2- O que faz o comando git status?
 Ele mostra como estão os arquivos no momento: o que foi modificado, o que ainda não foi adicionado, o que já está pronto pro commit e se tem arquivos novos.

3- Para que serve o git add antes do git commit?
 O git add serve pra selecionar o que vai entrar no próximo commit. Tipo, você “separa” as alterações que quer salvar naquela versão.
 
4- Qual a diferença entre git pull e git fetch?
 git fetch só baixa as atualizações do remoto, mas não muda seu código automaticamente.
 git pull baixa e já tenta juntar essas mudanças no seu branch atual, então ele pode alterar seus arquivos na hora.

5- O que é um branch e por que ele é usado?
 Branch é uma “linha separada” do projeto. A gente usa pra desenvolver uma feature ou corrigir algo sem mexer direto no principal, e depois junta quando estiver pronto.

6- O que é um Pull Request no GitHub?
 É um pedido pra juntar alterações de um branch em outro. Normalmente serve pra revisar o código, discutir, rodar testes e só depois aprovar e unir.

7- Explique a diferença entre branch de origem e branch de destino em um PR.
 Branch de origem é o branch que tem as mudanças (de onde sai).
 Branch de destino é o branch que vai receber as mudanças (pra onde vai).

8- O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
 Quando for juntar, pode dar conflito de merge, porque o Git não sabe qual versão escolher. Aí alguém precisa resolver manualmente e depois commitar a resolução.

9- Para que serve o arquivo .gitignore?
 Pra avisar o Git quais arquivos/pastas ele não deve versionar, tipo node_modules , arquivos de build, configs locais e coisas que não precisam ir pro repositório.
 
10- Qual é a função do README.md em um projeto?
 É o arquivo que explica o projeto: o que é, como instalar, como rodar, como usar, e às vezes como contribuir. Geralmente é a primeira referência de quem entra no repositório.
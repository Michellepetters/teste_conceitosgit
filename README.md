#meuprojeto

git init
 -Iniciar novo projeto com git

 git add <nome do arquivo>/.
  - Adiciona os arquivos que estão prontos para serem comitados

git commit -m "mensagem commit"
 - Comita os arquivos no histórico/efetiva as alterações realizadas

git log
 - Mostra os últimos commits, log de alterações

git status
 - Mostra o estado das nossas ramificações/ se tem alterações para serem comitadas, etc...

git diff
 -Mostra o que foi alterado
 -O que tem de alteração na nossa ramificação

git merge
 -Mescla ramificações

git branch
 -Mostra a branch atual 

git branch checkout <nome-branch>
 -Muda para esta branch

git checkout -b <nome-branch>
 -Criar uma nova branch, a partir da branch atual que estamos

git remoteadd <nome><url>
 -Add um novo repositório remoto

git push <nome> <nome-da-branch>
 -Mandas nossas alterações locais para o repositório remoto, para cada branch

git pull <nome> <nome-dabranch>
 -Traz as alterações feitas no repositório remoto e joga na nossa máquinba

git fetch
 -Atualiza o nosso histório local de acordo com o histórico salvo no repositório remoto
 -Sincronização do local com o remoto

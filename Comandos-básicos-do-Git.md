# O que é o Git?

Git é um sistema de controle de versão distribuído e um sistema de gerenciamento de código fonte, com ênfase em velocidade. O Git foi inicialmente projetado e desenvolvido por Linus Torvalds para o desenvolvimento do kernel Linux, mas foi adotado por muitos outros projetos.

Cada diretório de trabalho do Git é um repositório com um histórico completo e habilidade total de acompanhamento das revisões, não dependente de acesso a uma rede ou a um servidor central.

## Primeiro passo: criar ou clonar um repositório:

Para um diretório ser considerado um repositório, deverá ser criado o mesmo ou clonado de um repositório remoto. Para o objetivo deste projeto, na grande maioria das vezes será através de clone.

### Clonando um repositório remoto:

Clonando para o diretório com o mesmo nome do repositório:

`git clone https://github.com/LInE-IME-USP/html5-javascript-css-bootstrap.git`

ou para clonar para um diretório de destino específico:

`git clone https://github.com/LInE-IME-USP/html5-javascript-css-bootstrap.git diretórioDeDestino`


### O que é um commit?

Os commits no Git são como _fotos_ dos arquivos que você alterou. Para adicionarmos arquivos a um commit, utilizamos:

`git add caminhoAtéOArquivo`

ou ainda para adicionar todos os arquivos (não recomendado):

`git add .` ou `git add --all`

Após adicionado os arquivos, deve-se efetivar o commit em si com o comando:

`git commit -m "<mensagem de informação sobre a alteração>"`

**Importante:** a mensagem de commit deve explicitamente mostrar o que foi alterado. Isso ajudará os outros pesquisadores a manterem o código posteriormente.

Feito o commit, esta _foto_ está disponível apenas na versão local de seu repositório. Para enviar a um remote (que no nosso caso utilizaremos o github), basta executar:

`git push origin master`

e seu commit será disponibilizado para todos.

## Regras importantes do controle de versão:

TODO
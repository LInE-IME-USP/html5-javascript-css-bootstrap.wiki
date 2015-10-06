## Preparando o Ambiente

Carregue todas as dependências necessárias com o comando `npm install --all`. Talvez seja necessário realizar o comando como administrador. No caso do Ubuntu, apenas acrescente `sudo` no início.


## Gulp

Gulp é um automatizador de tarefas. 

### Funções

`gulp`

Inicializa a aplicação num servidor e abre o browser. A partir desse ponto, qualquer alteração que for feita e salva será automaticamente atualizada no navegador.

`gulp --min`

Adiciona o recurso de minificação automática dos arquivos *.css e *.js

`gulp dir`

Cria os diretórios conforme especificado na estrutura do projeto

`gulp min`

Minifica

`gulp organize`

Transfere os arquivos do diretório raiz da aplicação para as pastas correspondentes com exceção do `index.html`

`gulp angularJS` [**Fase de Testes**]

Trata os arquivos de *.js conforme sua função {*view*, *controller* e *service*}.
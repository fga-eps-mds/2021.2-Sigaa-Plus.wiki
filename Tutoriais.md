
## :twisted_rightwards_arrows: Git 

### :heavy_check_mark:  Instalando e configurando o Git
Com o objetivo de proporcionar estabilidade às versões anteriores, facilitar o trabalho em equipe e ramificar o projeto, utilizamos o **Git**, sistema de controle de versões distribuído, usado principalmente no desenvolvimento de software.
Abaixo segue tópicos relacionados à instalação em diferentes sistemas operacionais e um pequeno tutorial de como utilizá-lo.

### :large_orange_diamond: Linux
Para instalar o Git no Ubunto, ou em outra distribuição baseada em Debian, execute no terminal da sua máquina: <br>

` $ sudo apt-get install git ` <br>

No Fedora, execulte:

`$ sudo yum install git` <br>

Para as demais distribuições do Linux, veja o comando em : <br> http://git-scm.com/download/linux

### :large_orange_diamond: Windows

Primeiro acesse o [site oficial]() para baixar o instalador do git. 

Escolha o sistema operacional que você pretende instalar (no caso o Windows) e baixe o instalador apropriado, de preferência sua última versão.

Após o instalador se baixado, execute-o.

A primeira tela do instalador do GIT apresenta os termos da licença de utilização do GIT. Basta clicar em Next.

A segunda tela é para a seleção do local da instalação, eu mantenho o padrão C:\Program Files\Git, mas sinta-se livre para alterar. Após definir o local da instalação do GIT, clique em Next.

Escolha os componentes de sua preferência e clique em Next.

Feito isso, dê duplo clique no ícone do Git Bash e será aberto um terminal, com o seguinte prompt na linha de comando:

`$`

Esse prompt será o seu terminal! Sempre que falarmos de terminal, estamos falando do Git Bash.

### :large_orange_diamond: Mac

Baixe a [última versão](https://code.google.com/p/git-osx-installer/downloads) do instalador gráfico do Git para Mac OS X .

Agora é só abrir o terminal e se prepara para utilizar o Git!


### :heavy_check_mark: Configurações básicas


* Setar o usuário: `git config –global user.name “seuUserName”`
* Setar o seu email: `git config –global user.email meuemail@gmail.com.br`
* Setar o editor: `git config --global core.editor vim`
* Criar um repositório: `git init`

 
### :heavy_check_mark: Principais comandos
* Verificar status dos arquivos/diretórios: `git status`


* Adicionar arquivo/diretório

  *Adicionar arquivo específico: `git add meu_arquivo.txt`
  *Adicionar um diretório específico: `git add meu-diretório`
  *Adicionar todos os arquivos/diretórios: `git add .`


* Comitar aquivo/diretório

  * Comitar 1 arquivo: `git commit meu_arquivo.txt`
  * Comitar vários arquivos: `git commit meu_arq1.txt meu_arq2.txt`
  * Comitar informando mensagem: `git commit meu_arqui.txt -m “minha mensagem`

* Exibir histórico : `git log`

* Utilizando branchs:

   * O master é  o branch principal do git <br>
   * Criando uma nova branch: `git branch bug-123` <br>
   * Trocando pra uma branch já existente: `git checkout bug-123` <br>
   * Criando um novo branch e trocar: `git checkout -b bug-456`<br>
   * Voltar para a branch principal: `git checkout master` <br>
   * Resolver merge entre os branchs: `git merge bug-123` <br>
   * Para realizar merge, é necessário estar no branch que receberá todas as alterações <br>
   * Listar branches: `git branch` <br>
   * Atualizar as branch do repositório local ,baixar as referências (refs) com nomes ou tags de um ou mais repositórios (caso você tenha outro remote além do origin configurado), junto com os objetos necessários para completá-los. Basicamente ele atualiza as referências locais com relações às remotas, mas não faz o merge com o branch local:  `git fetch`


# :whale: Docker
O projeto utilizou o Docker como ambiente de desenvolvimento do plugin. O Docker é  uma plataforma de software que siimplifica o processo de **construção, execução, execução, gerenciamento e distribuição** de aplicativos.
Ele faz isso **virtualizando o sistema operacional do computador no qual está instalado e sendo executado**

## :heavy_check_mark: Instalando e configurando o Docker

### :large_blue_diamond: Linux 

* Abra o terminal com o atalho Ctrl + Alt + T.
* Baixe as últimas atualizações do sistema: `$ sudo apt update && sudo apt upgrade` 
*  Instale utilizando o repositório do Ubuntu 20.04 : `$ sudo apt install docker.io`
* Inicie o Docker : `$ sudo systemctl start docker `
* Entretanto, garanta que ele seja iniciado após a reinicialização: `$ sudo systemctl enable docker `
* Verifique a versão instalada: `$ docker -v`

### :large_blue_diamond: MacOS

Se você estiver utilizando MacOS, certifique-se de estar utilizando MAC OS X Sierra 10.12 ou superior.

* Baixe o Docker para Mac;
* Dê duplo clique no arquivo DMG, autorize a instalação e informe sua senha de administrador, depois dê um duplo clique em Docker.app para iniciar.
* Execute os seguintes comandos no terminal para verificar se está tudo ok:
`$ docker --version`<br>
`$ docker-compose --version`<br>
`$ docker-machine --version`<br>

### :large_blue_diamond: Windows 

* Verifique se o suporte a virtualização está habilitado em seu computador;
* Seu Windows deve ser 64bits versão 1607 e build: 14393.0;
* Você deve habilitar o recurso do hyper-v;
* Acesse os [site oficial](https://docs.docker.com/desktop/windows/install/) para a instalação do Docker Desktop;


## :heavy_check_mark: Como começar a usar o Docker
*Obs:* Essa parte do tutorial  será baseada em um sistema Ubuntu 18.04.

Como o Docker já foi instalado, tudo o que você precisa agora é usar a imagem de teste para verificar se tudo está funcionando como deveria. Faça isso usando o comando: `sudo docker run hello-world`

Se você quiser procurar por imagens disponíveis, você só precisa usar o seguinte comando: `sudo docker search [search_query]`

Para fazer o download da imagem para o seu computador, use o nome da imagem junto com o comando a seguir: `sudo docker pull [image_name]`

Depois disso, você pode executar a imagem usando o comando pull e a ID da imagem: `sudo docker run -i -t [image]`

# :computer: Node.js
Para o desenvolvimento do plugin, o projeto utilizou a tecnologia Node.js. O tutorial a seguir tem como referência o sistema operacional Ubunto 18.04.<br>
A maneira mais rápida e fácil de instalar o Node.js em um servidor Ubuntu 18.04 é atrvés do repositório oficial.
1. Primeiramente, acesse seu servidor via SSH: `$ ssh usuario@endereço_ip_servidor`
2. Se você está operando de um sistema com Ubuntu, basta abrir um terminal através do atalho ctrl+t, e atualizar o seu sistema com o comando: `sudo apt update`
3. Feito isso, instale o Node.js com o seguinte comando: `$ sudo apt install nodejs`
4. Você também pode instalar o NPM, que é um pacote gerenciador do Node.js: `sudo apt install npm`
5. Finalmente, verifique a versão instalada: `$ nodejs -v`

# :computer: Pupperteer
Para fazer o Scraping, utilizou-se o Pupperteer, que pode ser um control programático remoto para obter o Content Scraping. Para instalá-lo é simples, entretanto é necessário ter o Node.js já instalado na sua máquina. Primeiramente: <br>
1. Abra o repositório local do projeto
2. Dê o seguinte comando: `$ npm install puppeteer`

# :computer: Vue.js
Como framework front-end foi utilizado o framework Vue.js. Para instalá-lo, basta fazer: `$ npm install vue`


## Referências
* [Git](https://git-scm.com/about) 
* [Docker](https://www.hostinger.com.br/tutoriais/install-docker-ubuntu)
* [Node.js](https://www.hostinger.com.br/tutoriais/instalar-node-js-ubuntu)
* [Puppertteer](https://dotlayer.com/how-to-install-and-configure-puppeteer-on-ubuntu-18-04-lts/)
* [Vue.js](https://br.vuejs.org/v2/guide/installation.html)
 



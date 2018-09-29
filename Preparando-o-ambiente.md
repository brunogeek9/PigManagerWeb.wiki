## Como abrir o projeto web no eclipse

- **Clonar o projeto usando o comando:** _git clone **<url do projeto>**_
- **Mudar para branch de desenvolvimento:** _git checkout (nome da branch)_
- **Abrir seu eclipse, clicar em** _File > import_ **, procure por** _Existing Maven Projects_ **e clique em next**
- **Selecione o caminho do projeto que foi clonado e clique em** _Finish_

## Como subir o ambiente em um servidor jboss

- Baixar o jboss eap versão 7.0.0 (zip) e descompacte dentro de algum diretório. [download aqui](https://developers.redhat.com/products/eap/download/)
- Baixar o plugin do jboss no eclipse
<br>- clique em Help > Eclipse Marketplace e busque por jboss, instale o JBoss Tools
<br>- na aba servers, crie um novo servidor
<br>- procure por Red Hat JBoss Middleware e selecione Red Hat JBoss Enterprise Application Pplatform 7.0 e clique em next > next
<br>- na tela de JBoss Runtime, clique em Browse do campo **Home Directory**, selecione o diretório que está o jboss descompactado, clique em Next, adicione o projeto e depois finalize


 
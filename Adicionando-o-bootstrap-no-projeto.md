# Configuração de arquivos scss do bootstrap

Para termos total controle dos arquivos css do bootstrap, precisamos instalar o **nodejs** e o **sass** para compilar esses arquivos quando fizermos alguma alteração.

- Instalação do **nodejs** e **sass**. 
<br>- Para a compilar os arquivos é preciso instalar o **nodejs** na sua máquina. [link para donwload aqui](https://nodejs.org/en/)
<br>- Após instalar o **nodejs** é preciso também instalar o **sass**. [link para instalação aqui](https://sass-lang.com/install)
<br>**OBS: verifique se deu certo a instalação com os comandos " _node --version_ " e " _npm --version_ "**
- Compilando os arquivos sass 
<br>- No diretório do projeto, entre na pasta **arquivos-bootstrap** execute o comando  **" sass --watch node_modules/bootstrap/scss:../src/main/webapp/resources/bootstrap/ "**. Isso significa que o sass irá "assistir" qualquer mudança que acontecer nos arquivos do diretório node_modules/bootstrap/scss, caso haja, o sass coloca os arquivos compilados no diretório /src/main/webapp/resources/bootstrap/ do projeto.
<br>No entanto, isso não nos impede de criar arquivos css para estilizações específicas.





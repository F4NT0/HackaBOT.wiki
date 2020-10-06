[Página Inicial](Home)|[Voltar ao Repo](https://github.com/F4NT0/catchCommit)
|---|---|

# Criando um BOT para o Discord

* Acesse o site [Discord Developers](https://discord.com/developers/applications)
* Faça Login com a sua conta Discord

## Criando uma nova Aplicação

* Depois de Logado, clique no Botão **New Application**

<img src="img/new-app.png">

* Coloque o nome de sua Aplicação e selecione **Create**

<img src="img/name.png">

* Se desejar coloque uma Imagem e uma Descrição em seu BOT

<img src="img/info.png">

* Na Aba **OAuth2** iremos selecionar a opção _bot_ e _Administrator_ para que o Bot possa enviar mensagens e ler mensagens

<img src="img/oauth.png">

* Agora iremos na aba **Bot** e iremos clicar em **Add Bot** no canto direito

<img src="img/bot-screen.png">

* Com essa Ação ele irá criar um Bot com o nome do seu Client, por isso verifique se o nome do BOT já não existe

<img src="img/fantobot.png">

* Dê permissão de Administrador ao seu BOT

<img src="img/bot-admin.png">

* Agora para o nosso programa, você deve copiar o Token do Bot e colar no arquivo **send_discord.py** bem no final na Função `client.run('TOKEN Secreto do BOT')`

<img src="img/bot-token.png">

## Adicionando o BOT em um Canal

* Entre no Site do BOT e vai até a aba **OAuth2** e crie um URL selecionando a opção BOT

<img src="img/url-generator.png">

* Faça Login no Discord em seu Browser e depois cole o Link gerado na aba de procura do seu Browser, que vai aparecer o seguinte

<img src="img/insert-server.png">

* Depois de selecionar o Servidor desejado, ele vai te mostrar uma mensagem dizendo OK:

<img src="img/ok-server.png">

* Agora que tem o BOT vinculado, você deve acessar o Servidor de Copiar o Link do Canal que deseja enviar mensagem, clicando com o botão direito no canal desejado e ir na opção **Copiar Link**

<img src="img/id-channel.png">

* E por fim, no Programa do HackaBot se deve criar um Diretório chamado **info/** e criar um arquivo chamado **auth.txt**, onde devemos colocar o id do código e o token nesse arquivo, que ficará seguro somente em seu computador, porque esse arquivo não vai ser enviado para o Repositório externo, coloque como o seguinte:

```
usuario:
senha:
organizacao:
titulo:
nome:
cor:
canal: <-- Coloque o ID do Canal aqui
token: <-- Coloque o Token Secreto Aqui
```
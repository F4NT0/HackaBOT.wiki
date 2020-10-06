[Página Inicial](Home)|[Voltar ao Repo](https://github.com/F4NT0/catchCommit)
|---|---|

# Como Compilar o Arquivo

* Crie o Arquivo **auth.txt** dentro do Diretório **info/** para poder começar o BOT, com os seguintes dados

```
usuario:
senha:
organizacao:
titulo:
nome:
cor:
canal:
token:
```

* Para o que serve cada coisa:

Dado|Para que Serve|Exemplo
|---|---|---|
`usuario`|Coloque o nome do Usuário|_usuario:F4NT0_
`senha`|Coloque a Senha do Usuário|_senha:12345678_
`organizacao`|Coloque o nome da Organização desejada|_organizacao:fantolanguages_
`titulo`| Este vai ser o Título do Gráfico|_titulo:Gráfico Interessante_
`nome`|Este vai ser o nome do Arquivo gerado em PNG|_nome:Imagem_
`cor`|Este vai ser a Cor do Gráfico, sendo uma Cor Geral, se quiser cores individuais terá que colocar manualmente cada uma|_cor:green_ (nome deve ser em ingles)
`canal`|Aqui se coloca o ID do Canal onde o BOT vai enviar os Dados no Discord|_canal:12345678_
`token`|Aqui se coloca o TOKEN secreto do BOT,onde vai ser usado para confirmar a ação de envio|_token:agyagdu2t82g2d7t_

* Após configurar o Arquivo dentro do Diretorio _info/_ inicie todo o Programa com o seguinte comando no Terminal:

```shell
> python3 send_discord.py
```

* Deve aparecer a Seguinte informação:

<img src="img/commands.png">

# Entendendo o Código
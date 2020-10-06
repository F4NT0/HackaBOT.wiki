[Página Inicial](Home)|[Voltar ao Repo](https://github.com/F4NT0/catchCommit)
|---|---|

# Estrutura dos Arquivos 

Nome do Arquivo|Para que Serve|Necessita de quais Arquivos|Tipo de Arquivo
|---|---|---|---|
`clear.sh`|Limpa todos os Arquivos **.png** e **.txt** criados dentro do Repositório|Nenhum|Shell
`create_graphic.py`|Acessa os Repositórios configurados e cria um Gráfico em PNG dos Commits feitos por cada Repo|Nenhum|Python
`teste_valores_lines.sh`|Clona todos os Repositórios configurados e calcula o número de linhas feitos por cada Repo e salvando em um Arquivo|Nenhum|Shell
`reading_lines.py`|Pega os arquivos configurados criados pelo *teste_valores_lines* e cria um gráfico somente com o valor do numero de linhas de cada repositório|**teste_valores_lines.sh**| Python
`send_discord.py`|Configuração do BOT que Envia para o Canal configurado do Discord os Gráficos criados por *create_graphic.py* e *reading_lines.py* dependendo do comando chamado no Canal Configurado|**create_graphic.py** && **reading_lines.py**|Python 
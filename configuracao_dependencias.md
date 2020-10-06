[Página Inicial](Home)|[Voltar ao Repo](https://github.com/F4NT0/catchCommit)
|---|---|

# Instalação dos Programas do HackaBOT

Todas as APIs Utilizadas usam **Python3** para funcionarem, por isso se deve possui python3 em seu computador

Para instalar as APIS utilizamos o **pip3**, portanto verifique se possui pip3 com **pip3 --version**

1. **Instalando PyGithub - API do Github em Python**
   1. `pip3 install PyGithub` dentro do Repositório desejado
2. **Instalando MatPlotLib - API de Gráficos em Python**
   1. `pip3 install matplotliib` dentro do Repositório desejado
   2. Precisa do programa Numpy para algumas coisas, para baixar use `pip3 install numpy` no Repositório desejado
3. **Instalando o Datetime para pegar o horario atual**
   1. `pip3 install Datetime` dentro do Repositório desejado
4. **Instalando a API do Discord para python**
   1. `pip3 install discord.py` dentro do Repositório desejado
5. **Instalando o utilizador de comandos dentro do Linux**
   1. `pip3 install os` dentro do Repositório desejado

# Configuração dos Programas nos Arquivos em Python

**Chamando a API do Github**

```python
from github import Github
```

**Chamando o Datetime**

```python
from datetime import datetime
```

**Chamando a API do MatPlotLib**
```python
import matplotlib.pyplot as plt # pyplot para construir os gráfiicos
from matplotlib.pyplot import figure # para construir o tamanho da tela
import numpy as np # chamada do Numpy no sistema
```

**Chamando a API do Discord**

```python
import discord
from discord.ext import commands
```

**Chamando comandos do Terminal**

```python
import os
```
TBO-Projeto2: Busca de Padrões em Textos (KMP)
Visão Geral do Programa

O objetivo principal do programa é carregar um arquivo de texto completo (um dicionário) na memória e permitir que o usuário digite uma palavra. Em seguida, o programa varre o texto em busca de todas as ocorrências exatas dessa palavra utilizando o algoritmo KMP. Como resultado, o sistema informa a quantidade de vezes que a palavra apareceu e em quais índices (posições) do texto ela foi encontrada.  

Você pode conferir o repositório original do projeto no GitHub.  
Como Executar Localmente (GCC)

Para rodar este projeto em sua máquina utilizando o GCC (GNU Compiler Collection), utilizaremos o comando g++, que é o compilador padrão para a linguagem C++.

Certifique-se de que o compilador GCC/G++ está devidamente instalado e configurado no PATH do seu sistema operacional.

Clone ou faça o download do repositório para a sua máquina local.  

No mesmo diretório onde o arquivo Main.cpp está localizado, crie uma pasta chamada exatamente Fonte de dados.

Dentro dessa nova pasta Fonte de dados, crie um arquivo de texto plano chamado dicionario.txt.

Insira em dicionario.txt o texto no qual você deseja realizar as buscas e salve o arquivo.

Abra o terminal de comando de sua preferência e navegue até a pasta raiz do projeto (onde encontra-se o Main.cpp).

Compile o código executando o seguinte comando:
g++ Main.cpp -o buscaKMP

Após a compilação gerar o arquivo executável com sucesso, rode o programa com o comando ./buscaKMP (em ambientes Linux/macOS) ou simplesmente buscaKMP.exe (no Windows).
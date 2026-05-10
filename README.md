# Armazenamento_python_csv
Como usar biblioteca Pandas para leitura de arquivos csv, como transformá-los em DataFrame e como concatenar varios arquivos num mesmo dataframe.

📊 Consolidação de Vendas Trimestrais com Pandas
Este projeto consiste em um script Python que automatiza o processo de leitura, tratamento e união de relatórios de vendas mensais. O objetivo principal é consolidar dados de arquivos CSV distintos em um único relatório trimestral.

🚀 Funcionalidades
O script realiza as seguintes operações:

Leitura de Dados: Importa arquivos .csv referentes aos meses de janeiro, fevereiro e março utilizando a biblioteca Pandas.

Criação de DataFrames: Estrutura os dados brutos em DataFrames para facilitar a manipulação.

Concatenação: Une as tabelas mensais em um único conjunto de dados, preservando a integridade dos índices com ignore_index=True.

Exportação: Gera um novo arquivo CSV consolidado chamado Trimestre.csv.

🧠 Conceitos e Métodos Utilizados
O projeto aplica fundamentos essenciais de Ciência de Dados:

Pandas (pd): Biblioteca principal para análise de dados.

pd.read_csv(): Função para carregar dados externos.

pd.DataFrame(): Estruturação de dados em formato de tabela (linhas e colunas).

pd.concat(): Método para empilhar diferentes tabelas em uma só.

to_csv(): Exportação do resultado final para o armazenamento local.

🛠️ Tecnologias
Python 3

Pandas

Google Colab (Ambiente de execução utilizado)

📂 Estrutura de Arquivos
Para que o código funcione corretamente, os seguintes arquivos devem estar presentes no diretório /content/:

vendas_janeiro.csv

vendas_fevereiro.csv

vendas_marco.csv

📈 Resultado Esperado
Ao final da execução, o console exibirá as tabelas individuais e a tabela consolidada. Além disso, um arquivo Trimestre.csv será criado, contendo todos os registros dos três primeiros meses do ano de forma unificada.

Este projeto demonstra a aplicação de automação para tarefas de escritório e análise de dados.

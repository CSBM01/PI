Sistema de Certificados de Calibração — Schulz S.A.

Sistema desenvolvido em Python para automatizar a importação, validação e emissão de certificados de calibração a partir de arquivos CSV.

Funcionalidades
Cadastro e identificação de técnicos e equipamentos.
Importação de medições via CSV.
Armazenamento de dados em SQLite.
Validação automática de parâmetros conforme tolerâncias.
Geração de certificados de calibração no terminal.
Tecnologias
Python 3
SQLite
CSV
PyInstaller
Estrutura do projeto
text
projeto_certificados/
├── classes.py
├── gerador_certificado.py
├── banco.sql
├── dados/
│   └── medicoes.csv
└── database/
    └── banco.db


O banco de dados é criado automaticamente na primeira execução.

Como executar

Execute o programa:

bash
python gerador_certificado.py


Informe o caminho do arquivo CSV quando solicitado.

Gerar executável

Instale o PyInstaller:

bash
pip install pyinstaller


Execute o comando de build:

bash
pyinstaller --onefile --name "Calibracao_Schulz" gerador_certificado.py


O executável será gerado na pasta dist/.

Formato do CSV

O arquivo deve conter os seguintes cabeçalhos:

matricula, nome_tecnico, setor, codigo_tag, descricao, fabricante, data_calibracao, parametro, valor_nominal, tolerancia, valor_obtido.

Validação

Cada parâmetro é aprovado quando a diferença entre o valor nominal e o obtido está dentro da tolerância permitida.

A medição final somente será APROVADA quando todos os parâmetros forem aprovados.

Observação

O sistema utiliza interface via terminal e requer um ambiente compatível com o sistema operacional de destino para a geração do executável.

Schulz S.A. — Sistema de Certificados de Calibração
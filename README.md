# Sistema de Gerenciamento de Produtos (CLI)

Aplicação desenvolvida em **Python** para gerenciamento de produtos através de um **menu interativo no terminal (CLI)**. O sistema permite realizar operações básicas de cadastro e manutenção de produtos utilizando armazenamento em arquivo `.txt`.

## 📌 Funcionalidades

O sistema oferece as seguintes operações:

* 🔎 **Pesquisa por Produto** – Permite localizar produtos cadastrados.
* 📋 **Listar Todos os Produtos** – Exibe todos os registros armazenados.
* ➕ **Incluir Novo Produto** – Adiciona novos produtos ao sistema.
* ✏️ **Alterar Produto** – Permite modificar informações de um produto existente.
* 🗑 **Excluir Produto** – Remove um produto da base de dados.
* 🚪 **Sair do Sistema** – Encerra a aplicação.

## 🧱 Estrutura do Projeto

O projeto é organizado de forma modular:

```
.
├── app.py         # Arquivo principal que executa o sistema
├── funcoes.py     # Módulo contendo as funções de manipulação de dados
└── dados.txt      # Arquivo utilizado para armazenamento dos produtos
```

* **app.py**: Responsável pelo menu principal e fluxo da aplicação.
* **funcoes.py**: Contém as funções responsáveis pelas operações CRUD.
* **dados.txt**: Arquivo utilizado para persistência dos dados.

## ⚙️ Tecnologias Utilizadas

* **Python 3**
* Manipulação de arquivos `.txt`
* Execução via **terminal/linha de comando**
* Uso de **cores ANSI** para melhorar a visualização no terminal

## ▶️ Como Executar o Projeto

1. Clone o repositório:

```bash
git clone https://github.com/kaykycomk/Controle-de-Estoque.git
```

2. Acesse a pasta do projeto:

```bash
cd Controle-de-Estoque
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Execute o programa:

```bash
python app.py
```

## 💡 Características do Projeto

* Interface simples baseada em **menu no terminal**
* Estrutura modular para facilitar manutenção
* Persistência de dados sem necessidade de banco de dados
* Código organizado e de fácil entendimento

## 📚 Objetivo do Projeto

Este projeto foi desenvolvido com o objetivo de **praticar conceitos fundamentais de programação em Python**, incluindo:

* Estrutura de programas
* Modularização de código
* Manipulação de arquivos
* Estruturas condicionais e loops
* Interação com o usuário via terminal

## 👨‍💻 Autor

Desenvolvido para fins de estudo e prática em programação Python.

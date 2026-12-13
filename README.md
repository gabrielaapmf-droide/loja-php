# Sistema de Cadastro e Listagem de Produtos (Loja)

Aplicação web desenvolvida em **PHP** e **MySQL** para gerenciamento de produtos, permitindo cadastrar itens com nome, descrição, valor e imagem, além de visualizar todos os produtos registrados.

## Funcionalidades
- Cadastro de produtos com upload de imagem
- Armazenamento relacional em MySQL (`loja_db`) com tabelas `produtos` e `imagens`
- Listagem e exibição de produtos cadastrados
- Interface estilizada com CSS puro

## Tecnologias Utilizadas
- **Back-end:** PHP
- **Banco de Dados:** MySQL / MariaDB
- **Front-end:** HTML5 e CSS3
- **Ambiente Local:** XAMPP (Apache + MySQL)

## Como executar localmente
1. Copie a pasta do projeto (`loja`) para o diretório `htdocs` do XAMPP (ex.: `C:\xampp\htdocs\loja`).
2. Inicie os serviços **Apache** e **MySQL** no painel de controle do XAMPP.
3. Acesse `http://localhost/phpmyadmin` e importe o arquivo `sql/loja.sql` (ele cria automaticamente o banco `loja_db` e as tabelas).
4. Abra o navegador e acesse `http://localhost/loja/`.

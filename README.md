# Catálogo de Produtos em PHP

## Descrição

Este projeto foi desenvolvido como atividade prática da disciplina de PHP.

O sistema permite cadastrar produtos, armazenar as informações em um arquivo JSON e visualizar os produtos cadastrados.

---

## Funcionalidades

- Listar produtos cadastrados
- Cadastrar novos produtos
- Visualizar detalhes de um produto
- Armazenar dados em um arquivo JSON
- Validar os campos do formulário

---

## Tecnologias utilizadas

- PHP
- HTML5
- CSS3
- JSON

---

## Estrutura do projeto

```text
PROJETO_H_PHP - COPIA/
│── index.php
│── new_post.php
│── save_post.php
│── post.php
│── posts.json
│── style.css
└── README.md
```

---

## Como executar

1. Copie a pasta **PROJETO_H_PHP - COPIA** para o diretório `htdocs` do XAMPP.
2. Inicie o Apache no XAMPP.
3. Abra o navegador e acesse:

```
http://localhost/PROJETO_H_PHP%20-%20COPIA/
```

> **Observação:** como a pasta possui espaços e um hífen, a URL utiliza `%20` para representar os espaços.

---

## Estrutura dos dados

Os produtos são armazenados no arquivo `posts.json`.

Cada produto possui:

- ID
- Título
- Descrição
- Preço
- Categoria
- Data de cadastro

---

## Autor

Henrique Torres

Projeto desenvolvido para fins acadêmicos na disciplina de PHP.
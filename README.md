<div align="center">

<img src=".github/readme/banner.svg" alt="APS POO: carrinho de compras em Java" width="100%">

<br>

<p>Carrinho de compras no terminal, feito em grupo para a disciplina de <b>Programação Orientada a Objetos</b>.</p>

<img src="https://img.shields.io/badge/Java-21-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=openjdk&logoColor=f89820" alt="Java 21">
<img src="https://img.shields.io/badge/Maven-1a1a1c?style=for-the-badge&logo=apachemaven&logoColor=f89820" alt="Maven">
<img src="https://img.shields.io/badge/POO-1a1a1c?style=for-the-badge" alt="POO">

<br>

<sub>

**[Sobre](#-sobre)** &nbsp;·&nbsp; **[Como funciona](#-como-funciona)** &nbsp;·&nbsp; **[Classes](#-classes)** &nbsp;·&nbsp; **[Rodando localmente](#-rodando-localmente)** &nbsp;·&nbsp; **[Estrutura](#-estrutura)** &nbsp;·&nbsp; **[O que o grupo praticou](#-o-que-o-grupo-praticou)**

</sub>

</div>

<br>

## ◆ Sobre

Atividade avaliativa da disciplina de **Programação Orientada a Objetos**, feita **em grupo** durante a graduação em Análise e Desenvolvimento de Sistemas. É um **carrinho de compras no terminal**: dá para adicionar e remover produtos, listar o que está no carrinho e calcular o total.

## ◆ Como funciona

```text
Escolha uma opção:
1. Adicionar produto ao carrinho
2. Remover produto do carrinho
3. Listar produtos no carrinho
4. Calcular total do carrinho
5. Sair
```

## ◆ Classes

| Classe | Papel | Conceito de POO |
| --- | --- | --- |
| `Produto` | Guarda nome, quantidade e valor unitário | **Encapsulamento:** atributos privados com `get` e `set` |
| `CarrinhoDeCompras` | Mantém a lista de produtos e calcula o total | **Composição:** um carrinho tem vários produtos |
| `Main` | Menu de console que conversa com o usuário | Uso dos objetos acima |

## ◆ Rodando localmente

Requer **Java 21** e **Maven**.

```bash
mvn compile
mvn exec:java
```

Ou abra o projeto em uma IDE (NetBeans, IntelliJ ou VS Code) e execute a classe `Main`.

## ◆ Estrutura

```text
├── pom.xml
└── src/main/java/com/mycompany/aps/poo/
    ├── Main.java
    ├── Produto.java
    └── CarrinhoDeCompras.java
```

## ◆ O que o grupo praticou

- Aplicar POO em um sistema que funciona de ponta a ponta
- Dividir tarefas e integrar o código de várias pessoas
- Versionar o projeto com Git e GitHub


<sub>Projeto acadêmico feito em grupo.</sub>

<br>

---

<div align="center">

<sub>Feito por <a href="https://github.com/gabrielnovaesdev"><b>Gabriel Novaes</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/gabrielnovaesdev">LinkedIn</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/gb__novaes/">Instagram</a> &nbsp;·&nbsp; <a href="https://gabrielnovaesdev.vercel.app/">Portfólio</a></sub>

</div>

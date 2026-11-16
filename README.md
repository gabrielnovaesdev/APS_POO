<div align="center">

<img src=".github/assets/banner.svg" alt="APS_POO: carrinho de compras em Java, Programação Orientada a Objetos" width="100%">

<br>

<img src="https://img.shields.io/badge/Java-21-f89820?style=for-the-badge&logo=openjdk&logoColor=white&labelColor=101820" alt="Java 21">
<img src="https://img.shields.io/badge/Maven-build-5382a1?style=for-the-badge&logo=apachemaven&logoColor=white&labelColor=101820" alt="Maven">
<img src="https://img.shields.io/badge/POO-acad%C3%AAmico-c5d3df?style=for-the-badge&labelColor=101820" alt="Projeto acadêmico de POO">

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

## ◆ Rodando

Requer **Java 21** e **Maven**.

```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.mycompany.aps.poo.Main"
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

<br>

<div align="center"><sub>Projeto acadêmico em grupo</sub></div>

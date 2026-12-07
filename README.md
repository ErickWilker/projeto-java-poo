# Projeto Java — Programação Orientada a Objetos

Projeto em **Java** que aplica os pilares da Programação Orientada a Objetos (POO) em um exemplo de fábrica de automóveis, desenvolvido no NetBeans durante a graduação em Análise e Desenvolvimento de Sistemas.

## O que faz

Modela veículos com classes relacionadas por herança:

- `Automovel` — classe base, com os atributos e comportamentos comuns
- `Carro` — especialização de `Automovel`
- `Moto` — especialização de `Automovel`
- `Main` — ponto de entrada: cria os objetos e demonstra o uso das classes

## Conceitos aplicados

- **Herança** — `Carro` e `Moto` herdam de `Automovel`
- **Encapsulamento** — atributos protegidos, acessados por métodos
- **Classes e objetos** — modelagem de um domínio simples (veículos)
- **Polimorfismo** — comportamentos comuns tratados pela classe base

## Tecnologias

- Java
- NetBeans (projeto com `build.xml`, inclui o executável `FabricaAuto.jar`)

## Como rodar

**Pelo NetBeans:** abra a pasta do projeto no NetBeans e execute (`F6`).

**Pelo terminal, usando o .jar incluído:**

```bash
git clone https://github.com/ErickWilker/projeto-java-poo.git
cd projeto-java-poo
java -jar FabricaAuto.jar
```

**Ou compilando os fontes:**

```bash
javac Main.java Automovel.java Carro.java Moto.java
java Main
```

## Estrutura

```
projeto-java-poo/
├── Main.java        # Classe principal (demonstração)
├── Automovel.java   # Classe base
├── Carro.java       # Subclasse de Automovel
├── Moto.java        # Subclasse de Automovel
├── FabricaAuto.jar  # Executável gerado pelo NetBeans
└── build.xml        # Arquivo de build do NetBeans (Ant)
```

## Próximos passos

- Adicionar uma classe `Fabrica` que produz os veículos
- Testes unitários com JUnit
- Versão com Maven

---

Desenvolvido por **Erick Wilker** como projeto de estudos de Java e POO na graduação em ADS.

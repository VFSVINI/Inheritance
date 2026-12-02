# Inheritance: herança, interfaces e polimorfismo em Java

Exercício de **orientação a objetos em Java** sobre um domínio de empresa: uma **pessoa** que pode ser **funcionário** ou **gestor**. Cada um se apresenta, fala e é pago de um jeito próprio. O projeto reúne em poucas classes quatro pilares da POO: **herança**, **classe abstrata**, **interface** e **polimorfismo**, além de **encapsulamento** e **sobrecarga de métodos**.

Projeto Maven em **Java 21**.

---

## O modelo

```mermaid
classDiagram
    class Pessoa {
        <<abstract>>
        -String nome
        -char sexo
        -int idade
        +apresentar()
        +falar()*
    }
    class Pagamento {
        <<interface>>
        +pagar()
    }
    class Funcionario {
        cpf
        salario
        cargo
        +apresentar()
        +falar()
        +pagar()
        +almocar(...)
    }
    class Gestor {
        +falar()
        +pagar()
    }
    Pessoa <|-- Funcionario
    Pessoa <|-- Gestor
    Pagamento <|.. Funcionario
    Pagamento <|.. Gestor
```

## Estrutura

```
src/main/java/POO/
├── Pessoa.java       # classe abstrata base
├── Pagamento.java    # interface com pagar()
├── Funcionario.java  # extends Pessoa implements Pagamento
├── Gestor.java       # extends Pessoa implements Pagamento
└── Main.java         # cria um Funcionario e o apresenta
```

## Os pilares na prática

### Classe abstrata (`Pessoa`)

```java
public abstract class Pessoa {
    private String nome;
    private char sexo;
    private int idade;

    public abstract void falar();
}
```

`Pessoa` guarda o que toda pessoa tem e **não pode ser instanciada**. O método `falar()` é **abstrato**: não tem corpo e obriga cada subclasse a definir o seu.

### Encapsulamento

Os campos são `private` e o acesso é feito por `getNome()`, `setNome(...)` e equivalentes. Há dois construtores: um vazio, que inicializa valores padrão, e um completo. Isso é **sobrecarga de construtores**.

### Interface (`Pagamento`)

```java
public interface Pagamento {
    public void pagar();
}
```

Um **contrato** de comportamento. Quem for pago implementa `Pagamento`, independentemente de onde esteja na hierarquia. Cada um paga do seu jeito:

| Classe | `pagar()` | `falar()` |
|---|---|---|
| `Funcionario` | "Pagamento Via Pix" | ainda sem comportamento |
| `Gestor` | "Pagar Em Cédulas" | "Falar Com Lideranças" |

### Sobrescrita (`@Override`)

```java
@Override
public void apresentar() {
    super.apresentar();       // reaproveita o que Pessoa já imprime
    System.out.println(cpf);
    System.out.println(salario);
    System.out.println(cargo);
}
```

`Funcionario` reaproveita o `apresentar()` da superclasse com `super` e acrescenta CPF, salário e cargo.

### Sobrecarga (`Funcionario.almocar`)

O método `almocar` existe em **seis versões** com parâmetros diferentes (nenhum, `int`, `String`, `String` e `int`, e duas combinações de três parâmetros). Mesmo nome, assinaturas distintas: o compilador escolhe pela lista de argumentos. Ainda sem corpo, é uma demonstração da regra de sobrecarga.

### Polimorfismo

Como `Funcionario` e `Gestor` são `Pessoa` **e** `Pagamento`, qualquer código que receba uma `Pessoa` (ou um `Pagamento`) funciona com os dois sem saber qual é, e cada um responde com o seu comportamento. É o benefício central da herança com interface.

## O que o `Main` faz

Cria um `Funcionario`, preenche nome, idade, sexo, CPF, cargo e salário pelos métodos de acesso e chama `apresentar()`.

## Como rodar

**Pré-requisitos:** JDK 21 e Maven.

```bash
mvn -q compile
java -cp target/classes POO.Main
```

Ou execute `POO.Main` pelo IntelliJ IDEA.

## Pontos de atenção e próximos passos

- **Salário digitado com ponto.** No `Main`, `setSalario(25.000)` em Java é o número **25,0** (o ponto é separador decimal). Para vinte e cinco mil, o literal é `25000.0` ou `25_000.0`.
- **Dados de exemplo.** O `Main` usa um CPF no formato real como exemplo. Em repositórios públicos, o ideal é usar um valor claramente fictício, como `000.000.000-00`.
- Fazer o `Gestor` aparecer no `Main`, para comparar o comportamento dos dois tipos no mesmo trecho (o polimorfismo).
- Montar uma `ArrayList<Pessoa>` com funcionários e gestores e percorrê-la chamando `falar()` e `pagar()`: é aí que o polimorfismo fica visível.
- Dar corpo ao `falar()` de `Funcionario` e ao `almocar`.
- A mesma ideia em outro domínio está em [OnePiece](https://github.com/VFSVINI/OnePiece), e os mesmos nomes (`Pessoa`, `Funcionario`, `Gestor`) aparecem na camada de modelo do esqueleto [mvcarchitecture](https://github.com/VFSVINI/mvcarchitecture).

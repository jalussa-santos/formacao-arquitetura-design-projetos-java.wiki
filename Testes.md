# Aprendizados relacionados ao [projeto de Boas práticas de código](https://github.com/users/jalussa-santos/projects/3)

## Testes

#### Testes Automatizados

* Garantem que a aplicação atende aos requisitos de negócio e ajudam a manter a qualidade da aplicação. Facilitam a manutenção do software, pois em qualquer alteração da aplicação os testes automatizados são executados trazendo um feedback rápido caso algum impacto seja detectado.


### Junit

* Biblioteca gratuita e de código aberto para a escrita de testes automatizados em linguagem Java e foi criada em 1995 por Kent Beck e Erich Gamma. A função principal é simplificar a escrita de testes de unidade (ou testes unitários), que são a categoria mais simples dos testes automatizados. 

* O método de teste será executado pelo JUnit inserindo a anotação `@Test` antes dele e a classe `Assertions` possui vários métodos estáticos para fazer assertivas, ou seja, verificações se o código que escrevemos funciona corretamente. 

* As IDEs possuem plugins de integração com o JUnit, facilitando a análise dos resultados dos testes executados. A biblioteca também pode ser importada pelo configuração do plugin em um gerenciador de dependências ex.: Maven ou gradle

#### Assertions:

* AssertThrows

1. A `IllegalARgumentException` é uma exception do próprio Java para casos em que há um parâmetro inválido e possibilita acrescentar uma mensagem ao erro. Para testar se a exception é a esperada, o Junit possui o método `assertThrows`. Com ela é possível verificar se um determinado método chamado "lança" (throws) uma exception. Para utilizar o `assertThrows`, antes de escrever um método, precisamos dizer a classe da exception que estamos esperando (IllegalArgumentException). Após fornecer essa informação, acrescentamos uma vírgula e passamos uma função lambda do Java 8 para informar o segundo parâmetro que retorna a exception. o JUnit vai verificar se essa exception (IllegalArgumentException) aconteceu durante a chamada do método.

* AssertEquals

2. Para capturar a exception ou verificar variáveis na exception, se faz uso do `try/catch` para orientar o JUnit a tentar chamar a linha do método que retorna a exception. Se obtivermos uma exception, entraremos no catch conforme o esperado e podemos capturá-la com o `assertEquals`. O `assertEquals` verifica se a exception está vindo com a mensagem esperada, mas ele também pode ser usado para verificar outros tipos de dados, não somente string.

* Fail

3. Para forçar uma falha, utilizamos o método `fail` e podemos escrever uma mensagem qualquer que será exibida no console em caso de falha. Se, por algum motivo, não lançarmos a exception esperada, podemos forçar uma falha com mensagem personalizada.

#### Recursos `@BeforeEach`, `@AfterEach`, `@BeforeAll` e `@AfterAll`

* Servem para auxiliar a escrita dos testes e deixar o código mais simples. O @BeforeAlle o @AfterAll podem ser úteis, por exemplo, quando queremos criar um arquivo no início dos testes e fechá-lo só no fim. Já o @BeforeEach e o @AfterEach podem servir para inicializar uma conexão e fechá-la dentro de cada um dos métodos.

1. BeforeEach: Recurso para chamar um método específico antes de cada método de teste.
2. AfterEach: Serve para fazer alguma ação após cada método ser chamado.
3. BeforeAll/AfterAll: É um método estático e serve para fazer alguma ação, uma única vez, antes (Before) e depois(After) de executar todos os testes.


#### TDD: Test-Driven Development - Desenvolvimento Guiado pelo Teste

* É a abordagem onde os testes guiam todo o desenvolvimento, ou seja, começamos a escrever o teste automatizado para depois implementar o código. O teste é como se fosse um rascunho, por meio do qual identificamos que classe vamos criar, o seu nome, quais métodos usaremos, quais serão os parâmetros e o retorno desejado. Então, à medida que o teste é escrito, também implementamos o código que alcança o resultado desejado. No TDD, escrevemos o teste, implementamos o mínimo necessário para ele funcionar corretamente num determinado cenário e passamos por uma terceira etapa que é a refatoração (ou refactoring), prática usada para melhorar um código existente.

* Vantagens do TDD: 

1. Código já sai "testado".  Na abordagem tradicional (implementação primeiro e depois teste), o fato de deixarmos o teste por último faz com que muitas pessoas pulem essa etapa. Especialmente se estamos trabalhando com uma funcionalidade muito complexa. No TDD, isso não acontece porque a escrita do teste é a primeira etapa do processo.

2. Evita testes "viciados" na implementação, ou seja, quando escrevemos o teste pensando na implementação. Essa é uma prática que devemos evitar porque o teste tem que ser voltado para garantir um determinado comportamento, independentemente de como vai ser feita a sua implementação.

3. Refatoração faz parte do processo, permitindo melhorias no código de maneira contínua. Às vezes, na correria, não testamos nem refatoramos nossos códigos. A longo prazo, isso é uma vantagem porque significa que temos um código com uma boa cobertura de testes e de boa qualidade.

4. Ajuda a manter o foco. Às vezes, estamos pensando em milhões de coisas em simultâneo, enquanto escrevemos um código. Isso pode levar à criação de estruturas desnecessárias e ao erro. No TDD, implementamos um cenário de cada vez, mantendo o foco nele até o fim do ciclo.

5. Tendência a escrever um código mais simples, tanto para o teste quando para a implementação. Esse não é um benefício automático, mas tende a acontecer naturalmente conforme adquirimos experiência. Isso porque, ao começar pelo teste, queremos que ele seja o mais simples possível para podermos partir logo para a implementação.

* Quando utilizar TDD? No geral, vamos perceber melhores resultados quando usamos o TDD para implementar funcionalidades complexas, cuja estrutura ainda não está totalmente clara desde o começo. Nesses casos, o TDD é de grande ajuda porque funciona como um rascunho. Porém, ao trabalhar com códigos mais simples, sem muitos problemas de design, talvez não valha a pena usar o TDD porque não vamos sentir tanto os seus benefícios.

#### Teste de método privado

* Em alguns momentos será necessário cria métodos privados, mas esses métodos, como boa prática, não devem ser testados. Por serem privados, eles são métodos utilitários da classe, ou seja, usados internamente por ela. Logo testando o método público que utiliza o método privado, automaticamente o privado estará na cobertura de testes

### Selenium

* O Selenium, nascido em 2004, é uma biblioteca gratuita e opensource para testes end-to-end, interface do usuário e aceitação. O Selenium WebDriver, que nasceu por volta de 2007 e é focado em escrever testes utilizando linguagem de programação, como Java ou Python. O script escrito nessas linguagens pode ser integrado ao Selenium, responsável pela abstração do protocolo de comunicação com o browser, como por exemplo: clicar em um botão e preencher um formulário, suportando diversos browsers (Chrome, Firefox, Opera, etc). Além disso, a API que ele fornece é bem simples de ser utilizada, facilitando o desenvolvimento desses testes.

* Uma curiosidade: o nome "Selenium" é derivado de um elemento da tabela periódica, e justamente por isso o seu símbolo é o "Se". O time responsável pelo Selenium também foi responsável por uma ferramenta de testes anterior, o Mercúrio, e o Selênio ajuda no combate de envenenamentos por mercúrio.

### Selenium Webdriver


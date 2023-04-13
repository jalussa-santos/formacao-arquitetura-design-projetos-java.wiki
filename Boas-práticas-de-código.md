# Aprendizados relacionados ao [projeto de Boas práticas de código](https://github.com/users/jalussa-santos/projects/1)

## Padrão Tell, don't ask e Fail Fast

#### Padrão Tell, don't ask

*  O "Tell, Don't Ask" é um dos inúmeros princípios para deixar nosso código mais próximo do que a Orientação a Objetos sugere, e é muito simples de implementar.
* Utilizado para realizar uma ação no objeto (ex.: alteração de status), mandando o próprio objeto realizar a ação e não perguntando para o objeto se uma classe externa pode ou não pode fazer a ação. A responsabilidade fica para o próprio objeto

#### Fail Fast

*  Uma mentalidade de falha rápida é uma mentalidade em que indivíduos ou organizações identificam falhas rapidamente, em vez de permitir que elas persistam ou sejam descobertas posteriormente em um processo de desenvolvimento. Ao falhar rapidamente, os desenvolvedores aprendem o que não funcionará e podem passar rapidamente para uma abordagem melhor.
* O caso de erro é feito antes para falhar o quanto antes ao ocorrer erro

## Orientação a objetos

##### Coesão

*  Coesão é quando você tem uma harmonia entre elementos. A união harmônica seria as coisas que tem dentro de uma classe. Os atributos e os métodos devem estar em harmonia, devem estar unidos e devem representar coisas em comum. Cada classe deve ser responsável por apenas uma coisa, e deve executar esta tarefa muito bem. Em resumo, uma classe coesa faz bem uma única coisa e classes coesas não devem ter várias responsabilidades.

##### Encapsulamento

*  Encapsulamento é proteger, blindar uma classe contra influências externas, contra manipulações externas que podem prejudicar a consistência das informações. Ao encapsular o acesso a determinados dados, liberando acesso apenas ao necessário, os objetos da nossa classe se tornam mais fáceis de serem utilizados. Em resumo, o encapsulamento torna o uso das nossas classes mais fácil e intuitivo, Getters e setters não são formas eficientes de aplicar encapsulamento e é interessante fornecer acesso apenas ao que é necessário em nossas classes.

##### Acoplamento

*  Acoplamento é a ação de você acoplar, você fazer um agrupamento aos pares. O acoplamento forte gera uma fragilidade muito grande no código da aplicação, porque qualquer mudança em um ponto pode gerar impactos em muitos outros pontos. Não dá para não ter acoplamento, seguindo a orientação a objetos, a ideia é que tenhamos várias classes no nosso projeto. Algumas classes precisarão de outras, para que não tenham muitas responsabilidades. O problema é quando a  classe está conhecendo detalhes demais da outra classe e isso causa uma dependência muito forte e qualquer mudança que você faça na classe B provavelmente vai gerar um impacto na classe A e todas as outras classes que fazem a utilização dessa classe B.

## SOLID 

#### Melhorando a coesão

##### Refatoração - Extrair Classe

*  Refatorações servem para melhorar o design do código, e não o funcionamento do sistema. Uma refatoração não deve influenciar em nada no funcionamento.

##### Princípio de Responsabilidade Única (SRP)

* O primeiro princípio do SOLID é a letra S que significa Single Responsibility Principle, o princípio da responsabilidade única. Ele está diretamente relacionado com a coesão. A definição mais formal do princípio de responsabilidade única é: Uma classe (ou módulo, função, etc) deve ter um e apenas um motivo para muda, ela tem que mudar sempre que for algo relacionado com ela, relacionado aos comportamentos que de fato são de sua responsabilidade. Quando aplicado esse princípio da responsabilidade única, o foco é manter uma alta coesão no código, deixando as classes pequenas, enxutas e deixá-las com bastante coesão para que assim elas tenham realmente um único motivo para mudar. Então sempre que for necessário fazer uma alteração no projeto, a mexida será em um único ponto do sistema.

#### Reduzindo o acoplamento

##### Princípio Aberto/Fechado (OCP)

* O segundo princípio do SOLID é a letra O que significa Open Closed, princípio do aberto fechado. Ele permite deixar a classe mais extensível extraindo validações utilizando interface e polimorfismo, é possível adicionar novas características, novos comportamentos sem ter que ficar alterando o código daquela classe. Então a ideia do princípio aberto fechado é que entidades de software, entidades entendam como classes, módulos, funções ou coisas do gênero, elas deveriam estar sempre abertas para a extensão para você adicionar coisas novas, novos comportamentos, porém fechadas para modificação, pois quanto menos mexer, modificar uma classe, melhor, porque mais estável ela vai ficar, diminuí o risco de introduzir bugs no software.

* Exemplo: Classe ReajusteService

#### Resolvendo herança indesejada

##### Princípio de substituição de Liskov (LSP)

* O terceiro princípio do SOLID é a letra L do SOLID que significa Liskov Substitution Principle,  princípio da substituição de Liskov, onde os objetos de uma superclasse devem ser substituíveis por objetos de suas subclasses sem quebrar a aplicação. Todas as classes filhas devem ter o mesmo comportamento que a classe pai, caso não tenham, está sendo aplicado Herança de maneira indesejada e fazendo uma abstração errada. Quando usamos herança de maneira errada, acabamos tendo um comportamento inesperado, algo que é parecido com o outro, a classe era parecida com a outra e usamos herança para reaproveitar e aí geramos um efeito colateral que nem recebeu. Nós usamos a herança de maneira errada só para reaproveitar alguns atributos e métodos, e acabamos tendo comportamentos inesperados, tendo funções que não deveriam receber aquele tipo de objeto ferindo o princípio de Liskov. Joshua Bloch, recomenda no livro "Effective Java" (Java Efetivo), favorecer e priorizar a composição porque às vezes a herança vai gerar um efeito colateral.

#### Trabalhando com abstrações

##### Princípio da Segregação de Interface (ISP)

* O quarto princípio do SOLID é a letra I do SOLID que significa Interface Segregation Principle, princípio da segregação de interface. Uma classe não deve ser obrigada a implementar um método de determinada interface, se ele não será útil. Para isso, uma interface deverá ser extraída apenas com os métodos necessários.

* A classe "Anuenio" que implementava "Reajuste" não possuía a regra de imposto de renda que era válida apenas para a classe "Promocao", para solução a foi criada a interface "ReajusteTributavel" estendendo "Reajuste" e removido o método "valorImpostoDeRenda" da classe "Reajuste" para a classe "ReajusteTributavel" e "Promocao" passou a implementar a regra do imposto, tirando a responsabilidade de Anuenio implementar uma regra que não era válida para si.

##### Princípio da inversão de dependências (DIP) 

* O último princípio do SOLID é a letra D  do SOLID que significa Dependency Inversion Principle, princípio da inversão de dependências. Quando implementada a classe "ReajusteService" com o Open-Closed Principle automaticamente foi implementando também o princípio da inversão de dependências com o uso de interfaces e do polimorfismo. Então a ideia é que abstrações não devem depender de implementações e devem ser totalmente abstratas, não dependendo de nenhuma implementação específica. Já a implementação deve depender de uma abstração. 

* As implementações de validações,"ValidacaoPeriodicidade", "ValidacaoPercentualReajuste" e elas dependem de uma abstração que é o conceito de "ValidacaoReajuste" que é justamente essa interface. Então são as implementações que estão dependendo da abstração, que é a interface, que é o conceito de validar um reajuste. E a classe "ReajusteService" depende da interface, a vantagem ao depender de interfaces e não de implementações é que caso uma determinada implementação mude, não seremos afetados, pois dependemos apenas de sua interface. Se um método muda a forma como realiza sua tarefa, desde que a interface se mantenha, não vamos precisar nos preocupar nem em editar o nosso código.
# Aprendizados relacionados ao [projeto de Modelagem e padrões](https://github.com/users/jalussa-santos/projects/2)

## Padrões comportamentais

Padrões focados mais na parte de comportamento, na parte dos métodos de estado e interação entre os objetos

## Design Patterns:

#### Strategy

*  O Strategy deixa o código mais coeso onde cada classe tem a sua estratégia específica. Esse padrão visa resolver a existência de diversos ifs. Este padrão pode ser utilizado quando há diversos possíveis algoritmos para uma ação (como calcular imposto, por exemplo). Nele, nós separamos cada um dos possíveis algoritmos em classes separadas. Mais informações: https://refactoring.guru/design-patterns/strategy

#### Chain of Responsability

*  O Chain of Responsability é o padrão de corrente de responsabilidades onde eu tenho uma corrente, uma sequência, um fluxo de responsabilidades e vai verificando qual delas precisa ser aplicada. Se uma não for aplicada, ele está ligado e tem um elo com a próxima e ele vai chamar a próxima. Se for aplicada, aplicou e encerrou o fluxo. Ele é utilizado quando você tem essa situação de várias regras, mas não sabe qual delas precisa ser aplicada de cara. Então precisa verificar qual regra precisa ser aplicada e em cada classe implementar essa cadeia para conhecer a próxima utilizando o construtor. Então toda classe precisa receber como parâmetro no construtor quem será o próximo caso ela não seja aplicada. Mais informações: https://refactoring.guru/design-patterns/chain-of-responsibility

#### Template Method

*  O padrão Template Method favorece o reaproveitamento de códigos comuns entre classes, evitando assim duplicações de códigos. Aplicamos o pattern Template Method com a criação de um método concreto na classe “mãe”, que chama métodos abstratos implementados nas classes “filhas”. A ideia desse padrão método template é que tenhamos justamente um método que funciona como um template, como um modelo que faz parte do processo, mas outra parte ele delega. Mais informações: https://refactoring.guru/design-patterns/template-method


#### State

*  O padrão State, assim como o padrão Strategy, resolve o problema de muitos ifs no código. Esse padrão é utilizado quando temos uma transição de estados ou quando precisamos aplicar alguma regra ou algum algoritmo baseado em um estado de um objeto de uma classe. Mais informações: https://refactoring.guru/design-patterns/state

#### Command Handlers

*  O padrão Command Handlers é uma variação do Command.  É um padrão que tem uma representação de um comando que precisa ser executado. Quando ele é utilizado existe várias classes e cada uma delas vai ter um método em comum que é um método para executar alguma lógica. Geralmente a utilização mesmo do padrão a classe faz um "implements" para uma interface "Command" e nessa interface é que teria o método "executa". Nesse caso, tem várias classes que implementam essa interface "Command" e o método "executa" e uma classe que seria um gerenciador dos comandos que precisam ser executados quando um pedido é gerado. Para cada uma dessas classes se referenciando pela interface, se aproveitando do polimorfismo e chamaria "classe 1 executa", "classe 2 executa", "classe 3 executa". Não fica transparente o que cada uma vai fazer, só que cada uma tem um comando para executar chamando através da interface comum. Então essa seria a ideia do padrão "Command".

*  A variação desse padrão que é chamada de "Command Handler". A variação é justamente para tentar separar a parte dos dados porque o construtor está recebendo as informações que o comando precisa e tem um método "executa" que vai de fato executar o comando em si. Além de receber a injeção de dependências as classes responsáveis por salvar no banco, por enviar um e-mail, por exemplo. Então o construtor ia começar a ficar poluído tendo um monte de informações do comando e um monte de informações de dependências externas para executar o comando. Por conta do livro da "Gang of Four", o livro dos padrões de projeto terem sido escrito em 94 e ainda estava começando a internet. Então quando começou essa onda forte de desenvolvimento para Web, começaram a surgir esses problemas.

*  Então foi criado uma variação no padrão com ideia seria separar em duas classes. Uma classe só para representar os dados, as informações que são necessárias para o comando e a outra classe só para executar de fato o comando com essas dependências que são as dependências para o comando ser executado. Mais informações: https://refactoring.guru/design-patterns/command.

#### Observer

* O padrão Observer também é conhecido como listener (ouvinte) onde tem classes que estão observando/escutando um determinado evento, no caso, classes ouvintes observadores. Um exemplo de observador no exercício aplicado é a classe "EnviarEmailPedido", assim como a classe salvar, onde elas ficam observando alguma coisa e quando ela for chamada ela vai executar esse código. Quando utilizamos o padrão Observer, quem estiver interessado, quem estiver observando vai ser notificado e vai executar a sua própria ação, esse é um exemplo de inversão de controle em vez de chamarmos classe por classe, nós disparamos o evento e cada uma das classes vão ser notificadas e elas é que vão reagir a esse evento. Essa é a ideia para você diminuir o acoplamento. 

* O padrão Observer é utilizado por bibliotecas que trabalham com eventos, por exemplo, o Spring e o CDI, possuem componentes que auxiliam a trabalhar com eventos. Mais informações: https://refactoring.guru/design-patterns/observer.


## Padrões estruturais

Os padrões estruturais explicam como montar objetos e classes em estruturas maiores mas ainda mantendo essas estruturas flexíveis e eficientes.

## Design Patterns:

#### Adapter

* O padrão adapter é utilizado para adaptar as integrações quando as interfaces não batem com o que a gente precisa, exemplo, quando precisa ser utilizado código legado ou código de componentes externos ao sistema. Então cria-se uma classe no meio que vai fazer essa adaptação, essa ponte entre a minha classe e esse mundo externo.  Utilizando interfaces e polimorfismos do jeito que deixa o código bem flexível, possibilitando trocar de adaptadores, conforme a necessidade. Mais informações: https://refactoring.guru/pt-br/design-patterns/adapter

#### Decorator 

* O padrão Decorator permite adicionar novos comportamentos a um objeto, tornando o código bastante flexível e dinâmico. Um objeto é composto por outro objeto e essa composição vai alterar o comportamento original. O imposto continua sendo um imposto, só que tem ICMS, que pode ser combinado ou decorado com ISS, e ainda decorado com IPI ou com qualquer outro imposto que for surgindo. Por exemplo, o ISS é 6 e pode ser composto com o ICMS, que o cálculo é 10, e juntando os dois, o novo cálculo vai ser 16. Vai se adicionando novas características sem alterar o código existente. Isso me dá uma flexibilidade muito grande e me dá uma segurança maior, porque não tenho que mexer no código já existente. Mais informações: https://refactoring.guru/pt-br/design-patterns/decorator

#### Composite 

* O padrão Composite é utilizado trabalhar com coleções de itens que podem ter mais de uma implementação. No exemplo proposto, abordagem foi de poder representar tanto orçamentos quanto itens de forma semelhante, através da interface Orcavel para percorrer toda a nossa árvore de itens "orçáveis". Então a ideia é compor um objeto com outro, no caso, o orçamento recebe outro orçamento, que tem uma lista de itens, e assim vai se compondo objetos como se fosse uma estrutura de árvore e os objetos vão se compondo sem adicionar não novas características, mas podendo modificar alguma característica interna. Mais informações: https://refactoring.guru/pt-br/design-patterns/composite

#### Facade

* O padrão facade fornece acesso a uma pequena parte de um sistema, através de uma única classe (fachada), e que essa classe pode acabar utilizando várias outras classes desse "sub-sistema". A classe da acesso a poucos métodos públicos (um só, no nosso caso), com toda a infraestrutura necessária para realizar a tarefa. Esse acesso é uma forma simplificada de acessar a uma parte complexa ou grande do nosso sistema, como autenticação, acesso a sistema de arquivos, cache, etc. Uma classe de fachada, contendo apenas a funcionalidade desejada, pode ser bastante útil. No exemplo prático, com a aplicação do Observer, automaticamente já foi aplicado o padrão facade. Mais informações: https://refactoring.guru/pt-br/design-patterns/facade

#### Proxy 

* O padrão proxy é utilizado para melhorar a performance da aplicação, mas também pode contribuir com a segurança ao interceptar classes e executar regras de segurança. No exemplo aplicado está sendo utilizado como cache e intercepta o acesso a um método através de uma classe derivada. Mais informações: https://refactoring.guru/pt-br/design-patterns/proxy
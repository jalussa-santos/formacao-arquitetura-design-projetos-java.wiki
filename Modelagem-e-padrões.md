# Aprendizados relacionados ao [projeto de Modelagem e padrões](https://github.com/users/jalussa-santos/projects/2)

## Padrões comportamentais

Padrões focados mais na parte de comportamento, na parte dos métodos de estado e interação entre os objetos

## Design Patterns

#### Strategy

*  O Strategy deixa o código mais coeso onde cada classe tem a sua estratégia específica. Esse padrão visa resolver a existência de diversos ifs. Este padrão pode ser utilizado quando há diversos possíveis algoritmos para uma ação (como calcular imposto, por exemplo). Nele, nós separamos cada um dos possíveis algoritmos em classes separadas. Mais informações: https://refactoring.guru/design-patterns/strategy

#### Chain of Responsability

*  O Chain of Responsability é o padrão de corrente de responsabilidades onde eu tenho uma corrente, uma sequência, um fluxo de responsabilidades e vai verificando qual delas precisa ser aplicada. Se uma não for aplicada, ele está ligado e tem um elo com a próxima e ele vai chamar a próxima. Se for aplicada, aplicou e encerrou o fluxo. Ele é utilizado quando você tem essa situação de várias regras, mas não sabe qual delas precisa ser aplicada de cara. Então precisa verificar qual regra precisa ser aplicada e em cada classe implementar essa cadeia para conhecer a próxima utilizando o construtor. Então toda classe precisa receber como parâmetro no construtor quem será o próximo caso ela não seja aplicada. Mais informações: https://refactoring.guru/design-patterns/chain-of-responsibility

#### Template Method

*  O padrão Template Method favorece o reaproveitamento de códigos comuns entre classes, evitando assim duplicações de códigos. Aplicamos o pattern Template Method com a criação de um método concreto na classe “mãe”, que chama métodos abstratos implementados nas classes “filhas”. A ideia desse padrão método template é que tenhamos justamente um método que funciona como um template, como um modelo que faz parte do processo, mas outra parte ele delega. Mais informações: https://refactoring.guru/design-patterns/template-method


#### State

*  O padrão State, assim como o padrão Strategy, resolve o problema de muitos ifs no código. Esse padrão é utilizado quando temos uma transição de estados ou quando precisamos aplicar alguma regra ou algum algoritmo baseado em um estado de um objeto de uma classe. Mais informações: https://refactoring.guru/design-patterns/state

#### Command

*  O padrão Command
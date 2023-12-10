# Aprendizados relacionados ao [projeto de Boas práticas de código](https://github.com/users/jalussa-santos/projects/3)

## Testes

#### Testes Automatizados

* Garantem que a aplicação atende aos requisitos de negócio e ajudam a manter a qualidade da aplicação. Facilitam a manutenção do software, pois em qualquer alteração da aplicação os testes automatizados são executados trazendo um feedback rápido caso algum impacto seja detectado.

#### Junit

* Biblioteca gratuita e de código aberto para a escrita de testes automatizados em linguagem Java e foi criada em 1995 por Kent Beck e Erich Gamma. A função principal é simplificar a escrita de testes de unidade (ou testes unitários), que são a categoria mais simples dos testes automatizados. 

* O método de teste será executado pelo JUnit inserindo a anotação @Test antes dele e a classe Assertions possui vários métodos estáticos para fazer assertivas, ou seja, verificações se o código que escrevemos funciona corretamente. 

* As IDEs possuem plugins de integração com o JUnit, facilitando a análise dos resultados dos testes executados. A biblioteca também pode ser importada pelo configuração do plugin em um gerenciador de dependências ex.: Maven ou gradle

#### TDD: Test-Driven Development - Desenvolvimento Guiado pelo Teste

* É a abordagem onde os testes guiam todo o desenvolvimento, ou seja, começamos a escrever o teste automatizado para depois implementar o código. O teste é como se fosse um rascunho, por meio do qual identificamos que classe vamos criar, o seu nome, quais métodos usaremos, quais serão os parâmetros e o retorno desejado. Então, à medida que o teste é escrito, também implementamos o código que alcança o resultado desejado. No TDD, escrevemos o teste, implementamos o mínimo necessário para ele funcionar corretamente num determinado cenário e passamos por uma terceira etapa que é a refatoração (ou refactoring), prática usada para melhorar um código existente.
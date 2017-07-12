# Comentários sobre a organização de pacotes

A muito tempo queria deixar algo para vocês sobre organização de pacotes.
O que eu vou falar aqui está baseado [nessa página](http://www.javapractices.com/topic/TopicAction.do?Id=205) e na minha experiência pessoal. Então, lá vai!

Existem três formas de organizar os pacotes do seu sistema:

## Bagunça

O pessoal do 2º ano é especialista, procurem eles.

## Package by Layers (pacotes por camada)

É o que vocês aprendem em LPW. Consiste em criar 3 pacotes cada um correspondendo a uma camada e inserir as classes dentro deles. Os nomes do pacotes são Infraestrutura, Negócio e Apresentação. Infraestrutura às vezes é só Estrutura ou até só Persistência mesmo, já que é o que tem lá.

Às vezes adicionam-se mais uns pacotes tipo "web" para colocar builders e controladores.
É um forma bem fácil de aprender a fazer, mas tem alguns problemas bem sérios! Vamos ver alguns.

### É um horror para encontrar as classes!

Olha só esse pacote (obrigado Thais, pelo exemplo):

![Pacote de Negócio provapc](https://github.com/lucasgueiros/how-to-ppo/blob/master/exemplo1.png)

Percebe que todas as classes de negócio estão juntas? Esse sistema ainda está "pequeno" (na verdade, é grande, mas poderia ser bem maior), e já está um pouco difícil de encontrar as classes que queremos.

### Usando várias classes

Em geral, quando você estiver programando, não vai ficar numa só classe o tempo todo. Em geral você vai abrir as classes relacionadas. Caso você esteja programando no negócio, você pode querer abrir as classes Prova e Questão, e tudo bem, vai dar certinho. Mas caso você esteja programando a apresentação, provavelmente você vai querer abrir Prova, ConstrutorProva, ControladorProva e a página prova.xhtml. Acontece que, nesse sistema, cada uma estará em uma pasta diferente, você terá que abrir 4 pacotes e agora sim você vai se confundir e apanhar pra caramba para navegar entre as classes.

### Pacotes não servem para nada

Nesse sistema, os pacotes não servem para nada. É isso mesmo, ele só juntam as classes em pastas, mas não fazem diferença alguma. Claro, já dão uma ajuda pra achar a classe que se quer, mas nem issoo eles fazem bem.

## A solução: package by feature, ou pacote por funcionalidade

Organizar os pacotes por funcionalidade me parece ser uma opção  bem mais interessante. Vamos dar uma olhada em como fica essa organização:

![](https://github.com/lucasgueiros/how-to-ppo/blob/master/exemplo2.png)

Podemos resumir dizendo que, para cada classe de negócio, você pode criar um pacote. Por exemplo, para a classe Pessoa, crie o pacote pessoa e coloque lá a classe, o controlador, builders e tudo o mais que for relacionado com Pessoa. 
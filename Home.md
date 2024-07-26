Welcome to the consulta-2-bim-ronaldcc25 wiki!


Herencia y Polimorfismo en Python


Herencia

La herencia es un concepto primordial en POO, este permite a una clase , también llamada clase derivada o subclase, heredar los atributos y métodos de una clase, también con el nombre de clase base o superclase. Esto posibilita la reutilización de código y la creación de jerarquías más sofisticadas. Un ejemplo sería, una superclase con atributos definiéndola como Ocupa, una subclase con atributos y denotándola como Ocupado, donde las dos comparten las raíces; entrada y salida pero son diferentes puntos de vista de la misma cosa. En Python se puede implementar la herencia definiendo una nueva clase que haga mención a la clase base mediante paréntesis. La subclase heredará todos los atributos y métodos de la superclase, y este podrá agregarle nuevos atributos y métodos o simplemente reescribirlos.

Polimorfismo

El polimorfismo es otro principio fundamental de la gestión de objetos que permite que los objetos de diferentes clases se comporten de manera similar, siempre que esas clases utilicen interfaces comunes. Esto se logra mediante la forma en que se insertan las subclases en Python.

El polimorfismo ocurre cuando una superclase define un método y varias subclases lo implementan por separado. Este comportamiento le permite utilizar referencias de superclase para interactuar con objetos de subclase sin conocer sus tipos exactos.
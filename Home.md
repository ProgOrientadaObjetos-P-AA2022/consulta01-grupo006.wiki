# Consulta01
## clases en python:
En Python, definimos una clase usando la palabra clave class.
La primera cadena se llama docstring y tiene una breve descripción de la clase. Aunque no es obligatorio, se recomienda.Aquí hay una definición de clase simple.
### class MyNewClass:
    '''Este es un docstring. He creado una clase'''
    pass
Cada vez que se define una clase en Python, se crea a su vez un tipo nuevo (tipo: int, float, str, list, tuple, … todos ellos están definidos en una clase).

![esquema-de-una-clase-en-Python](https://user-images.githubusercontent.com/92283236/172075171-3723f9fe-8f9f-4165-a6c4-473243f0bca6.png)

## Constructor de una clase en Python.
Un constructor es un metodo especial al cual accedemos para inicializar un objeto, posee las siguientes características:

* No retorna un dato ya que solo sirve para inicializar a nuestro objeto.
* se pueden tener varios constructores por medio de la sobrecarga o parámetros opcionales.
* En su representación UML deberá tener el mismo nombre que la clase aunque en la implementación sea diferente(PHP y Python).
* Solo puede se llamado indirectamente cuando creamos un objeto.
* Si no se crea un constructor en la clase  e tiempo de ejecución se crea un constructor vacío.
 
Esto se consigue implementando el método especial __init__(). Este método es conocido como el constructor de la clase y se invoca cada vez que se instancia un nuevo objeto.
un ejemplo seria:
### def __init__(self, color, aceleracion):
    self.color = color
    self.aceleracion = aceleracion
    self.velocidad = 0

## Objetos en Python:
Un objeto es una entidad que pertenece a aquello que estamos queremos modelar en nuestro software y concreción o instancia de una clase.
Así como cada parte de lo que contiene nuestra habitación son clases los cuartos serian los objetos+.
### ejemple de clases y objetos:
![Definiendo2Bclase2BMascota2Ben2BPython](https://user-images.githubusercontent.com/92283236/172075422-dcda6de6-20e9-416c-bf7d-b5c65ee23f17.png)
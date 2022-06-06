# Consulta01
## clases en python:
En Python, definimos una clase usando la palabra clave class.
La primera cadena se llama docstring y tiene una breve descripción de la clase. Aunque no es obligatorio, se recomienda.Aquí hay una definición de clase simple.
### class MyNewClass:
    '''Este es un docstring. He creado una clase'''
    pass
Cada vez que se define una clase en Python, se crea a su vez un tipo nuevo (tipo: int, float, str, list, tuple, … todos ellos están definidos en una clase).[clases](https://www.codigofuente.org/clases-objectos-python/#:~:text=Definiendo%20una%20clase%20en%20Python%20Las%20definiciones%20de,recomienda.%20Aqu%C3%AD%20hay%20una%20definici%C3%B3n%20de%20clase%20simple.)

![esquema-de-una-clase-en-Python](https://user-images.githubusercontent.com/92283236/172075171-3723f9fe-8f9f-4165-a6c4-473243f0bca6.png)

## Constructor de una clase en Python.
Un constructor es un metodo especial al cual accedemos para inicializar un objeto, posee las siguientes características:

* No retorna un dato ya que solo sirve para inicializar a nuestro objeto.
* se pueden tener varios constructores por medio de la sobrecarga o parámetros opcionales.
* En su representación UML deberá tener el mismo nombre que la clase aunque en la implementación sea diferente(PHP y Python).
* Solo puede se llamado indirectamente cuando creamos un objeto.
* Si no se crea un constructor en la clase  e tiempo de ejecución se crea un constructor vacío.
[contructores](https://lenguajes.com.mx/constructores-en-python-python/#:~:text=En%20Python%2C%20un%20constructor%20se%20llama%20init.%20class,cada%20vez%20que%20se%20crea%20un%20nuevo%20objeto.)
 
Esto se consigue implementando el método especial __init__(). Este método es conocido como el constructor de la clase y se invoca cada vez que se instancia un nuevo objeto.
un ejemplo seria:
### def __init__(self, color, aceleracion):
    self.color = color
    self.aceleracion = aceleracion
    self.velocidad = 0

## Objetos en Python:
[objec](https://www.bing.com/videos/search?q=objetos+en+python&&view=detail&mid=7D2825602BE95C9B0BB97D2825602BE95C9B0BB9&&FORM=VRDGAR&ru=%2Fvideos%2Fsearch%3Fq%3Dobjetos%2520en%2520python%26qs%3Dn%26form%3DQBVDMH%26%3D%2525eAdministra%2520tu%2520historial%2520de%2520b%25C3%25BAsqueda%2525E%26sp%3D-1%26pq%3Dobjetos%2520en%2520python%26sc%3D8-17%26sk%3D%26cvid%3DC0933DB076064C4FA4113586DADC9B45)
[objetos](https://pythondiario.com/2014/10/clases-y-objetos-en-python-programacion.html)
Un objeto es una entidad que pertenece a aquello que estamos queremos modelar en nuestro software y concreción o instancia de una clase.
Así como cada parte de lo que contiene nuestra habitación son clases los cuartos serian los objetos+.
### ejemple de clases y objetos:
![Definiendo2Bclase2BMascota2Ben2BPython](https://user-images.githubusercontent.com/92283236/172075422-dcda6de6-20e9-416c-bf7d-b5c65ee23f17.png)
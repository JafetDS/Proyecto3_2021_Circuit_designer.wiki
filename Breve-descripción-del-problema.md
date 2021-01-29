Para la realización de este proyecto se pretende desarrollar un software que sea capaz de permitir a un usuario de simular un circuito eléctrico compuesto por Fuentes y Resistencias con sus correspondientes valores de corriente y voltaje.

Un circuito electrónico resistivo es todo aquel circuito cuyos elementos pueden ser resistencias o fuentes de poder. Adicionalmente, una resistencia es un componente electrónico que se opone al paso de la corriente y cuyo comportamiento puede ser modelado por la Ley de Ohm, cuya descripción matemática está dada por:
       V = IR
donde V corresponde a la tensión eléctrica (también conocida a nivel técnico como voltaje), I corresponde a la corriente (también conocida a nivel técnico como amperaje) y R es la resistencia.

Para implementar esto se utilizará Python para desarrollar un programa que sea capaz crear el circuito creado por el usuario y que calculará la corriente que circula por éste.

Tendrá 3 modos:
- Modo Diseño
  El usuario tendrá la capacidad de crear el circuito, seleccionando y conectando los elementos que éste agregue entre fuentes y resistencias, además se podrá asignar un nombre que identifique a cada uno de los elementos y su valor de corriente correspondiente a cada elemento. Además tendrá la potestad de crear el circuito pudiendo rotar y conectar cada elemento a su preferencia.

- Modo Simulación
   En Este modo el usuario podra visualizar su circuito y el valor de voltaje y amperaje que atraviesa cada nodo. Para éste cálculo se pretende utilizar la ley de Ohm. Además se podrá visualizar el camino que tenga menor tención entre dos puntos seleccionados.

- Modo Importación / Exportación
   El programa deberá permitir al usuario guardar y exportar el grafo creado en un documento de texto, el cual también deberá servir para importarlo en el programa y que éste pueda interpretarlo en un circuito equivalente al original.





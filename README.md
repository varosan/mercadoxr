# ExperienciaXR - Mercado Central de Talca

Alvaro Garrido Moraga · Realidades Extendidas y Experiencias Inmersivas · UGM · 2026

## 1 · Qué es

Recorrido virtual donde el usuario navega por el exterior e interior para 
(re)experimentar pasear por este edificio y conservar en una memoria virtual el entrar en el mercado y mirar la estructura que se apreciaba en años anteriores.


## 2 · Cómo se usa

- Enlace a la escena: https://varosan.github.io/mercadoxr/
- Dispositivo pensado: computador, teclas flechas (wasd) y mouse
- Una persona entra a mi escena, se mueve y siente interés por la escena».

## 3 · Cómo está hecha

- Herramienta: A-Frame, publicado en GitHub Pages.
- Archivos que usé:

  - **modelos/arbol1.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D
  - **modelos/arbol2.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D
  - **modelos/interior.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D
  - **modelos/mercado.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D
  - **modelos/pileta.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D
  - **modelos/piso.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D
  - **modelos/puerta_arriba.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D
  - **modelos/puerta.glb**: modelo 3D. Origen: Alvaro Garrido Moraga - Diseño 3D

  - **audio/ave2.mp3**: sonido de un objeto. Origen: freesound.org. Licencia: CC0
  - **audio/gente.mp3**: sonido de un objeto. Origen: freesound.org. Licencia: CC0
  - **audio/pergola.mp3**: sonido de un objeto. Origen: freesound.org. Licencia: CC0
  - **audio/pergola02.mp3**: sonido de un objeto. Origen: freesound.org. Licencia: CC0
  - **audio/sonido_ave.mp3**: sonido de un objeto. Origen: freesound.org. Licencia: CC0
  - **audio/sonido_exterior.mp3**: sonido de un objeto. Origen: freesound.org. Licencia: CC0

## 4 · Decisiones

- Qué decidí y por qué: 
  Sonido interior, las personas al ingresar al mercado podran escuchar apenas ingresen por el portal principal ruido de personas y el agua de la pileta central.

- Cambio realizado desde la solemne 1: 
  en un principio se habia decidido solo por el edificio exterior, pero se agregó el recorrido del galpón interior para mejorar la experiencia y sea más inmersiva agregando los sonidos mencionados. Ademas es un elemento importante del mercado la pileta central.

## 5 · Testing

Video del recorrido: https://youtu.be/TEQ_omPgpNU
Video 2 del recorrido con comentarios: https://youtu.be/RtaEPQ1w3FQ 


### Abrir el enlace en ventana privada
- Resultado: proyecto abre sin problemas

### Dispositivo elegido
- Resultado: proyecto abre sin problemas, se reproducen los sonidos y funcionan las teclas WASD (y las flechas)
- Ajuste que hice: Bajar altura de cámara.

### Interacciones, una por una
- Resultado: Clic en puerta para abrir funciona sin problemas, a veces demora en cargar 
- Ajuste que hice: incorporar para la siguiente etapa javascript para cargar la escena completa sin tener que recargar la página.

### Sonido con audífonos
- Resultado: Audio envolvente al girar la vista, el audio pasa de lado izquierdo a derecho.
- Ajuste que hice: transformar audios de wav a mp3 para bajar el peso de los archivos.

### Fluidez del recorrido
- Resultado: paseo realizado desde el computador usando tecla flechas (wasd) y mouse.
- Ajuste que hice: para la próxima etapa incorporar limites y colisiones, y experiencia de caminar con el celular para mover el modelo.

### Entrar como si fuera la primera vez
- Resultado: Entretenido dar la vuelta al mercado, la música y sonidos agregan una atmósfera. La interacción con la puerta es como un viaje al pasado. 
- Ajuste que hice: aunque falten límites, fue entretenido entrar por los pequeños pasillos laterales.

## 6 · Uso de IA

- Qué le pedí a la IA: ir recordando cómo usar <a-frame>, se solicitó ayuda para incorporar luces, objetos y audio.

- Qué hice yo y qué cambié de lo que me entregó: comparar con el contenido de la asignatura para crear código más sencillo, javascript,atributos o clases que no iba a utilizar ya que la IA por defecto agrega detalles para que quede perfecto, como un usuario experimentado.

## 7 · Pendientes para el examen

MVP: Que se mostrará el 16 de Diciembre: la escena del mercado y su recorrido completo alrededor. Limites y colisiones con objetos. Texturas y colores en los modelos 3D. Audio interior de pileta, mercado, exterior y arboles. Sonido al ejecutar o dar clic en la puerta.


## 8 Guión

1. La persona aparece frente al mercado.
2. mira alrededor y al dar clic con el mouse, automáticamente se abre la puerta de entrada que es el único lugar para entrar. 
3. Al ingresar llega a la estructura interior en la cual existe una puerta central que lleva al galpon y al centro se encuentra la pileta o pergola central. 
4. El usuario escucha sonidos ambientales
5. El usuario escucha ruido de la pileta central
6. El usuario continua el recorrido dando vueltas por la estructura
7. Vuelve a salir y recorre el exterior.


## 9 Hoja de Ruta

1. Que hace mi escena: muestra un prototipo con un modelado básico de un edificio patrimonial cerrado a las personas y que usando las nuevas tecnologias se puede volver a experimentar y recordar de una manera nueva lo que fue el mercado central de Talca
2. Que mejorar: Incorporar locales en toda la cuadra y en el interior, esto trae más sonidos y experiencias y aumentar la inmersión. A esto le agregamos las colisiones para limitar el paseo de las personas en el interior y que puedan detenerse a observar.
3. Que debo incluir si crece: incluir manejo con VR y generacion de un modelo en AR. Incorporar audios de personas que trabajaron en el mercado. Animacion del agua, aves, vehiculos, arboles.
4. Financiamiento: postulacion a fondos del patrimonio cultural del ministerio de las culturas y las artes. Municipalidad local. Juntas de locatarios.
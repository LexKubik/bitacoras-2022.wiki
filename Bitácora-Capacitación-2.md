En la Capacitación 2 (Martes 23 de agosto, 2022) creamos un nodo de ROS que se subscribe al tópico donde publica el joystick del Duckiebot ('sensor_msgs/joy'). Esto se hizo usando un template pre-hecho, por lo que no quedó del todo claro cómo funcionaba esto, y qué parte del código hacía qué cosa.
Luego, mapeamos dos ejes del joystick del rango [-1,1] a los rangos: [0, 1], [-pi/2, pi/2], [-10,10], printeando los resultados en la consola.
Además, programamos que si el botón 'B' es presionado, todos los ejes se anulan (=0). 

Si bien se realizó la actividad con éxito, al utilizar el template y líneas de código o comandos indicados sin entender del todo qué hacía cada cosa, no fue posible entender completamente cómo funciona el Duckiebot, pero probablemente a medida que avanzan las capacitaciones y comencemos a realizar más actividades esto será más claro.

-->Agregar código e imágenes de la cosola

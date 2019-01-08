# DIFERENCIAS ENTRE ODBC Y JDBC

### Se tratan de dos API que hacen de puente entre la base de datos y el lenguaje de programación.

### OBDC es de código abierto tal y como señala su acrónimo Open Database Connectivity desarrollado por Microsoft y escrito en C. El uso en aplicaciones Java puede reducir el rendimiento al operar con bases de datos grandes ya que tiene que convertir las llamadas de Java a C y viceversa. Sin embargo ofrece conectividad a la base de datos en la mayoría de plataformas, al ser una API ampliamente extendida, muchos prefieres utilizarla.

### JDBC está escrito en Java y permite obtener aplicaciones completas en Java con un rendimiento acorde a la plataforma. La convierte en mejor opción que OBDC, ya que ésta, desde Java a código nativo C tiene un número elevado de inconvenientes en la seguridad, robustez y portabilidad automática de las aplicaciones. Hace uso intensivo de punteros, mientras que JDBC es una interfaz orientada a objetos. Es decir, mientras en OBDC se trabaja con maneadores (handlers) y llamadas a la API, en JDBC se trabaja con objetos (o clases), interfaces y métodos.

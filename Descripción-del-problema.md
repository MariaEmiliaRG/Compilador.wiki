Como parte de la materia de compiladores y para comprender mejor su funcionamiento, se tiene que desarrollar la primera etapa del proceso de compilación, es decir, el analizador léxico. En esta etapa se lee carácter por carácter del programa fuente hasta identificar un componente que coincida con alguno de los componentes léxicos válidos Componentes Léxicos Válidos, para posteriormente generar un token. 

Las funciones del analizador léxico son las siguientes: 
* Generar tokens que posteriormente serán enviados al analizador sintáctico.
* Crear las tablas dinámicas y estáticas.
* Actualizar las tablas dinámicas. 
* Leer el programa fuente, carácter por carácter. 
* Detectar errores léxicos.
* Calcular el valor numérico de las constantes enteras y reales.
* Reconocer y descartar comentarios.

De este modo, nuestro objetivo es elaborar un analizador léxico en lex/flex que reconozca los componentes léxicos acordados en la clase. 

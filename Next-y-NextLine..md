next() puede leer la entrada solo hasta el espacio. No puede leer dos palabras separadas por un espacio. Además, next() coloca el cursor en la misma línea después de leer la entrada.

nextLine() lee la entrada, incluido el espacio entre las palabras (es decir, lee hasta el final de la línea \n ). Una vez que se lee la entrada, nextLine() posiciona el cursor en la siguiente línea.

Para leer toda la línea, puede usar nextLine() .
Un Scanner divide su entrada en tokens usando un patrón de delimitador, que por defecto coincide con el espacio en blanco.
next() : busca y devuelve el siguiente token completo de este escáner.
nextLine() : avanza este escáner más allá de la línea actual y devuelve la entrada que se saltó.
Entonces, en caso de "small exampletext" next() debería devolver “small” y nextLine() debería devolver “small example”
Lo que he notado aparte de los escaneos next () solo hasta el espacio donde nextLine () escanea toda la línea es que el próximo espera hasta que obtenga un token completo donde nextLine () no espera el token completo, cuando ‘\ n’ se obtiene (es decir, cuando presiona la tecla Entrar) el cursor del escáner se mueve a la siguiente línea y devuelve la línea anterior omitida. No verifica si ha dado una entrada completa o no, incluso tomará una cadena vacía donde el siguiente () no toma la cadena vacía

 public class ScannerTest { public static void main(String[] args) { Scanner sc = new Scanner(System.in); int cases = sc.nextInt(); String []str = new String[cases]; for(int i=0;i 
Pruebe este progtwig cambiando el siguiente () y nextLine () in para loop, siga presionando '\ n' que es la tecla enter sin ninguna entrada, puede encontrar que usando el método nextLine () termina después de presionar el número dado de casos donde como next () no termina hasta que lo proporcione y lo ingrese para el número de casos dado.

Recuperado de: https://www.dokry.com/1461
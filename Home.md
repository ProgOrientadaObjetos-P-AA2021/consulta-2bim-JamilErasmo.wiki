# En Resumen:

### La clase que implementa la interfaz necesita proporcionar funcionalidad para los métodos declarados en la interfaz
Todos los métodos en una interfaz son implícitamente públicos y abstractos
Una interfaz no puede ser instanciada
Una referencia de interfaz puede señalar objetos de sus clases de implementación
Una interfaz puede extenderse desde una o varias interfaces. Una clase puede extender solo una clase pero implementar cualquier cantidad de interfaces
Vamos a definir el interfaz Cantante, un interfaz muy simple que sólo posee un método: cantar.

## Crear el fichero Cantante.java

### Agregar el siguiente código:
           
### public interface Cantante
            {
	            public void cantar();
            }
            
Cojamos la clase Persona y hagamos que implemente el interfaz Cantante:
            public class Persona implements Cantante
            
Además agreguemos el código para el método que define el interfaz cantante:
            public void cantar()
            {
                  System.out.println("La laa la raa laaa!");
            }
            
Construyamos ahora una clase con función main (ArranqueInterfaz.java)para ejecutar:
            public class ArranqueInterfaz
            {
	            public static void main(String arg[])
	            {
            		
		            Persona p = new Persona();
		            hacerCantar(p);
	            }
	            public static void hacerCantar(Cantante c)
	            {
		            c.cantar();
	            }
            }
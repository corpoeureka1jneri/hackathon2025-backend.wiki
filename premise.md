
**Simulación de Ecosistema 

---

### Objetivo

Desarrollar una simulación de un ecosistema en un entorno bidimensional (una cuadrícula fija de 24x24 celdas) donde interactúan tres tipos de objetos:

- **Animal:** Inicia como _small_ y evoluciona a _big_.
- **Planta:** Inicia como _low_ y evoluciona a _high_.
- **Fungi.**

Las interacciones y comportamientos de estos objetos se regirán por las reglas definidas en los archivos _entities.md_, _states.md_ y _resource_tiles.md_.

---

### Descripción del Proyecto

1. **Entidades y Comportamientos:**
    
    - Se deben implementar los comportamientos para los tres tipos de objetos (Animal, Planta y Fungi) de acuerdo a las reglas establecidas en la documentación de soporte.
    - **Nota:** Los participantes deberán consultar los archivos de referencia (_entities.md_, _states.md_ y _resource_tiles.md_) para conocer el comportamiento detallado de cada objeto.
2. **Mundo y Ambiente:**
    
    - La simulación se desarrollará en un mundo bidimensional de tamaño fijo, organizado en una cuadrícula de 24x24 celdas.
    - Cada celda tendrá asignado un valor de _resource_tile_ (water, rock, soil o soil+), cuya distribución será configurable al inicio de la simulación.
    - Se permitirá también definir el número inicial de objetos y sus posiciones en la cuadrícula.
3. **Tiempo y Ejecución:**
    
    - El tiempo se medirá en "_ticks_".
    - La simulación se ejecutará durante un número determinado de ticks, el cual se solicitará como parámetro al inicio.
4. **Salida:**
    
    - Al finalizar la simulación, el sistema generará un archivo XLS que contendrá un resumen final.
    - Este resumen consistirá en la representación tick a tick de la cuadrícula 24x24, mostrando el estado de cada celda y de las entidades que la habitan.
5. **Alcance y Requisitos Técnicos:**
    
    - Se espera que la solución tenga una estructura modular, separando la lógica de la simulación de la configuración de parámetros y de la generación del archivo XLS.
    - La incorporación de funcionalidades adicionales, como un mecanismo de previsualización del mapa, es un valor agregado pero no un requisito obligatorio.
    - La aleatoriedad (por ejemplo, en el movimiento de los animales o la reproducción) se deberá implementar utilizando la librería `random` de Python.

---

### Consideraciones Adicionales

- Los participantes deberán asegurarse de que la interacción entre los objetos se realice de acuerdo a las reglas de consumo, movimiento, reproducción y transformación de estados definidas en la documentación de soporte.
- Las modificaciones al entorno (por ejemplo, cambios en los _resource_tiles_ causados por las acciones de plantas y hongos) se gestionarán de manera automática según las reglas definidas.
- cada participante tendrá libertad en el archivo de salida y en su visualización
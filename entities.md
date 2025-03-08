## Animal
### subclases 
- animal-small
- animal-big
### Reglas y comportamientos
- estado inicial [live]
- [big] : consume 1 hp de un [plant-high] o 2 hp de un [plant-low] / [fungi]
- [small] : consume 1 hp de un [plant-low] / [fungi] no puede consumir de [plant-high]
- si emerge en una celda de agua, no puede moverse a través de otras
- se mueve aleatoriamente 1 - 3 celdas en una dirección aleatoria cada tick
- consume  de una planta aleatoria a su alrededor al final de su movimiento
- si no consume en 3 ticks consecutivos, pasa a estado [dead]
- a los 12 ticks de existencia se convierte en [animal-big]
- cada 6 ticks si tiene otro [animal-big]/[animal-small] al lado 50% de posibilidad de generar un [animal-small]
- vida máxima de 24 ticks con desviación de 1 tick
- una casilla ocupada por uno no puede ser ocupada por otro ente
- al acabar su vida pasa al estado [dead] y no podrá moverse, consumir, no bloqueara movimiento, ni contara para la generación de otro
## Fungi
### Reglas y comportamientos
- tiene 10% de posibilidad de aparecer donde exista una entidad en estado [dead]
- inicia con estado [live] , 3 hp y ganara 1 hp cada 2 ticks mientras exista una entidad [dead] bajo el
- cada 2 ticks si tiene una entidad [dead] debajo, tiene un 20% de posibilidades de remover la entidad [dead] y pasar la celda al siguiente estado del ciclo de tierra
- no se mueve
- no bloquea movimiento
- si su hp llega a 0 o negativo es removido
## Plant
### subclases 
- plant-low 
- plant-high 
### Reglas y comportamientos
- estado inicial [live]
- no puede surgir en celdas [rock]
- inicia con 5 hp as [plant-low]
- no se mueve
- tras 24 ticks o 16 si se encuentra en una celda [soil+] se convierte en [plant-high]
- vida maxima de 30 ticks desviacion de 3 ticks
- [plant-high] bloquea movimiento [plant-low] no
- cada 8 ticks 30% de generar una [plant-low] en una celda del rededor que no tenga una [plant-low]/[plant-high]
- al morir una [plant-high] o perder todo su hp degrada la celda de su ciclo de tierra, su vida pasa al estado [dead] ,no bloqueara movimiento, ni contara para la generación de otro, una [plant-low] no degradara la tierra
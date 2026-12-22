# Semestre 2026-I

Laboratorios y proyecto final del curso de Robótica (2026-I) de la Universidad Nacional de Colombia, sede Bogotá. Profesores: Pedro Fabián Cárdenas Herrera y Manuel Felipe Carranza Montenegro.

## Proyecto final

**[Celda de clasificación de componentes electrónicos con ABB IRB 140](Proyecto%20Final%20-%20Celda%20de%20clasificaci%C3%B3n%20ABB%20IRB%20140/)**

Primera etapa de una línea de ensamblaje de PCB. Un sensor infrarrojo detecta el componente sobre la banda, un modelo YOLO lo clasifica (resistencia, capacitor, conector o circuito integrado) y el robot lo toma con un electroimán y lo deja en su celda del almacén. El operador confirma cada paso desde una HMI en el FlexPendant. El enunciado está en la [guía del proyecto](Proyecto%20Final%20-%20Celda%20de%20clasificaci%C3%B3n%20ABB%20IRB%20140/Guia%20del%20proyecto%20final.pdf).

RAPID · RobotStudio · Python · YOLO · Arduino

<img src="Proyecto%20Final%20-%20Celda%20de%20clasificaci%C3%B3n%20ABB%20IRB%20140/images/Foto.jpeg" alt="Celda robótica con el ABB IRB 140" width="500">

## Laboratorios

| No. | Robot o entorno | Qué se hizo | Herramientas |
| :-: | :-- | :-- | :-- |
| [1](Laboratorio%20No.%2001%20-%20Rob%C3%B3tica%20Industrial%20ABB%20IRB140%20y%20RobotStudio/) | ABB IRB 140 | Trayectorias de decoración de un pastel, con herramienta propia, banda transportadora y entradas y salidas digitales | RobotStudio, RAPID |
| [2](Laboratorio%20No.%2002%20-%20Rob%C3%B3tica%20Industrial%20Motoman%20MH6%20y%20RoboDK/) | Yaskawa Motoman MH6 | Operación manual y ejecución de una trayectoria polar | RoboDK, Python |
| [3](Laboratorio%20No.%2003%20-%20Rob%C3%B3tica%20Industrial%20EPSON%20T3%20401S%20y%20EPSON%20RC%2B/) | EPSON T3-401S (SCARA) | Gripper neumático por vacío y trayectoria con el movimiento del caballo de ajedrez | EPSON RC+, SPEL+ |
| [4](Laboratorio%20No.%2004%20-%20Rob%C3%B3tica%20de%20Desarrollo%20ROS%20Jazzy%20y%20Turtlesim/) | Turtlesim | Nodo de control manual, figuras, letras y sistema líder-seguidor | ROS 2 Jazzy, Python |
| [5](Laboratorio%20No.%2005%20-%20Rob%C3%B3tica%20de%20Desarrollo%20ROS%20Jazzy%20y%20Phantom%20Pincher%20X100/) | PhantomX Pincher X100 | Cinemática directa e inversa, interpolación de trayectorias, enseñanza de poses y coreografía | ROS 2 Jazzy, RViz, Python |

Cada carpeta tiene su propio informe con el código, los planos y los videos.

## Autores

**Laboratorios:** [David Santiago Pirateque Suárez](https://github.com/DavidPirateque) y [David Felipe Cárdenas Cubides](https://github.com/dcardenascu). En los laboratorios 1 y 2 también participó [José Daniel Suárez Vásquez](https://github.com/Danixcviii).

**Proyecto final:** David Santiago Pirateque Suárez, [David Steven Pinzón Hernández](https://github.com/david-pi3141), [Paula Nicole Quiroga Romero](https://github.com/PaulaQ0) y [Jesús David Sánchez Cobos](https://github.com/Kovoz). [Repositorio original](https://github.com/david-pi3141/Proyecto-Final-Robotica-Industrial-Automatizacion-del-Proceso-de-Ensamblaje).

## Notas

- El laboratorio 5 usa paquetes de ROS 2 para el PhantomX Pincher de terceros; los autores y licencias aparecen en el `package.xml` de cada paquete.
- Las pistas de audio de la coreografía del laboratorio 5 no se incluyen. Para ejecutarla hay que agregar los archivos `.mp3` en `phantom_ws/mis_actividades/`.

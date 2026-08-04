# SISTEMA-OPERATIVO
  INFORME TÉCNICO COMPARATIVO SOBRE ARQUITECTURAS DE KERNEL Y SISTEMAS DE ARCHIVOS, Y DISEÑO LÓGICO DE LABORATORIO VIRTUAL.
  
“UNIVERSIDAD BOLIVARIANA DEL ECUADOR”

SISTEMAS OPERATIVOS

INFORME TÉCNICO COMPARATIVO SOBRE ARQUITECTURAS DE KERNEL Y SISTEMAS DE ARCHIVOS, Y DISEÑO LÓGICO DE LABORATORIO VIRTUAL.

PROF: MIGUEL MOLINA

INTEGRANTES:
ALEX MORENO
BYRON GARCIA
DIEGO VARGAS
DIEGO ZAMBRANO
EMILY MAITTE
ANDREA CUSME


LUNES 3 DE AGOSTO,2026










INTRODUCCION
Los sistemas operativos modernos constituyen la base del funcionamiento de cualquier dispositivo informático, ya que permiten administrar los recursos del hardware y proporcionar un entorno adecuado para la ejecución de aplicaciones. Entre sus componentes más importantes se encuentran el Kernel y los sistemas de archivos, los cuales trabajan de manera conjunta para garantizar un funcionamiento eficiente, seguro y estable del sistema.
El Kernel es el núcleo del sistema operativo y actúa como intermediario entre el hardware y el software. Su función principal es gestionar recursos como el procesador, la memoria, los dispositivos de entrada y salida, así como coordinar la ejecución de procesos. Gracias a esta administración, las aplicaciones pueden utilizar los recursos del equipo sin acceder directamente al hardware, mejorando la seguridad y el rendimiento. 
El diseño del laboratorio tiene como finalidad complementar los conocimientos teóricos mediante actividades prácticas que permitan observar el funcionamiento del Kernel y de los sistemas de archivos en un entorno real. A través de estas prácticas se pretende identificar los procesos administrados por el sistema operativo, analizar la organización de los archivos y comprender la relación existente entre el hardware, el Kernel y el sistema de archivos                                                                                                                                                                                                                                













1.OBJETIVO GENERAL 
Comprender la importancia del Kernel y de los sistemas de archivos en los sistemas operativos modernos, analizando sus funciones y su relación con la administración de los recursos del hardware y el funcionamiento del sistema.

1.1.OBJETIVOS ESPECIFICOS 
 Identificar las funciones principales del Kernel en la gestión de procesos, memoria y dispositivos de entrada y salida. 
 Analizar la estructura y el funcionamiento de los sistemas de archivos para comprender cómo organizan y administran la información. 
 Relacionar el funcionamiento del hardware, el Kernel y los sistemas de archivos mediante actividades prácticas de laboratorio para fortalecer los conocimientos teóricos.

























































































3.Diseño de la Solución - Diseño Lógico del Laboratorio
Se diseña la arquitectura lógica de un laboratorio virtual compuesto por dos máquinas virtuales interconectadas en una red privada aislada (modo Host-Only  / Red  Interna), permitiendo evaluar la administración de recursos y el comportamiento de los sistemas de archivos ext4 (Linux) y NTFS (Windows).
3.1Diagrama de Red:

3.2Asignación de Recursos:
4. Implementación y Configuración 
Configuración del Sistema de Archivos ext4 (Linux)
Procedimiento de inicialización, formateo y montaje del volumen secundario de disco en el entorno Linux:






4.1 Configuración del Sistema de Archivos NTFS (Windows)
Procedimiento de preparación del volumen de disco secundario en el entorno Windows utilizando la herramienta de consola Diskpart: 

5.Pruebas y Validación
Evaluación ejecutada para certificar la correcta conectividad entre nodos y la usabilidad de ambos sistemas de archivos:



6. Conclusiones 
1. La implementación del laboratorio virtual permitió configurar correctamente dos máquinas virtuales, un Servidor Linux y un Cliente Windows, conectadas mediante una red privada. La prueba de ping confirmó que existe una comunicación estable entre ambos equipos y que no se presentaron pérdidas de paquetes.
2. La configuración de los sistemas de archivos ext4 en Linux y NTFS en Windows se realizó de manera satisfactoria. Los procedimientos de formateo, creación de puntos de montaje y asignación de la unidad fueron ejecutados correctamente, permitiendo utilizar los discos secundarios en cada sistema operativo.
3. Las pruebas de validación demostraron que el laboratorio cumple con los objetivos planteados, ya que se comprobó tanto la conectividad de red como la escritura y lectura de archivos en ambos sistemas. Esto demuestra que la infraestructura virtual está correctamente configurada y puede utilizarse para realizar prácticas de administración de recursos y sistemas de archivos.

















6.1 RECOMENDACIONES 
1. Se recomienda verificar periódicamente la configuración de red, especialmente las direcciones IP y la conexión entre las máquinas virtuales, para garantizar que la comunicación entre el servidor Linux y el cliente Windows continúe funcionando correctamente.
2. Es recomendable controlar regularmente el espacio disponible y el estado de los discos configurados con ext4 y NTFS, evitando que lleguen a su máxima capacidad y puedan afectar el funcionamiento de las máquinas virtuales.
3. Se recomienda realizar copias de seguridad de los archivos importantes antes de formatear, modificar particiones o cambiar configuraciones de almacenamiento. Además, es conveniente repetir las pruebas de conectividad y escritura después de realizar cambios importantes para comprobar que el sistema continúa funcionando correctamente.

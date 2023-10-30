Se agrega un prototipo funcional para crear un paciente y que así no deban reingresarse los datos de este, si bien no está especificada en ninguna de nuestras historias de usuario se añade por el contexto del problema.

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-05/assets/94080891/c562d2d3-7028-4843-84bc-f01ffb7d93ce)

¿Cómo debiese interactuar con el sistema?

> Al presionar el botón se agregan los datos del paciente a la base de datos MongoDB.

**Prototipo funcional para la historia de usuario HU 1 y 2**

(Están relacionadas ya que comparten la misma interfaz)

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-05/assets/94080891/c22d647b-059b-489a-a3a6-1f6b35c01e55)


¿Cómo debiese interactuar con el sistema?

> El calendario debe estar conectado a la database de Mongo DB, de forma que se muestren solamente las horas disponibles dependiendo del día y del tipo de examen involucrado, es decir, si pertenece a Scanner, Resonancia Magnética, Ecografía o Radiografía, tomando en cuenta la cantidad de máquinas disponibles por cada tipo de examen.

![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-05/assets/94080891/00ff5b4a-6c14-4ed4-b457-b50ce1dd53d6)

> Ese mismo calendario debe ser reutilizado en otra página en la que se pueda visualizar como una pantalla de cine, para que así sea más fácil de visualizar por parte del personal administrativo encargado de atender a los pacientes.

> Luego, al presionar el botón de 'Solicitar Cita' se debe guardar en la base de datos la hora asignada al paciente, junto a sus datos, además de enviar el comprobante de la hora al paciente.


**Prototipo funcional para la historia de usuario HU 3**


![image](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-05/assets/94080891/4b821adc-fb8e-4b2b-95fe-9d831e1e9845)



¿Cómo debiese interactuar con el sistema?

> Se busca al paciente por RUT, luego, al presionar el botón, se modifica la hora del paciente dentro de la base de datos MongoDB, así, se deja satisfecho al paciente.

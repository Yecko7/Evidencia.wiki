PROYECTO EVIDENCIA

Este proyecto evidencia es un programa que permite seleccionar citas medicas entre pacientes y doctores asignadoles una hora, una fecha y la especialidad en la que mas se asemeja de acuerdo al motivo de la cita, todo este tipo de gestiones son proporcionados por el programa, este sistema te permite darte de alta tanto de doctores como de pacientes, crear citas desglosandose la relacion en especifica de la consulta.

El objetivo principal es tener un proceso controlado y facil de manejar para asi mismo tener una mejor solucion y eficiencia del sistema de manera casi autonoma.

ESTRUCTURA

**Mainclass.java**: esta clase te permite generar y dar de alta doctores, pacientes, crear citas y relacionarlas al motivo por el cual deseas hacer la cita. Su proposito es automatizar la informacion para que el programa desarrolle una relacion entre si y automaticamente se asigne el doctor/paciente de a cuerdo a los horarios que se te permitan o esten disponibles.

En esta clase muestra el menu de opciones a escojer seleccionando la orden deseada llamando al metodo mas factible y ejecutarlo ya que es donde estan cargados todos los datos de los doctores, pacientes, especialidades, horas y fechas.

**Doctor.java**: Esta clase esat diseñada para la identificacion y registro del doctor como proposito de estar identificado cada especialista y tener interelacion al momento de agendar una cita direccionada alguna enfermedad o estudio especifico.

Aqui se dan de alta los doctores que una vez dentro del listado avanza al siguiente paso guardandose en la base de datos.

**Pacientes.java**: De igual manera el paciente se identifica determinando su nombre su identificacion unica para direccionarlo al formulario de cita.

Aqui se dan de alta los pacientes quedando en el expediente registrados.

**Cita.java**: Esta clase determinara la relacion una vez que se capture el motivo de la cita y de esta manera asignar el doctor especialista bajo el mejor horario disponible para el paciente.

En esta parte seleccionas la cita en tu horario y fecha deseada dando una razon y motivo por el cual quieres la cita para que asi el sistema te merpita asignarte un especialista

**Relacioncitadoctorpaciente.java**: esta clase es la finalizacion del programa por que te determina el doctor, el paciente, la hora, a fecha y con el especialista que sera atendido el paciente


Una vez llenada la informacion el sistema te permite regresar al punto inicial para una seguna ejecucion o sieguiente paciente.

* El sistema utiliza un listado principal de doctores, pacientes, citas y relaciones en formato txt de tal manera que estan en la plataforma para ser llamados y asi determinar cambios correspondientes, los archivos utilizados son los siguientes:
*doctores.txt
*pacientes.txt
*citas.txt
*relaciones.txt





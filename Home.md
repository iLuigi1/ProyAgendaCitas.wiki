| Código| Descripción | Usuario Funcional | Desarrollador | 
|-------------------------|--------------------------------|-------------------------|--------------------------------|  
| RW01 | Deseo que en la aplicación, permite al usuario entregar sus datos personales para la asignación de cita médica de medicina general/odontología, según dispobilidad le sea entregada la fecha de su cita y al momento del exámen que el profesional que lo esté valorando pueda modificar la información de su historia clínica para llegar a un diagnóstico.                   | Santiago Nicolas Vargas | Sergio Andrés Argalle |


### Proyecto Agenda de Citas
Espacio donde se encuentran varios proyectos que visualizan las diversas opciones de conexión a Bases de datos vía JDBC.


| Requerimientos | Versión |
|------|-----|
| JDK |1.8 o superior|


#### FASE DE ANALISIS
* [Listado de Requisitos](Lista_Requisitos)
1. El funcionario de la entidad toma los datos del paciente (número de documento (id), nombres completos, número teléfono de contacto, correo electrónico, fecha nacimiento).
2. Con los datos del paciente, le permita al funcionario asignar una cita según la disponibilidad.
3. Con los mismos datos (id), el médico puede añadir información de la historia clínica.
4. El médico tiene la posibilidad de editar la historia clínica.

* [Listado de Requerimientos](Lista_requerimientos)
1.
2.
3.
4.

_________________________________________________________________________________________________________________________________________________________

* ¿Quién ejecutaría? Una persona vinculada a la empresa, la cual se encarga de hacer el formulario de datos.
* ¿Qué quiero que haga? Tomar datos del paciente e ingresarlos al sistema dándole una disponibilidad de cita a la cual asistir para tener la consulta con el médico. Para cuando el médico lo requiera poder ingresar información sobre su historia clínica.
* ¿Qué quiero obtener? Registro en Base de datos. Cambio en pantalla, cambio de estado de la aplicación. 
* ¿Con qué datos quiero que trabaje la acción que defino? Datos básicos del paciente. Únicamente los solicitados, nada de información adicional obsoleta. Se dará prioridad a pacientes cuya condición sea (Oncológico, adulto mayor, obstétrico, pediátrico).
_________________________________________________________________________________________________________________________________________________________

* ¿Quién ejecutaría? Empleado encargado de asignar la cita.
* ¿Qué quiero que haga? Registrar los datos personales de un paciente.
* ¿Qué quiero obtener? Que la información sea almacenada para que cuando el médico lo requiera pueda buscar al paciente mediante el ID y editar/actualizar la historia clínica del paciente.
* ¿Con qué datos quiero que trabaje la acción que defino? número de documento (id), nombres completos, número teléfono de contacto, correo electrónico, fecha nacimiento.

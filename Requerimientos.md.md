***
## **REQUERIMIENTOS**

 Codigo | Descripcion | Rol | Usuario Funcional
 -- | -- | -- | --
 RQ-01 | La aplicación debe permitir la generación de rompecabezas visuales a partir de imágenes que se muestran fragmentadas o distorsionadas cargadas desde la base de datos que tendra imagenes dependiendo de la tematica en la cual el usuario interactue, la imagen cargada sera lo mas distorsionada posible. | @Admin| Usuario
 RQ-02 | Implementar una funcion que traiga 5 preguntas relacionadas con la imagen y evalúe las respuestas para desbloquear la imagen de manera progresiva, las preguntas tendran 4 respuestas de seleccion multiple en la que en caso de ser correcto la volvera mas clara sumando puntos y en caso de ser incorrecta continuara con la otra pregunta y la imagen no tendra ningun cambio restando puntos. | @Admin | Usuario
RQ-03 | Debe haber un mecanismo para desbloquear nuevos niveles a medida que el usuario completa los niveles anteriores y resuelve los puzzles, teniendo tambien en cuenta una suma de puntos los cuales podran ser usados para un sistema de ayuda que podra tener el usuario al momento de contestar las preguntas. | @Admin| Usuario
RQ-04 | Incluir un sistema que otorgue y reste puntos dependiendo de la efecividad que tenga el usuario al responder las preguntas, medallas u otros logros en función del desempeño del usuario en los puzzles. | @Admin | Usuario
RQ-05 | Proporcionar una experiencia educativa al integrar contenidos temáticos, memorizacion en las preguntas referentes a la imagen para entretener y enriquecer el aprendizaje del usuario. | @Admin | Usuario
RQ-06| Asegurar que los usuarios puedan ver un historial de sus logros ya sea la cantidad de preguntas respondidas correctamente, el menor tiempo en completar un nivel, incluyendo los niveles completados y los puntos obtenidos que trendra para usar en el sistema de ayudas. | @Admin | Usuario
RQ-07 | Permitir a los usuarios reiniciar un nivel o puzzle si desean intentarlo nuevamente para mejorar su puntuación o en caso de no completarlo tambien lo podra realizar de nuevo. | @Admin | Usuario
RQ-08 | Implementar una funcionalidad de ayuda o pistas que los usuarios puedan utilizar si se encuentran atascados en un nivel, tendra 2 ayudas de unico uso los cuales seran 50/50 y doble oportunidad en cada nivel con un distinto valor para usarlas, se tendra en cuenta que el puntaje sera menor debido al uso de la ayuda. | @Admin | Usuario
***
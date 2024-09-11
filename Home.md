## Modelo Conceptual
***
 Nombre | Correo | Rol 
 -- | -- | --
 Camilo Uribe | Juribef@ucentral.edu.co | Desarrollador 
 Vinni | Vinni9@gmail.com | Asesor 
***
## **DESCRIPCIÓN DEL PROYECTO**
Puzzleimagen es una aplicación de rompecabezas visuales en la que los usuarios deben adivinar imágenes fragmentadas o distorsionadas. A medida que responden correctamente a preguntas relacionadas con el tema, la imagen se vuelve progresivamente más nítida. Al resolver los rompecabezas, los usuarios desbloquean nuevos niveles, disfrutan de una experiencia educativa y entretenida

## **Enunciado del proyecto**
Es una aplicación innovadora de rompecabezas visuales que desafía a los usuarios a adivinar imágenes fragmentadas o distorsionadas. Utilizando un sistema de pistas basadas en preguntas temáticas, la aplicación revela gradualmente la imagen a medida que se responden correctamente las preguntas. El objetivo del proyecto es ofrecer una experiencia educativa y entretenida que fomente la agudeza visual, la capacidad de observación y el pensamiento crítico, al mismo tiempo que permite a los usuarios desbloquear nuevos niveles y explorar contenidos diversos

## **OBJETIVO**
Desarrollar una aplicación interactiva de rompecabezas visuales que desafíe a los usuarios a adivinar imágenes fragmentadas o distorsionadas respondiendo correctamente a preguntas temáticas. El enfoque principal es que los usuarios deben contestar las preguntas de manera precisa para revelar progresivamente la imagen oculta. La aplicación busca potenciar la capacidad de observación y el pensamiento crítico, proporcionando una experiencia educativa y entretenida al recompensar la correcta identificación de la imagen en la menor cantidad de preguntas.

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

***
## **HISTORIAS DE USUARIO**

Código | Nombre | Descripción | Responsable
-- | -- | -- | --
HU001 | Generar Puzzle Visual | Como usuario, quiero que la aplicación genere un rompecabezas visual fragmentado o distorsionado para poder desafiar mi capacidad de observación. Esta HU es necesaria para ofrecer la funcionalidad central de la aplicación. | @Admin
HU002 | Sistema de Preguntas y Respuestas | Como usuario, quiero responder preguntas relacionadas con el tema del rompecabezas para poder desbloquear la imagen progresivamente. Esta HU es necesaria para permitir la revelación de la imagen y la progresión del juego. | @Admin
HU003 | Desbloquear Niveles | Como usuario, quiero desbloquear nuevos niveles al completar rompecabezas existentes, para seguir disfrutando de la aplicación y enfrentar desafíos más avanzados. Esta HU es necesaria para mantener el interés y la progresión en la aplicación. | @Admin
HU004 | Revelación Progresiva de Imágenes | Como usuario, quiero que la imagen se vuelva más clara y nítida a medida que respondo correctamente a las preguntas, para poder identificarla completamente. Esta HU es fundamental para la mecánica del juego y la satisfacción del usuario.. | @Admin
HU005 | Sistema de Puntuación y Recompensas | Como usuario, quiero recibir puntos, medallas u otros logros en función de mi desempeño en los rompecabezas, para sentirme recompensado y motivado a seguir jugando. Esta HU es necesaria para fomentar la repetición del uso y aumentar la retención del usuario. | @Admin
HU006 | Ver Historial de Logros | Como usuario, quiero ver un historial de mis logros, incluyendo los niveles completados y los puntos obtenidos, para seguir mi progreso en la aplicación. Esta HU es importante para la motivación y satisfacción del usuario. | @Admin
HU007 | Reiniciar Nivel o Puzzle | Como usuario, quiero poder reiniciar un nivel o puzzle si deseo intentarlo nuevamente, para mejorar mi puntuación y desempeño. Esta HU es necesaria para ofrecer flexibilidad y control al usuario. | @Admin
HU008 | Navegar por la Interfaz | Como usuario, quiero una interfaz de usuario intuitiva que me permita navegar fácilmente por los puzzles y las preguntas, para tener una experiencia de usuario fluida y agradable. Esta HU es esencial para la accesibilidad y usabilidad del sistema. | @Admin
HU009 | Utilizar Pistas | Como usuario, quiero tener la opción de utilizar pistas si me encuentro atascado en un nivel, para poder avanzar en el juego sin frustraciones. Esta HU es importante para mantener el compromiso del usuario en niveles difíciles. | @Admin
***
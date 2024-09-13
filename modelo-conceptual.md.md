Entidad | Atributos Clave | Descripción | Relaciones
-- | -- | -- | --
Usuario | id_usuario, nombre, puntos, historial | Representa a un usuario de la aplicación Puzzleimagen | Relacionado con Nivel, Progreso, Pregunta y Logro a través de id_usuario.
Nivel | id_nivel, titulo, descripcion, dificultad, id_imagen, id_usuario | Representa un nivel en el que el usuario debe resolver un rompecabezas visual |  Relacionado con Imagen, Pregunta, Progreso y Usuario a través de id_nivel.
Imagen | id_imagen, titulo, tema, dificultad | Representa la imagen utilizada en los niveles del juego | Relacionado con Nivel y Pregunta a través de id_imagen
Pregunta | id_pregunta, texto_pregunta, opciones, respuesta_correcta, id_nivel | Representa una pregunta relacionada con la imagen que el usuario debe responder en un nivel | Relacionado con Nivel a través de id_nivel
Progreso | id_progreso, id_nivel, id_usuario, porcentaje_revelado, puntaje, fecha_registro | Seguimiento del progreso del usuario en un nivel específico | Relacionado con Nivel y Usuario a través de id_nivel y id_usuario.
Logro | id_logro, tipo_logro, descripcion, id_usuario, fecha | Representa los logros o medallas que el usuario obtiene por su desempeño en el juego | Relacionado con Usuario a través de id_usuario | 
Ayuda | id_ayuda, tipo_ayuda, descripcion, costo_puntos, id_nivel | Ofrece ayudas o pistas a los usuarios que pueden usar durante el juego | Relacionado con Nivel a través de id_nivel
Historial | id_historial, id_usuario, niveles_completados, preguntas_correctas, tiempo_total | Registra el desempeño del usuario en términos de niveles completados, preguntas respondidas y tiempo invertido | Relacionado con Usuario a través de id_usuario




# MathQuest · La aventura matemática

Feria escolar para primero de secundaria. Versión estática en español con A-Frame 1.7.0, sin backend. Abre index.html con Live Server o ejecuta `python -m http.server 8000` y entra en http://localhost:8000. El motor se carga desde aframe.io. Si falta la conexión, usa el mapa para resolver actividades sin 3D.

## En clase

1. Semana 1. Pulsa Jugar, elige un avatar y usa un alias y un equipo. Responde los cuatro problemas sin pistas.
2. Semanas 2 a 6. Arrastra la feria para girar, toca un puesto o elige su número. Cada semana completa una misión. El avance queda guardado tras enviar cada paso. Las insignias permiten revisar soluciones. Los 500 puntos de juego son independientes de la rúbrica.
3. Para la final, acuerden cantidades y precios en equipo. Simulen el truco ante otro grupo, intercambien preguntas y registren una defensa individual. Se supone una venta por visitante, costo proporcional y descuento solo sobre insumos. El saldo incluye los S/ 50 iniciales.
4. Semana 7. Resuelve cuatro problemas nuevos. En Docente selecciona cada alias y abre cada problema para revisar operación, cálculo y explicación de 0 a 2. La meta del 80 % usa todos los perfiles cargados. Crea una sola partida por estudiante.
5. Cada estudiante puede exportar su JSON desde Docente o Ver logros. Reúne los archivos en un único navegador desde Docente. Para comparar con el diagnóstico continúa en la misma partida. Los registros contienen respuestas, intentos, pistas y notas. No los publiques en GitHub.

El panel es abierto y las notas se pueden editar localmente. Es un prototipo para práctica supervisada. No incluye autenticación, sincronización, multijugador ni validación automática de texto libre. El trabajo grupal y la defensa son presenciales o por videollamada. Se guarda en localStorage por navegador y origen. Borrar datos del sitio borra el avance. Exporta antes de cambiar de dispositivo. No se recopilan nombres reales.

## GitHub Pages

Coloca index.html en la raíz de main. En Settings → Pages selecciona Deploy from a branch → main → / (root) → Save. Espera a que finalice el despliegue. No requiere compilación.

## Controles de la nueva versión

- Móvil. Toca Empezar aventura y elige Práctica o Clase. Toca uno de los seis personajes ilustrados. Arrastra el fondo para mirar y usa la palanca izquierda para caminar. Entra tocando un puesto, su número o Continuar.
- PC. Usa W A S D o las flechas y arrastra con el ratón. El botón musical silencia el audio.
- Meta Quest. Abre el enlace HTTPS en el navegador del visor, selecciona Meta Quest VR y permite el acceso. Apunta con un mando y pulsa el gatillo. Explorar la feria oculta el panel. Apunta a un puesto para acercarte o pulsa el botón de agarre para recuperar el menú. Salir VR vuelve a la pantalla normal. Se probó con emulación de Quest 3, sin verificación en hardware físico.
- Práctica permite saltar los retos iniciales y finales. Sus resultados se excluyen del informe de clase. En Clase hay tres elecciones por problema. El sistema asigna 0 o 2 por elección. El docente puede revisar los tres criterios y dar 1 punto por una respuesta parcial justificada oralmente. Las notas de partidas anteriores se conservan.
- La feria es individual. La defensa se hace hablando con el equipo. En pantalla se puede añadir una nota de la defensa. El panel docente, los archivos y la edición de nombres se gestionan fuera de VR.

## Creadores

Alberth Pérez Mamani, Leonela Loyola Campos y Daniela Huaman Tessen.

El procedimiento a seguir para realizar una historia cualquiera:
1. Iniciar la historia en Pivotal Tracker.
2. Realizar la historia.
3. Dejar la historia en "Deliver", de esta manera el encargado de asignar revisores la pondrá en "Accept/Reject" y avisará a los revisores.
4. Dejar un comentario en la historia indicando la rama en la que está la historia y cualquier otra anotación que se crea conveniente para los correctores.
5. Cada historia tiene 2 revisores. Uno de "Código", el cual se encarga de revisar si el código se adhiere al [Manual de Estilo](https://github.com/PinaYoryi/P32021/wiki/Manual-de-estilo-de-c%C3%B3digo), y el "QA", el cual se encarga de comprobar si funciona correctamente el código y si la implementación es la correcta.
6. Una vez se tiene el visto bueno de ambos revisores, el dueño de la historia mergea la rama a "Main" y comprueba que todo funciona, entonces, y solo entonces, se acepta la historia.
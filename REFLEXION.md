# Reflexión del laboratorio

1. ¿Qué diferencia existe entre un commit normal y un amend?

Un commit normal crea un nuevo registro en el historial. El comando amend permite modificar el último commit, por ejemplo, para corregir su mensaje o agregar archivos que olvidamos incluir.

2. ¿Cuándo se produjo el fast-forward?

El fast-forward se produjo al combinar la rama feature/perfil con main.

3. ¿Para qué sirve la opción --no-ff?

Sirve para forzar la creación de un merge commit y conservar en el historial que existió una rama que fue integrada.

4. ¿Qué significa que exista un conflicto?

Significa que Git encontró cambios incompatibles en una misma parte de un archivo y no pudo decidir automáticamente cuál conservar.

5. ¿Cómo se resolvió el conflicto de config.txt?

Se abrió el archivo, se eliminaron los marcadores del conflicto y se decidió conservar el puerto 3000. Después se agregó el archivo y se realizó el commit del merge.

6. ¿Qué parte del laboratorio presentó mayor dificultad?

La resolución del conflicto fue la parte que presentó mayor dificultad, porque fue necesario identificar los cambios de ambas ramas y decidir cuál conservar.
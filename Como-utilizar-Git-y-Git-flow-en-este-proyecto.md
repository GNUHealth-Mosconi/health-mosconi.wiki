# Secuencia de comandos básica
A continuación se encuentran casos y como resolverlos con los comandos de git

## Empezar a trabajar en una nueva funcionalidad
Lo primero a hacer para comenzar a trabajar es crear un branch, esto permite generar una rama paralela al proyecto donde podemos modificarlo sin afectar al proyecto estable.

Para esto debemos ejecutar `git flow feature start "MYFEATURE"` es una buena práctica nombrar al feature con el #ID del issue creado en github (no olvidar usar "" ya que dará error por el #).
Ahora ya se puede modificar sin problemas todo el código.

## Salvar los cambios realizados
El siguiente paso luego de hacer los cambios necesarios y/o ante la necesidad de cambiarse a otra rama es ejecutar primero `git status` para ver nuestros cambios y luego `git add -A` para preparar las modificaciones realizadas (stage). Luego se debe ejecutar `git commit -m "COMENTARIO DE MI COMMIT"` es una buena práctica incluir #ID de github y luego el comentario del commit. Una vez realizados los pasos mencionados podemos cambiarnos de rama sin problemas.

## Actualizar el repositorio remoto
Hasta ahora nuestros cambios estan comiteados LOCALMENTE, para actualizarlos en el servidor es necesario ejecutar `git flow feature publish MYFEATURE` esto publica nuestra feature en el repositorio remoto para que cualquier colaborador pueda descargar el branch y probarlo sin afectar las otras ramas creadas. Una vez finalizado y testeado el feature se debe cerrar el mismo con `git flow feature finish -m "COMENTARIO_SIN_ESPACIOS"` Esto realiza una serie de comandos de git (merge y push) que son transparentes gracias a flow. Cabe destacar que la feature desaparece y se mergea con develop automáticamente por lo que luego es necesario realizar `git push origin develop` para actualizar la rama de desarrollo remota.

## Cambios de ramas
Si queremos realizar varias funcionalidades o modificaciones al mismo tiempo y no queremos tener todo en el mismo ambiente se debe generar un nuevo branch. Esto se realiza con git flow `git flow feature start "MYFEATURE"` de igual manera que se mencionó anteriormente. Lo bueno de este comando es que genera el branch a partir del branch develop por lo que las modificaciones en los otros branch no lo afectan ahorrando muchos comandos git. 

Si queremos cambiar a una rama existente podemos ejecutar `git branch` para ver el listado de ramas y luego `git checkout NOMBRE_DE_LA_RAMA"` Esto no actualiza todos los archivos al estado en que se encuentran dentro de esa rama (magia).

## Desacargar cambios
Para descargar cambios del repositorio remoto es necesario ubicarse en el branch que se desea actualizar (por ejemplo develop) y ejecutar `git pull origin NOMBRE_DEL_BRANCH` en este caso `git pull origin develop`. Esto genera un merge automático entre el repositorio local y el remoto.
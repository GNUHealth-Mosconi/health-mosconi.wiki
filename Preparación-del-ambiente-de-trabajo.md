# Preparación del ambiente de trabajo
Para prepara el ambiente de trabajo (repositorio de código remoto) es necesario:
1. Instalar Git [Web Git](https://git-scm.com/)
2. Instalar Git flow [Web Git flow](https://danielkummer.github.io/git-flow-cheatsheet/)
3. Instalar Sublime text, Package controll y los plugins necesarios (pendiente incluir la lista de plugins, son sólo para codear más cómodo únicamente)

## Descarga del repositorio remoto

### Concepto básico de git
Git funciona con un repositorio remoto (Github) y N repositorios locales (cada uno de nosotros). Los cambios realizados son sólo locales y para subirlos es necesario hacer tres pasos: add, commmit y push. Los dos primeros son locales, el tercero es contra el repositorio remoto. Git flow (una capa sobre Git) hace más simple esto ya que los repositorios se pueden dividir en ramas (branchs) que mantienen una versión distinta del código en un mismo repositorio sin generar conflictos. Más adelante explico la secuencia de comandos para hacer más simple esto.

### Preparar el repo local
Para empezar a trabajar es necesario seguir los siguientes pasos:
1. Acceder al directorio donde se quiere trabajar (se va a guardar el repositorio local en ese lugar)
2. Ejecutar el comando `git clone https://github.com/GNUHealth-Mosconi/health-mosconi.git` esto descarga el repositorio completo en una carpeta llamada health-mosconi
3. Configurar los datos de tu usuario git: `git config user.name nombredeusuario` y luego `git config user.email email@email.com` Estos datos deben ser los del usuario de github.
4. Incluir git flow en el repo local `git flow init` y dar enter a todas las opciones por defecto.

Una vez realizado esto ya está listo para trabajar 
# Pros
* Los escenarios funcionales son faciles y cortos de escribir y la reutilización de funcionales (como hacer un login) son muy faciles de volver a llamar.
* Apoyandome en el punto anterior, despues de hacer unos escenarios y test de una aplicación, la velocidad con lo que se puede llegar a escribir sube exponencialmente.
* Al utilizar Pop_Os! linux, una derivada de ubuntu linux, fue muy facil su instalación y mas que todos sus requerimientos (Java, Android, Appium) 

# Contras
* Aunque no es dificil, es necesario aprender Gherkin, haciendo que la curva de aprendizaje se pronunciara algo 
* Aunque los escenarios funcionales son faciles de reutilizar, son muy dificiles de extenderlos, un ejemplo didactico, tener un escenario que edite el nombre del perfil, pero necesito editar nombre y descripción, tengo tres opciones:
> 1. Crear un nuevo escenario para que edite nombre y descripcion,
> 2. crear un nuevo escenario que edite descripcion,
> 3. Editar el escenario para que se pueda editar nombre y descripcion.
> Aunque la opcion 2 es la mas correcta, eso quiere decir que se debe de hacer dos escenarios para cumplir la mision.
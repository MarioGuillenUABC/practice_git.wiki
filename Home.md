# Reporte de práctica 1: Introducción a Git
## Procedimiento:
 
1. Primero creamos un nuevo repositorio en la pagina de GitHub sobre el cual se tabajará. Para poder utilizarlo en nuestra computadora local se clono a la carpeta deseada utilizando el comando "git clone" y el url proporcionado por GitHub. 

![Screenshot 1](https://user-images.githubusercontent.com/81935360/114116864-4da55b00-989a-11eb-9a9d-bc6d0f8a33ce.png)

2. Para asegurarnos que este repositorio local este conectado con el online se utilizo el comando "git status", este ademas nos indica cuando existen diferencias entre la version local y online, como acabamos de generar el repositorio aun no hay diferencias. 

![Screenshot 2](https://user-images.githubusercontent.com/81935360/114117020-a4ab3000-989a-11eb-96e1-4965dad38847.png)

3. Para probar la funcionalidad mencionada anteriormente del comando "git status" se agrego un archivo nuevo a la carpeta local llamad Hello-World.txt, posteriormente se ejecuto el comando y se obtuvo la siguiente respuesta.

![Screenshot 3](https://user-images.githubusercontent.com/81935360/114117035-ac6ad480-989a-11eb-9e21-724e2dca5b8d.png)

4. Con la finalidad de actualizar la version online del repositorio a la nueva version local se ejecutaron los siguientes comandos:
* "git add Hello-World.txt" Esto indica que queremos actualizar este archivo en el repositorio online, ademas volvemos a utilizar un git status para verificar que esto se haya hecho exitosamente, esto se confirma cuando git nos informa que se agregara el nuevo archivo en el siguiente commit.

![Screenshot 4](https://user-images.githubusercontent.com/81935360/114117040-b391e280-989a-11eb-88e7-4af8e78d5496.png)

* "git commit" esto guarda el cambio en el repositorio local de forma oficial, ademas se agrega un comentario explicando el cambio que hemos hecho.

![Screenshot 5](https://user-images.githubusercontent.com/81935360/114117052-bab8f080-989a-11eb-8c83-095adfd047e7.png)

* Finalmente "git push" actualiza el repositorio online.

![Screenshot 6](https://user-images.githubusercontent.com/81935360/114117067-c3112b80-989a-11eb-9662-616f6ac2cbc1.png)

5. Una vez usado el comando "git push" se queria aprender su contraparte inversa "git pull", este nuevo comando actualiza el repositorio local para concordar con el online, por lo tanto se agrego el archivo info.md desde la pagina GitHub y se ejecuto el comando en la consola local.
 
![Screenshot 7](https://user-images.githubusercontent.com/81935360/114117086-cad0d000-989a-11eb-95b1-b56c83c4940f.png)

6. A continuacion se trabajo en entender el uso de las Branches dentro de Git, para esto se usaron los siguientes comandos:

* "git branch" nos indica tanto en que branch nos encontramos como cuales existen dentro del repositorio. "git checkout" permite cambiar la branch en la que te encuentras, ademas este comando también puede crear nuevas branches. Después de ejecutar el comando se utiliza nuevamente "git branch" para confirmar el cambio
 
![Screenshot 8](https://user-images.githubusercontent.com/81935360/114117109-d2907480-989a-11eb-81c7-4251820a3175.png)

* Para generar un cambio visible en este branch modificamos el contenido de README.txt y comprobamos el cambio con "git status"

![Screenshot 9](https://user-images.githubusercontent.com/81935360/114117125-d9b78280-989a-11eb-8c8f-3ca2a3311101.png)

* Volvemos a utilizar "git commit" para preparar la siguiente actualización. 

![Screenshot 10](https://user-images.githubusercontent.com/81935360/114117150-e8059e80-989a-11eb-97aa-6aa5d2405e90.png)

 
* Visualizamos las diferencias en las diferentes branches. 
![Screenshot 11](https://user-images.githubusercontent.com/81935360/114117164-efc54300-989a-11eb-862c-fed13f4f4f0e.png)

* Para subir esta nueva branch a GitHub se utiliza el comando "git push --set-upstream origin Feature"

![Screenshot 12](https://user-images.githubusercontent.com/81935360/114117198-fe135f00-989a-11eb-8c89-6317658e9c67.png)

* Con el comando "git diff" se pueden comparar las diferencias entre la branch actual y otra

![Screenshot 13](https://user-images.githubusercontent.com/81935360/114117212-0a97b780-989b-11eb-8417-c342cd312f1a.png)

* Después se va a la pagina de GitHub y se realiza el Merge pull request para unir las dos branches

![Screenshot 14](https://user-images.githubusercontent.com/81935360/114117221-11bec580-989b-11eb-9c34-801cf51fd2fa.png)

![Screenshot 15](https://user-images.githubusercontent.com/81935360/114117232-17b4a680-989b-11eb-8d03-ad05bac8d1bb.png)



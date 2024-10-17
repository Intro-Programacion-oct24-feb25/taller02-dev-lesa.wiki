# Crear un repositorio
Primero se debe crear un Repositorio dentro de github

![ejemplo-clase02-git-github-3](https://github.com/user-attachments/assets/e5f109c1-96fe-41eb-b26b-cd38e868e5a9)

# Copiar la URL
Luego dirigirnos a code y copiar la URL para poder clonar el repositorio 

![image](https://github.com/user-attachments/assets/c0e4cab8-5262-46f0-9aeb-c29ae0882c9f)

# Abrir Git Bash
luego dentro de nuestra carpeta hacer click derecho y abrir Git BASH

![image](https://github.com/user-attachments/assets/29a92213-57e0-4b06-ab12-ccdbe3e51c24)

# Clonar el repositorio
Clonamos el repositorio con _git clone "URL del repositorio"_

![ejemplo-clase02-git-github-5](https://github.com/user-attachments/assets/23257e2c-7cba-4d6c-bbf6-53689fab138a)

**luego entramos al repositorio con el comando _cd "el nombre de la carpeta del repositorio_"**

# Abrir el IDE de NetBeans
abrimos Neatbeans para crear un proyecto

![ejemplo-clase02-git-github-6](https://github.com/user-attachments/assets/b97dd67a-b094-4b7a-98fb-384138e3e388)

Dentro de _Project location_ elegimos la ruta de nuestro repositorio ya clonado

# Comando para imprimir un texto
Escribimos el siguiente comando _System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");_
![image](https://github.com/user-attachments/assets/c5ded92b-7710-4284-b70c-93795d9f0bb5)

# Actualizar el repositorio de github

luego volvemos a git bash y escribimos el comando _git status_ para ver el log de los archivos

![image](https://github.com/user-attachments/assets/90c6d5c3-aa42-4732-bde9-71af71ddb770)

Escribimos _git add_ para añadir los archivos

![image](https://github.com/user-attachments/assets/c25ba8b7-37c9-4b09-9af5-da284eee541c)

escribimos _git commit -a -m "primer commit"_ 
_entre las comillas elegimos el mensaje que aparecerá en github_

![image](https://github.com/user-attachments/assets/8a9a42f0-da30-4d6b-bb32-a59414f70734)

escribimos _git push_ para subir los archivos a github

![image](https://github.com/user-attachments/assets/2b2e8276-9510-4fb8-9bd5-e8edd6633177)

_si no hemos iniciado sesión o usado un token antes, se debe hacer en este momento_

**volvemos a github y veremos los archivos actualizados a la nueva versión o los nuevos archivos subidos**

![image](https://github.com/user-attachments/assets/4b41abf1-c753-4264-a997-c3e17e0e1899)

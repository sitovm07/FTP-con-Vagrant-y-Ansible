Esta práctica corresponde a 2 Desarrollo Aplicaciones Web A del Zaidin Vergeles cuyo alumno es Blas Vilar Martin, en esta tenemos como objetivo desplegar de forma automatizada un entorno con tres máquinas virtuales con un servidos dns, ftp, ETC. 

Vamos a utilizar distintas herramientas como:

- Github: Repositorio, issues y tablero de proyecto

- Vagrant:  Creación de las máquinas virtuales

- Ansible:  Provisionamiento de los servicios 

- BIND9: Servidor DNS


Para la puesta en marcha vamos a necesitar hacer: 

git clone " [URL-del-repositorio](https://github.com/sitovm07/FTP-con-Vagrant-y-Ansible?tab=readme-ov-file) "
cd " carpeta-del-repositorio "
vagrant up
vagrant status
vagrant ssh ansible
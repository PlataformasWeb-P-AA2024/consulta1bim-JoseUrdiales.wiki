![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/6f6d2dae-0622-4d93-b786-7f59b8f08aa6)

# PLATAFORMAS WEB

## Proceso de instalación de MongoDB

### 1. Descargar el instalador.

a. Nos dirigimos a este [enlace.](https://www.mongodb.com/try/download/community-kubernetes-operator) .

b. En el apartado de la versión se selecciona la versión que queremos descargar, en mi caso es la versión 7.0.11.

c. En el apartado de plataforma se seleciona la plataforma en la que lo instalaremos, en mi caso es windows.

d. En el apartado de plataforma se selecciona MSI.

e. Click en Download.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/b20b8d38-8d03-427d-83c5-741485c1a8ff)

***


### 2. Ejecutar el instalador MSI de mongoDB.

a. Ir al directorio donde se descargo el ejecutador MSI.

b. Doble click sobre el ejecutador para comenzar con los pasos de instalación.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/93f8c83a-f67e-4bc7-95d9-664662c8bf9d)

***


### 3. Proceder a configurar el instalador.

**a. Elegir tipo de instalación:**

* Complete significa que selecciona automáticamente todas las opciones predeterminadas para la instalación de MongoDB
* Custom te permite elegir qué componentes de MongoDB instalar

En mi caso elegire completa.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/c13d2c6c-38e7-453f-89ca-c664bd17d1c0)

**b. Ejegir si instalar mongoDB como servicio o no:**

La decisión de instalar MongoDB como servicio o no depende de cómo se planea usarlo y administrar el entorno en el que trabajaremos.
* Instalar MongoDB como un servicio asegura que MongoDB se inicie automáticamente cada vez que el sistema arranque, proporcionando un entorno más estable y conveniente para desarrollos continuos y entornos de producción, ya que el servicio siempre estará disponible sin intervención manual.
* No instalar MongoDB como servicio requiere iniciar el servidor MongoDB manualmente cada vez que se quiera utilizar, lo cual puede ser adecuado para entornos de prueba o desarrollo donde se desee un mayor control sobre cuándo se ejecuta MongoDB, pero puede resultar menos conveniente y menos fiable para usos prolongados.

En mi caso no instalare MongoDB como servicio, lo que signiica que cada vez que quiera utilizar mongoDB debo inicializarlo desde el simbolo del sistema y así mismo debo finalizarlo.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/a1e31e92-5a51-40aa-b26e-3cfbda9bac1d)


**c. Instalar mongoDB compass.**

MongoDB Compass es una interfaz gráfica de usuario (GUI) oficial proporcionada por MongoDB que te permite interactuar con tus bases de datos MongoDB de una manera visual e intuitiva. Es una herramienta muy útil para administrar, visualizar y analizar datos en MongoDB sin necesidad de escribir comandos manualmente.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/99453346-7ca3-4c21-834d-958568ee5589)

**d. Le damos al botón de install.**

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/23392cea-93f2-43c2-b81d-d0ee18b222d1)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/869425da-58ce-40c0-bbab-18c199b5455e)

***


### 4. Instalar mongosh.

a. Ingrasamos al siguiente [enlace.](https://www.mongodb.com/try/download/shell)

b. Elegimos la versión, sistema operativo y paquete (msi).

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/0ef6c031-b0ae-413b-80c5-38e97f0ffdd1)

c. Ejecutar el .msi

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/89e234c2-9fce-4c4c-8169-9292de4313f6)

d. Seleccionamos donde queremos instalarlo.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/b7de902f-9e3e-42fe-b4ca-c002ed6a838e)


***
### 5. Instalar MongoDB Command Line Database Tools.

a. Ingresar al siguiente [enlace.](https://www.mongodb.com/try/download/database-tools)

b. Ejecutamos el .msi

c. Seguimos con la instalación, no es necesario seguir pasos ya que es todo lineal, no se necesita configurar ni seleccionar nada.

***

### 6. Variables de entorno.

Agregar las variables de entorno en MongoDB ofrecen una forma centralizada y flexible de gestionar la configuración, lo que optimiza el rendimiento y la seguridad de la base de datos.

1. Vamos a variables de entorno.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/9e312ede-11ff-48d5-a987-134e080cfdce)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/84ad84b5-61cb-467f-82f2-9de36171e191)

2. Buscamos el “path”, damos en editar y aregamos las rutas de donde están mongoDB y mongosh.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/2e9871e6-f629-4fe1-8005-1335ceb42487)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/44d931bc-af28-4826-9640-fa8580048b57)

3. Verficar si el path se añadió correctamente
* Si la instalación fue correcta y las variables de entorno fueron asignadas correctamente podremos acceder a un cmd y probar el comando “mongod” y “mongosh” como se muestra a continuación.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/003259f9-6a70-4fb8-ac17-a22611188d1d)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/714f45c2-ec63-4341-bc70-da1950dc80c2)

En caso de que ni "mongod" ni "mongosh" no se ejcuten correctamente (como en las 2 capturas anteriores), entonces se debe utilizar el comando (mongod --dbpat "tu-ruta"), en la ruta crear o especificar en que carpeta se almacenara los datos de mongoDB, en mi caso se vería algo así

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/396a85e0-6cf7-4891-abc4-4c0b3fe16c35)

Despúes ejecutar el comando de "mongosh" en una terminal nueva sin cerrar la terminal de (mongod --dbpat "tu-ruta"), y deberá quedar algo así.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/aac48281-4558-4c7d-984b-7e6cc9be4eae)


***

### 7. Bibliografía.
* https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/
* https://medium.com/@sergio-rodram-swe/instalando-mongo-db-en-windows-1e958cec12f3
* https://stackoverflow.com/questions/21448268/how-to-set-mongod-dbpath
* https://www.mongodb.com/try/download/community-kubernetes-operator
* https://www.mongodb.com/try/download/shell
* https://www.mongodb.com/try/download/database-tools .
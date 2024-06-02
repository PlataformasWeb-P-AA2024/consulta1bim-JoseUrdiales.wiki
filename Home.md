![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/6f6d2dae-0622-4d93-b786-7f59b8f08aa6)

# PLATAFORMAS WEB

## Proceso de instalación de MongoDB

### 1. Descargar el instalador.

a. Nos dirigimos a este enlace: https://www.mongodb.com/try/download/community-kubernetes-operator .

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

d. Le damos al botón de install.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/23392cea-93f2-43c2-b81d-d0ee18b222d1)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JoseUrdiales/assets/49536509/869425da-58ce-40c0-bbab-18c199b5455e)

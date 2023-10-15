<p style="font-family: 'Times New Roman', Times, serif;"><h1>DATOS ACADEMICOS</h1></p>


## **Asignatura** 

<p style="font-family: 'Times New Roman', Times, serif;">
Introducción a la programación
</p>

## **Estudiante** 
Juan Sebastian Cueva Valdivieso

<p align="center">
  <h1><b>INSTALACIÓN DE ENTORNO DE TRABAJO</b></h1>
</p>

<details>
	<summary><h2> 1. Instalación del lenguaje de alto nivel (Java)</h2></summary>
	
  ###  1.1. Descargamos el JDK del Repositorio Oracle.

* Dependiendo de nuestro sistema operativo escogemos la opción a instalar:        **[Linux](https://www.oracle.com/java/technologies/downloads/#jdk21-linux) -- [macOS](https://www.oracle.com/java/technologies/downloads/#jdk21-mac) -- [Windows](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)**

> [!IMPORTANT]  
> Descargar el [JDK 20](https://www.oracle.com/java/technologies/javase/jdk20-archive-downloads.html), ya que NetBeans 19 aun no tiene soporte con JDK 21 ([Información recopilada](https://stackoverflow.com/questions/77188626/jdk-21-windows-not-compatible-to-netbeans-19-installer#:~:text=The%20documentation%20clearly%20states%20that,JDK%2011%2C%2017%20and%2020.)). El proceso de instalación es el mismo que esta documentado a continuación. 

<p align="center">
<img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/1.PNG" width="425" height="450">
</p>

`Ejecutamos el instalador y le damos click en next`



***


 <p align="center">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/2.PNG" width="425" height="450"><img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/3.PNG" width="425" height="450">
    </p>

`En Change podemos cambiar la ruta de instalación. En mi caso lo ubicare en una carpeta llamada: "lenguajes" dentro del disco C y daremos click en "OK" y Next`


***

<p align="center">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/4.PNG" width="425" height="450">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/5.PNG" width="425" height="450">
    </p>

`Esperamos a que termine y una vez acabado podemos salir en "Close"` 

***

   ### 1.3. Comprobación de la instalación del JDK:

`Para ello vamos a nuestro teclado y aplastaremos la siguiente combinación de teclas. Una vez abierto escribimos "CMD" con el fin de abrir la consola`

<p align="center">
<img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/comando.PNG" height="212">
<img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/5(1).PNG">
</p>

***

`Una vez con la consola, escribiremos lo siguiente "Java --version" y Enter. Esto nos permite ver la versión instalada`

<p align="center">
<img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/6.PNG" width="508" height="385">
</p>

***

</details>


<details>
	<summary><h2> 2. Descarga e instalación del IDE (Netbeans)</h2></summary>
	
  ### 2.1. Descargar el IDE (NetBeans):

* Visitamos la pagina oficial de [Apache NetBeans 19 ](https://netbeans.apache.org/download/nb19/) 

***


###    2.2. Ejecutamos el instalador y seguimos los siguientes pasos:

 <p align="center">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/7.PNG" width="508" height="385">
    </p>

`Una vez abierto le damos click en next`

***

 <p align="center">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/8.PNG" width="508" height="385">
    </p>

`Aceptamos los términos de la licencia y le damos click en next`

***

 <p align="center">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/9.PNG" width="508" height="385">
    </p>

`Primero, seleccionamos la carpeta de instalación del IDE. Luego, buscamos la carpeta del JDK previamente instalado.`

***

 <p align="center">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/9.1.PNG" width="400" height="425">
	   <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/12.PNG" width="400" height="425">
    </p>

`Le damos click en instalar si deseamos que la aplicación este pendiente de actualizaciones, caso contrario desmarcamos el casillero y esperamos a que finalice`

***

 <p align="center">
       <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/11.PNG" width="508" height="385">
    </p>

`Una vez que termine la instalación podemos salir en "Finish"`

***

</details>

   
<details>
	<summary><h2> 3. Primer programa en NetBeans</h2></summary>
	
  ### 3.1. "Hello word" usando JAVA
  
  <p align="center">
           <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/13.png" width="400" height="425">
		   <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/imagen_2023-10-15_133357953.png" width="400" height="425">
		</p>
		
`Primero, abriremos el Netbeans y crearemos un nuevo proyecto`

***

<p align="center">
           <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/17.PNG" width="550" height="400">
        </p>

`Le daremos un nombre y una dirección dentro de nuestro almacenamiento para guardarlo.`

***



`Una vez hecho lo anterior crearemos nuestro primer ¨Hola mundo¨ en java. Para ello escribiremos el siguiente comando "System.out.println(¨Texto¨);" dentro de " public static void main(String[] args)". Una vez realizado aplastaremos la tecla F6 de nuestro teclado para hacer correr nuestro primer programa.`
 
<p align="center">
 <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/carbon%20(2).png" width="400" height="150">    
        </p>
<p align="center">
 <img src="https://github.com/JU4NSCV/APEB1-TALLER-1/blob/main/imagen_2023-10-12_221525848.png" width="800" height="500">
</p>

> [!NOTE]  
> No olvidar `;` al final de cada línea de código en Java

</details>

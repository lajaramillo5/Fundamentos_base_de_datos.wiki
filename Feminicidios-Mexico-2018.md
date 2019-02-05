# Manejo y Visualización de Datos con Base De Datos Sql y noSql
## Introduccion
Para la realización de este proyecto nos basaremos en los datos recogidos en la investigación de los feminicidios del pais Mexico del año 2018 para su posterior presentación y manejo de datos con las bases de datos  que  mencionaremos .
## Marco Teórico
### Sql
Una base de datos es relacional cuando esta cumple con el modelo relacional, que se refiere a la relación que existe entre las distintas entidades o tablas de la base. 
### NoSql
Las bases de datos NoSQL están diseñadas específicamente para modelos de datos específicos y tienen esquemas flexibles para crear aplicaciones modernas. 
### MongoDB

MongoDB es una base de datos orientada a documentos. 
### Neo4j

Neo4j es un software libre de Base de datos orientada a grafos, 
## Metodología empleada 
### Base de datos Sql
Para la base de datos Sql hemos utilizado  oracle la cual nos ha resultado un poco facil de usar ya que ya tenemos practica en este tipo de base,
para ello lo primero que hemos hecho es realizar una normalizacion de nuestra tabla general de Feminicidios Mexico.
De la  cual hemos tenido resultado 12 tablas las cuales ya tienen su relación ,clave primaria asignada y claves foráneas.
Hemos utilizado datamodeler que es una extencion de oracle para poder realizar el ingreso de nuestras tablas , posteriormente con ello obtener nuestro modelado
[modelado](https://github.com/lajaramillo5/Fundamentos_base_de_datos/blob/master/moodelorelaicional.dmd)

 y generacion de nuestro script el cual nos servirá para usarlo en nuestra base de datos.

[script sql](https://github.com/lajaramillo5/Fundamentos_base_de_datos/blob/master/feminicidio.sql)

Para la creación de los insert hemos utilizado la función de concatenar que es una  de las muchas funciones con la cuales cuenta Excel que es donde tenemos nuestras 12 tablas relacionadas.
Una vez hecho esto podemos realizar diferente tipos de consultas que contenga nuestra base como veremos en los resultados.
### Base de datos NoSql
#### Neo4j

Para elaborar bases de datos NoSQL hemos trabajado en Neo4j que es una base de datos orientada a grafos. Para la inserción de datos en Neo4j hemos tomado datos de la tabla general Feminicidios México, ya que aquí los datos ingresados no deben estar relacionados.
Para subir datos en Neo4j con la ayuda de Neo4j/browser se procede a subir la información en formato JSON, con la siguiente estructura:

[neo4j.json](https://github.com/lajaramillo5/Fundamentos_base_de_datos/blob/master/feminicidios_Neo4j.json)

# Grafos mediante Neo4j
Mediante los Node Labels, las etiquetas que se generan nos permite visualizar los resultados siguientes:

* Etiqueta-Victima:

![](https://scontent.fgye7-1.fna.fbcdn.net/v/t1.15752-9/51174258_2198647750400565_6452946826164174848_n.png?_nc_cat=104&_nc_ht=scontent.fgye7-1.fna&oh=ac054e8b57637dc252f34780f5b1fd6e&oe=5CFE7BF2)


* Etiqueta-Noticia: 

![](https://scontent.fgye7-1.fna.fbcdn.net/v/t1.15752-9/51249704_551894128657658_5251767000299995136_n.png?_nc_cat=104&_nc_ht=scontent.fgye7-1.fna&oh=32c24e14fffcb7e53b225b6eb248d864&oe=5CE5A059)

Con todas las etiquetas de Node Labels tendremos el mismo resultado que se muestra anteriormente.

Mientras las relationship Types, son las relaciones las cuales nos permite visualizar los resultados siguientes:

* Relación-Victima-Agresor:

![](https://scontent.fgye7-1.fna.fbcdn.net/v/t1.15752-9/51648877_782045898840732_8837196602260062208_n.png?_nc_cat=103&_nc_ht=scontent.fgye7-1.fna&oh=59a5cad890a7eb3164c56b88d4e81867&oe=5CB6EE87)



* Relación-Victima-Año:

![](https://scontent.fgye7-1.fna.fbcdn.net/v/t1.15752-9/51439060_398908847527379_2891400811487690752_n.png?_nc_cat=105&_nc_ht=scontent.fgye7-1.fna&oh=e3e89829bf958719e2249d6df6efefb3&oe=5CBCAB3E)

Con todas las etiquetas de relationship Types tendremos el mismo resultado que se muestra anteriormente.

#### Mongodb
Para la elaboración de la base de datos NoSQL  lo hemos hecho de dos maneras para la subida de archivos .
Por medio de la herramienta Compass y por medio de consola.
Para la utilización de Compass lo primero que debemos hacer es iniciar  el servidor de mongo de la siguiente manera.

`C:\Users\lenovo>mongod`

El cual nos inializa nuestro servido ,posteriormente procedemos iniciar Compass

![](https://scontent.fuio13-1.fna.fbcdn.net/v/t1.15752-9/51311688_374203596463676_6490151215861596160_n.png?_nc_cat=109&_nc_ht=scontent.fuio13-1.fna&oh=8af05ef3870250e3ebb43995e2a4256e&oe=5CBCAD3C)

Utilizaremos el Hostname y Port que nos viene por defecto ,nos conectamos de ahí accedemos a nuestra base de datos que ya deberíamos tener creada.
Una vez ahí podemos crear nuestra colección la cual obtendrá nuestros documentos.
La creación del esquema es muy sencilla y se crea un id por defecto como veremos a continuación.
![Esquema_De_Compass](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/51214145_355531355285338_1615332578640789504_n.png?_nc_cat=101&_nc_ht=scontent.floh1-1.fna&oh=b38fecb9ff36a3cfd82072b2af82c04a&oe=5CEB3E4D)

A lado derecho podremos escoger entre los diferentes tipos de datos que nos brindan.

![Tipos_De_Datos](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/50803445_598402503922063_1608712522209165312_n.png?_nc_cat=106&_nc_ht=scontent.floh1-1.fna&oh=39a05bf9b6aafc1ca3b2217bfd87a3d2&oe=5CEFC4EC)

y se nos presentaría asi una vez ingresados los datos.
* En lista
![](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/51212042_322073951983706_3405383129802735616_n.png?_nc_cat=103&_nc_ht=scontent.floh1-1.fna&oh=3624343d639dc4db8f05d349f22dea04&oe=5CB78AE6)

* En tablas
![](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/50916936_1035815589960046_7107114626457796608_n.png?_nc_cat=104&_nc_ht=scontent.floh1-1.fna&oh=722a976ce7e09368e6ce9ea4fbc79c0f&oe=5CF0C926)
La manera de subir los archivos por consola es de la siguiente manera solamente  podemos subir archivos .Json.


`cd C:\Program Files\MongoDB\Server\4.0\bin`

una vez estemos dentro de nuestro servidor pondremos el siguiente comando para subir

`C:\Program Files\MongoDB\Server\4.0\bin>mongoimport.exe --db Feminicidios --collection Mexico2018 C:\Users\lenovo\OneDrive\universidad\fundamentos de  base de datos\Fundamentos_base_de_datos-master\Fundamentos_base_de_datos\feminicidios_Mongodb.json `

* db deberemos poner el nombre de nuestra base de datos
* collection el nombre de  nuestra colección
* después la dirección de nuestro archivo .json

Nuestro archivo.json debera tener el siguiente formato para que funcione correctamente

[Mongodb.json](https://github.com/lajaramillo5/Fundamentos_base_de_datos/blob/master/feminicidios_modgodb.json)

una vez ejecutado obtendremos el siguiente resultado

![](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/51393310_352617888663852_3599040310371418112_n.png?_nc_cat=100&_nc_ht=scontent.floh1-1.fna&oh=23aa2768de8d7e88bfd0b4af8352c81c&oe=5CF43623) 

Para buscar información en nuestra base lo podemos hacer de dos maneras
* seleccionando un dato en nuestro esquema
 
![](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/51223894_376348906476891_1337994450005131264_n.png?_nc_cat=109&_nc_ht=scontent.floh1-1.fna&oh=658aff97a14c83a338c4733a482bcf99&oe=5CB9E8B5)

* escribiendo en nuestro filtro
![](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/51403745_325378461661407_6504961779221659648_n.png?_nc_cat=106&_nc_ht=scontent.floh1-1.fna&oh=97eeddd69911d95e4a620f018529aabd&oe=5D014678)

También podremos observar las  estadística en cada apartado

![](https://scontent.floh1-1.fna.fbcdn.net/v/t1.15752-9/51287917_347887805806204_3493007403308285952_n.png?_nc_cat=102&_nc_ht=scontent.floh1-1.fna&oh=b179eda01d898524290cd7ca82d0bb73&oe=5CBEA6F2)






## Resultados
 ### Neo4j
Resultado de todos los datos ingresados con sus respectivas relaciones:
![](https://scontent.fuio13-1.fna.fbcdn.net/v/t1.15752-9/50117230_2515368431837561_4179026041118916608_n.png?_nc_cat=106&_nc_ht=scontent.fuio13-1.fna&oh=7b0083f90c65e5b9172a0111fb1ab9f7&oe=5CFB3C8D)

## Conclusión
* La diferencia entre No Sql y Sql es notable y la diferencia a la hora de trabajar entre ellas es muy diferente.
* El uso de Neoa4j se nos hizo mas interesante ya que su representación de grafos es mas llamativa.
* El uso de Mongodb fue mas fácil de usar ya que al trabajar primero en Neo4j comprendimos mejor su funcionamiento.



## Bibliografía
   *  https://devcode.la/blog/que-es-sql/
   *  https://es.wikipedia.org/wiki/Neo4j
   *  https://bbvaopen4u.com/es/actualidad/neo4j-que-es-y-para-que-sirve-una-base-de-datos-orientada-grafos
   *  https://blogs.oracle.com/spain/qu-es-una-base-de-datos-nosql
   *  https://aws.amazon.com/es/nosql/
   *  https://m.genbeta.com/desarrollo/mongodb-que-es-como-funciona-y-cuando-podemos-usarlo-o-no
   *  https://neo4j.com/
   *  https://www.mongodb.com/es
   *  https://www.mongodb.com/products/compass
   *  https://www.youtube.com/watch?v=klVetXgti2M
   *  https://www.youtube.com/watch?v=c8n6JsQuX2A
   *  https://www.youtube.com/watch?v=6Fv8srTgrsU

 


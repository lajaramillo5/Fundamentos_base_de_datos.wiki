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
Hemos utilizado datamodeler que es una extencion de oracle para poder realizar el ingreso de nuestras tablas , posteriormente con ello obtener nuestro modelado y generacion de nuestro script el cual nos servirá para usarlo en nuestra base de datos.
Para la creación de los insert hemos utilizado la función de concatenar que es una  de las muchas funciones con la cuales cuenta Excel que es donde tenemos nuestras 12 tablas relacionadas.
Una vez hecho esto podemos realizar diferente tipos de consultas que contenga nuestra base como veremos en los resultados.
### Base de datos NoSql
#### Neo4j
Para elaborar bases de datos NoSQL hemos trabajado en Neo4j que es una base de datos orientada a grafos. Para la inserción de datos en Neo4j hemos tomado datos de la tabla general Feminicidios México, ya que aquí los datos ingresados no deben estar relacionados.
Para subir datos en Neo4j con la ayuda de Neo4j/browser se procede a subir la información en formato JSON, con la siguiente estructura:

![](https://scontent.fuio13-1.fna.fbcdn.net/v/t1.15752-9/51003802_2766255900266575_2458458929705779200_n.png?_nc_cat=108&_nc_ht=scontent.fuio13-1.fna&oh=5632d19c7f49d817346a8f763579ca19&oe=5CF7F5EA)


#### Mongodb
Para la elaboración de la base de datos NoSQL  lo hemos hecho de dos maneras para la subida de archivos .
Por medio de la herramienta Compass y por medio de consola.
Para la utilización de Compass lo primero que debemos hacer es iniciar  el servidor de mongo de la siguiente manera.

`C:\Users\lenovo>mongod`

El cual nos inializa nuestro servido ,posteriormente procedemos iniciar Compass

![](https://scontent.fuio13-1.fna.fbcdn.net/v/t1.15752-9/51311688_374203596463676_6490151215861596160_n.png?_nc_cat=109&_nc_ht=scontent.fuio13-1.fna&oh=8af05ef3870250e3ebb43995e2a4256e&oe=5CBCAD3C)

Utilizaremos el Hostname y Port que nos viene por defecto ,nos conectamos de ahi accedemos a nuestra base de datos que ya deberíamos tener creada.

## Resultados
 ### Neo4j![](https://scontent.fuio13-1.fna.fbcdn.net/v/t1.15752-9/50981744_389427518477850_3327634330435452928_n.png?_nc_cat=107&_nc_ht=scontent.fuio13-1.fna&oh=a3e72c0f1240d1163a75fd1dbd6545ec&oe=5CF2B530)

## Conclusión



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

 


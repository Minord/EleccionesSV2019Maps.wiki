# Diseño de Sistema General Mapa Web Elecciones 2019 El Salvador 


### Indice de Contenido
1. [Definiciones y Acronimos](#def)
2. [Resumen](#resu)
3. [Objetivos](#obj)
4. [Asunciones](#asun)
5. [Limitaciones](#lim)
6. [Fuera de Alcance](#out)
7. [Casos de Uso](#casos)
8. [Tecnologías](#tec)
9. [Propuesta](#prop)
    * Datos Utilizados
    * Diagrama Entidad Relación
    * Map Api
    * Estructura
10. [Fuentes y Bibliográfica](#source)

### Definiciones y Acronimos <a name="def"></a>

* SIG o GIS: Sistemas de Información Geográfica. 
* Geocode: El proceso obtener en función de una dirección en texto un punto georeferenciado.

### Resumen <a name="resu"></a>

Lo que pretende este sistema es presentar mapas que representen el resultado de las elecciones de diferentes formas por ejemplo Solido Por Mayoria, Coloreado ponderado por poblacion, Municipio o Departamento escalado por población, Coloreado Bicromatico, Mapa detallado por departamento. Poder generar una estadística seleccionando un área geográfica determina por un polígono.

#### Actores:
* **Gobierno:** Fuente de datos.
* **Periodistas:** Cliente
* **Votantes:** Cliente

### Objetivos <a name="obj"></a>

* Explorar diferentes formas de visualizar los resultados de las elecciones para futuros mapas
* Aprender ha utilizar OpenLayers
* Realizar servicios de WebMapping desde Python
* Utilizar PostGis para modificar los datos base

### Asunciones <a name="asun"></a>

* El sistema no es para producción.
* El geocoding de los centros de votación es exacto.
* 

### Limitaciones <a name="lim"></a>
 
### Fuera de Alcance <a name="out"></a>

### Casos de Uso <a name="casos"></a>

### Tecnologías <a name="tec"></a>

* **Python :** Lenguaje de Propósito General.
* **OpenLayers :** Librería Web Para Web Mapping.
* **HTML, CSS, JS:** Tecnologias Web basicas
* **Flask :** Mini Framework Web para python.
* **Postgres :** Base de Datos Relacional.
* **PostGis :** Extensión para Base de Datos Espacial.

**Otros programas:** Excel, QGis, VSC, Git, drawio.


### Propuesta <a name="prop"></a>

#### Diagrama Entidad Relacion

![image](https://user-images.githubusercontent.com/14005013/80815671-54f0be80-8b8b-11ea-85f9-388ef95bd5ec.png)



### Fuentes y Bibliográfica <a name="source"></a>

* Pagina TSE seccion [Elecciones 2019](https://www.tse.gob.sv/elecci%C3%B3n-2019/inicio).
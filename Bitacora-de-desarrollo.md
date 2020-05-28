# 27 de Mayo 2020

### Avanze:
En este punto se ha podido unir la mayoria de partes de las que se compondra el projecto, la base de datos, la aplicacion flask, se sabe usar jinja2 y html, css, js basico. 

Se ha adoptado la libreria de snaql que es bastante basica que es un archivo sql tipo template para almacenar las **queries** que se hagan a la base de datos que resulten muy grandes, complejas o dinamicas. Para que quede mejor documentado y mas comprensible en un archivo SQL dedicado.

Tambien se ha optado por contruir las geojson directamente en la base de datos con las funcionalidades json que postgreSQL posee que hacen bastante sensillo poder hacer eso.

### Problemas:

Un punto importante es que los vectores extraidos de el CRN con los departamentos, municipios y cantones tienen una definicion inesesaria que hace lento el descargarlos y renderizarlo en OpenLayers.
# 27 de Mayo 2020

### Avanze:
En este punto se ha podido unir la mayoria de partes de las que se compondra el projecto, la base de datos, la aplicacion flask, se sabe usar jinja2 y html, css, js basico. 

![image](https://user-images.githubusercontent.com/14005013/83088636-84430000-a051-11ea-86ee-2d0dd20203f3.png)

Se ha adoptado la libreria de [snaql](https://semirook.gitbooks.io/snaql/content/) que es bastante basica que es un archivo sql tipo template para almacenar las **queries** que se hagan a la base de datos que resulten muy grandes, complejas o dinamicas. Para que quede mejor documentado y mas comprensible en un archivo SQL dedicado.

Tambien se ha optado por contruir las geojson directamente en la base de datos con las [funcionalidades json](https://www.postgresql.org/docs/9.3/functions-json.html) que postgreSQL posee que hacen bastante sensillo poder hacer eso.

**Ejemplo:**
``` SQL
{% sql 'departamentos_geojson', note='This query return a geojson' %}
-- Make a row of the top level geo json
SELECT row_to_json(result_s1) FROM
(
     -- features is an array of departamentos features geojson
	SELECT 'FeatureCollection' as type, (array_agg(row_to_json(result_f))) as features
	FROM (
        --  create a featues as json
		SELECT 'Feature' as type, -- type prop
		json_build_object ('cod_dep', cod_dep, 'nombre', nombre) as properties, -- properties prop
		cast(ST_AsGeoJson(ST_Simplify(pos_geom, 0)) as json) as geometry -- geometry in geojson
		FROM departamentos
	) AS result_f
) AS result_s1;
{% endsql %}
```

### Problemas:

Un punto importante es que los vectores extraidos de el CRN con los departamentos, municipios y cantones tienen una definicion inesesaria que hace lento el **descargarlos y renderizarlo** en OpenLayers.
Se propone como solucion el hacer que se simplifiquen los vectores antes de ser enviasdos. El problema es que se nesesitarian de metodos especiales para poder mantener topograficamente correctos los limites. v.generalize de GRASS puede hacer esto mismo. Tambien ST_Simplify() con TopoGeom puede hacer esto pero no se trata como elementos si no como un todo. Tanto tambien hay que mantener alineados las capas de cantones, municipios y departamentos. Esto parece ser tecnicamente dificil de lograr en vuelo, pero de no haber una mejor opcion de bajara la definicion de los vectores manualmente.
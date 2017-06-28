## 1 Quin anàlisis o visualització contesta la pregunta?

Un mapa coroplètic del tramer de Girona amb colors per trobar la concentració per carrers dels pisos turístics.

## 2 Quines dades necessito i on les trobo?

El tramer s'obté de l'opendata de la ciutat de Girona en format .shp. Les dades de quants carres existeixen es fan a partir del registre d'allotjaments turístics de la Generalitat. Es troben els pisos on es repeteix el carrer i es sumen. 

## 3 Quines eines necessito preparar les dades? Quins passos he de seguir?


L'anàlisi de dades es farà amb gestors com Excel i LibreOffice. En primer lloc obtindrem el nombre d'habitatges d'ús turístic a cada carrer. 

> =CONTAR.SI($F2:$F343;V2)

on V es la columna dels noms de carrer únics i F la columna amb tots els casos de carrers.

Així podrem saber quantes vegades es repeteixen cada grup de coordenades (X,Y) i per tant el nombre d'habitatges turístics en una determinad carrer. 

## 4 Quines eines faig servir per les visualitzacions? Quins passos he de seguir?

Un cop obtingut un llistat de carrers i el nombre de pisos a cada una, farem una visualització amb CARTO. 

Farem una capa amb el .zip que ens hem baixat del Open Data de l'Ajuntament. I una capa nova amb la base de dades de les adreces amb el nombre de pisos a cadascuna. 

Farem servir les eines d'anàlisi de CARTO, Intersect second Layer. Des de la capa del open data, escollirem la capa amb les dades dels pisos i així aconseguim que ens aïlli els carrers amb pisos registrats on coincideixen les coordenades de les dues bases de dades. El que ens permetrà pintar-les d'un color diferent. 
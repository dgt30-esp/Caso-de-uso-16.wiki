El **Servicio de publicación de Zonas de Bajas Emisiones** está dedicado a la gestión de información relacionada con las ZBE por parte de los Ayuntamientos.

El objetivo de este servicio es recopilar alfanumérica y geométrica de las ZBE recibida desde los Ayuntamientos que las gestionan, y publicar dicha información en un formato estandarizado.

Tanto la funcionalidad de publicación como de suscripción requieren de certificados de acceso distintos que deben ser solicitados y suministrados por DGT 3.0. Estos certificados, de no haber sido solicitados ya, se deberán solicitar a *soporte@cmobility30.es*. 

A continuación se muestran las URLs con las que se accede a cada funcionalidad:

| Modo        | URL                                   | Descripción                                                         |
| ----------- | ------------------------------------- | ------------------------------------------------------------------- |
| Publicación | https://pre.cmobility30.es/zbe | Endpoint del entorno de integración de clientes para la publicación |


A continuación se describen las funcionalidades.

## Publicación

Este caso de uso dispone de una API REST para la publicación (envío) de los datos por parte de las empresas que así lo deseen. En los siguientes apartados se pueden encontrar los detalles de esta:

- Los detalles generales para realizar una petición:

> [General · (cmobility30.es)](https://github.com/dgt30-esp/General/wiki)


### Información relativa a los atributos de la ZBE
Ejemplo de la zona ficticia de Pamplona
```json
{

  "type": "Feature",
   "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
        [
          -1.6586944021737509,
          42.817931931702304
        ],
        [
          -1.6651505010806034,
          42.81523032197569
        ],
        [
          -1.6659737620147723,
          42.814403923662184
        ],
        [
          -1.6639806039635516,
          42.81348215866973
        ],
        [
          -1.6631573430284732,
          42.81427678448003
        ],
        [
          -1.6612075144992389,
          42.813005378282725
        ],
        [
          -1.660340924042174,
          42.813927150381375
        ],
        [
          -1.657567834578714,
          42.814689985867005
        ],
        [
          -1.6547514155924148,
          42.81507140008085
        ],
        [
          -1.6551847108209188,
          42.81672416782487
        ],
        [
          -1.6581744478986309,
          42.81726448615976
        ],
        [
          -1.6586944021737509,
          42.817931931702304
        ]
      ]
    ]
   },
    "properties": {
      "name": "Pamplona ejemplo topologia correcta",
      "city_ine": [31201],
      "excluded": false
    } 

}
```

Atributo|Descripción
--|--
Type|Tipo de geometría
name|Nombre de la entidad que gestiona la ZBE. Puede ser un Ayuntamiento o entidad, como el Área Metropolitana de XXXXXX
city_ine|Array con los códigos INE de los municipios que gestiona *
excluded|Indica si la geometría está exlcluida de la ZBE, al estar dentro de ella pero permitirse el tráfico

\* **Nota: El array city_ine debe contener solo un único código INE.**


### Información relativa a la información sobre la restricción 
```json
{
   "name": "Madrid",
   "city_ine": [28079,28002],
   "affected_labels": [1,4,2],
   "access_conditions": "Condiciones ejemplo",
   "information_url": "https://www.ayto.es/infoxxxxx",
   "timetable":[[“L”,"08:00:00", "16:00:00"], [“F”,"18:00:00", "20:00:00"]],
   "start_time": "2021-10-17T20:58:38Z"
}
```
Atributo| Descripción
--|--
name|Nombre de la entidad que gestiona la ZBE. Puede ser un Ayuntamiento o entidad, como el Área Metropolitana de XXXXXX
city_ine|Array con los códigos INE de los municipios que gestiona *
affected_labels|Tipo de vehiculos etiquetas medioambientales afectadas
access_conditions|Condiciones de acceso a la ZBE
information_url|URL donde se describe información de la ZBE
timetable|Horario de aplicación de la ZBE. Este puede ser diferente para Laborables “L”, o Festivos “F”
start_time|Fecha prevista de entrada en vigor

\* **Nota: El array city_ine debe contener solo un único código INE.**

## Errores

Como se ha indicado anteriormente, todas las respuestas HTTP que no sean **200 – OK**, se pueden considerar **inválidas**. El formato de la respuesta de error es como el siguiente ejemplo:

```json
{
    "status": 401,
    "code": 1,
    "message": "User not found or valid"
}
```

Estos errores tendrán tres categorías principales:

#### Error de Autentificación

- HTTP Status: **401 - Unauthorized**
  
  | Code | Message                 |
  | ---- | ----------------------- |
  | 1    | User not found or valid |

#### Error de Cliente

- HTTP Status: **400 - Bad Request**
  
  | Code | Message                                                             |
  | ---- | ------------------------------------------------------------------- |
  | 0    | Authenticate                                                        |
  | 1    | Incorrect token received                                            |
  | 2    | Expired token received                                              |
  | 3    | There is an error with the token provided. Please request a new one |
  | 4    | No token received                                                   |
  | 5    | Required request body is missing                                    |
  | 6   | Missing request header                                              |
  | 7   | Access denied role                                                  |

En el caso de obtener un *error 3 - Missing required property* la respuesta obtenida tendrá un valor en el *message* que nos indicará los campos que faltan por enviar:

```json
{
    "status": 400,
    "code": 0,
    "message": "Authenticate"
}
```

#### Error de Servidor

- HTTP Status: **500 - Internal Server Error**
  
  | Code | Message        |
  | ---- | -------------- |
  | 13   | Internal error |

## Métodos

Los métodos de acceso al API REST de la aplicación son los siguienes:

### Creación o actualización de los atributos de una ZBE

Tanto para la creación como para la actualización de los atributos de una ZBE. Si la ZBE es nueva, se creará, y su ya existe, se actualizarán sus valores.

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/zbeattr

- Body:
  
```json
{
 "type": "Feature",
 "geometry": {
   "type": "Polygon",
   "coordinates": [
       [ [100.0, 0.0], [101.0, 0.0], [101.0, 1.0],
       [100.0, 1.0], [100.0, 0.0] ]
       ]
 },
 "properties": {
   "name": "Madrid",
   "city_ine": [28079,28002],
   "excluded": false
 }
}
```
Atributo| Descripción
--|--
name|Nombre de la entidad que gestiona la ZBE. Puede ser un Ayuntamiento o entidad, como el Área Metropolitana de XXXXXX
city_ine|Array con los códigos INE de los municipios que gestiona *
affected_labels|Tipo de vehiculos etiquetas medioambientales afectadas
access_conditions|Condiciones de acceso a la ZBE
information_url|URL donde se describe información de la ZBE
timetable|Horario de aplicación de la ZBE. Este puede ser diferente para Laborables “L”, o Festivos “F”
start_time|Fecha prevista de entrada en vigor

\* **Nota: El array city_ine debe contener solo un único código INE.**

### Borrado de los atributos de una ZBE

Borra los atributos de una ZBE. Solo el creador puede eliminarlos.

Información sobre el ***endpoint***:

- Method: DEL

- URL: {baseUrl}/v1/zbeattr

- Body:
  
```json
{
 "type": "Feature",
 "geometry": {
   "type": "Polygon",
   "coordinates": [
       [ [100.0, 0.0], [101.0, 0.0], [101.0, 1.0],
       [100.0, 1.0], [100.0, 0.0] ]
       ]
 },
 "properties": {
   "name": "Madrid",
   "city_ine": [28079,28002],
   "excluded": false
 }
}
```

### Listar las ZBE disponibles

Lista las ZBEs disponibles en el sistema.

Información sobre el ***endpoint***:

- Method: GET

- URL: {baseUrl}/v1/listzbe

- Body:
  
```json
{
 "ts": "2022-06-10T13:15:05Z",
 "zbes": [
        {
        "name": "Madrid",
        "city_ine": [28079,28002],
        "excluded": false
        },
        {
        "name": "Barcelona",
        "city_ine": [08001,08002],
        "excluded": false
        }
 ]
}
```
Atributo| Descripción
--|--
ts|Instante UTC de la generación del listado
zbes|Array con los atributos de las ZBE disponibles

### Obtener atributos de una ZBE

Devuelve los atributos de la ZBE solicitada.

Información sobre el ***endpoint***:

- Method: GET

- URL: {baseUrl}/v1/zbeattr/{ine_cod}

- Body:


### Creación o actualización de información de restricción de una ZBE

Tanto para la creación como para la actualización de la información de restrición de una ZBE. Si con nuevos, se creará, y su ya existe, se actualizarán sus valores.

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/zberestric

- Body:
  
```json
{
   "name": "Madrid",
   "city_ine": [28079,28002],
   "affected_labels": [1,4,2],
   "access_conditions": "Condiciones ejemplo",
   "information_url": "https://www.ayto.es/infoxxxxx",
   "timetable":[[“L”,"08:00:00", "16:00:00"], [“F”,"18:00:00", "20:00:00"]],
   "start_time": "2021-10-17T20:58:38Z"
}
```
Atributo| Descripción
--|--
name|Nombre de la entidad que gestiona la ZBE. Puede ser un Ayuntamiento o entidad, como el Área Metropolitana de XXXXXX. El nombre debe ser el mismo que el descrito en la información de la ZBE al ser creado a través del endpoint "{baseUrl}/v1/zbeattr" .
city_ine|Array con los códigos INE de los municipios que gestiona *
affected_labels|Tipo de vehiculos etiquetas medioambientales afectadas
access_conditions|Condiciones de acceso a la ZBE
information_url|URL donde se describe información de la ZBE
timetable|Horario de aplicación de la ZBE. Este puede ser diferente para Laborables “L”, o Festivos “F”. Debe estar construido como un Array de Arrays
start_time|Fecha prevista de entrada en vigor

\* **Nota: El array city_ine debe contener solo un único código INE.**

### Obtención de información de restricción de una ZBE

Devuelve la última información de restricción de una ZBE.

Información sobre el ***endpoint***:

- Method: GET

- URL: {baseUrl}/v1/getzberestric/{ine_cod}

- Body:


Se devuelven todas las restricciones para esa ZBE

- Body:
  
```json
{
    "name": "Madrid",
    "city_ine": [28079,28002],
    "restrictions": [
                {
                "affected_labels": [1,4,2],
                "access_conditions": "Condiciones ejemplo",
                "information_url": "https://www.ayto.es/infoxxxxx",
                "timetable":[[“L”,"08:00:00", "16:00:00"], [“F”,"18:00:00", "20:00:00"]],
                "start_time": "2021-10-17T20:58:38Z"
                },
                {"affected_labels": [3,5],
                "access_conditions": "Condiciones ejemplo",
                "information_url": "https://www.ayto.es/infoxxxxx",
                "timetable":[[“L”,"08:00:00", "23:59:59"], [“F”,"18:00:00", "20:00:00"]],
                "start_time": "2021-10-17T20:58:38Z"
                }

            ]
}
```

### Ejemplos utilizando curl

A continuación se muestran diferentes ejemplos de los métodos anteriores empleando curl:

* Solicitar token

`curl -s -X GET --cert vodafone.com.crt --key vodafone.com.key https://pre.cmobility30.es/zbe/v1/token -k`

* Obtener listado de ZBEs

`curl -s -X GET --cert vodafone.com.crt --key vodafone.com.key -H "Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJDTW9iaWxpdHkzLjAiLCJzdWIiOiJ2b2RhZm9uZS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX1VTRVIiXSwiaWF0IjoxNzMzMzAzNzY2LCJleHAiOjE3MzMzOTAxNjZ9.Kfu5O9Vyf_fuAoK5GCGHcBEa2l8dYopsAwFlmqD70j5x4C2z3sculeVZBlHHsDgO9C5nyFUbiZtc69nuTxnyqA" https://pre.cmobility30.es/zbe/v1/listzbe -k`

* Crear una ZBE

`curl -s -X POST --cert vodafone.com.crt --key vodafone.com.key -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJDTW9iaWxpdHkzLjAiLCJzdWIiOiJ2b2RhZm9uZS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX1VTRVIiXSwiaWF0IjoxNzMzMzAzNzY2LCJleHAiOjE3MzMzOTAxNjZ9.Kfu5O9Vyf_fuAoK5GCGHcBEa2l8dYopsAwFlmqD70j5x4C2z3sculeVZBlHHsDgO9C5nyFUbiZtc69nuTxnyqA" -d '{"type":"Feature","geometry":{"type":"Polygon","coordinates":[[[-4.428130,36.728192],[-4.427996,36.728186],[-4.428018,36.728001],[-4.428144,36.728011],[-4.428139,36.728071],[-4.428043,36.728064],[-4.428036,36.728150],[-4.428133,36.728157],[-4.428130,36.728192]]]},"properties":{"name":"TEST soporte Malaga ZBE","city_ine":[29010],"excluded":false}}' https://pre.cmobility30.es/zbe/v1/zbeattr -k`

* Crear una restricción de una ZBE

`curl -s -X POST --cert vodafone.com.crt --key vodafone.com.key -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJDTW9iaWxpdHkzLjAiLCJzdWIiOiJ2b2RhZm9uZS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX1VTRVIiXSwiaWF0IjoxNzMzMzAzNzY2LCJleHAiOjE3MzMzOTAxNjZ9.Kfu5O9Vyf_fuAoK5GCGHcBEa2l8dYopsAwFlmqD70j5x4C2z3sculeVZBlHHsDgO9C5nyFUbiZtc69nuTxnyqA" -d '{"name": "TEST soporte Malaga ZBE","city_ine": [29010],"affected_labels": [1, 2, 3, 4, 5],"access_conditions": "condiciones definidas por el ayuntamiento","information_url": "https://movilidad.malaga.eu/es/servicios/zona-bajas-emisiones/","timetable":[["L","00:00:00","23:59:59"],["F","00:00:00","23:59:59"]],"start_time": "2024-12-05T00:00:00Z"}' https://pre.cmobility30.es/zbe/v1/zberestric -k`

* Borrar una ZBE

`curl -s -X DELETE --cert vodafone.com.crt --key vodafone.com.key -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJDTW9iaWxpdHkzLjAiLCJzdWIiOiJ2b2RhZm9uZS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX1VTRVIiXSwiaWF0IjoxNzMzMzAzNzY2LCJleHAiOjE3MzMzOTAxNjZ9.Kfu5O9Vyf_fuAoK5GCGHcBEa2l8dYopsAwFlmqD70j5x4C2z3sculeVZBlHHsDgO9C5nyFUbiZtc69nuTxnyqA" -d '{"type":"Feature","geometry":{"type":"MultiPolygon","coordinates":[[[-4.428130,36.728192],[-4.427996,36.728186],[-4.428018,36.728001],[-4.428144,36.728011],[-4.428139,36.728071],[-4.428043,36.728064],[-4.428036,36.728150],[-4.428133,36.728157],[-4.428130,36.728192]]]},"properties":{"name":"TEST soporte Malaga ZBE","city_ine":[29010],"excluded":false}}' https://pre.cmobility30.es/zbe/v1/zbeattr -k`

## Tablas auxiliares

Para la decodificación de la información de los diferentes mensajes es necesario disponer de unas tablas auxiliares con la misma.

### Información sobre etiquetas

Devuelve la última información de las etiquetas que podrán ser afectadas.

Información sobre el ***endpoint***:

- Method: GET

- URL: {baseUrl}/v1/taux_labels

- Body:


Se devuelven todas las etiquetas con su identificador asociado

- Body:
  
```json
[
    {
        "id": 1,
        "descrip": "0"
    },
    {
        "id": 2,
        "descrip": "ECO"
    },
    {
        "id": 3,
        "descrip": "C"
    },
    {
        "id": 4,
        "descrip": "B"
    },
    {
        "id": 5,
        "descrip": "Sin distintivo"
    }
]
```

### Correspondencia de los códigos INE con los Municipios

Devuelve la última el código INE asociado a cada Municipio.

Información sobre el ***endpoint***:

- Method: GET

- URL: {baseUrl}/v1/taux_ine

- Body:


Se devuelven todas las etiquetas con su identificador asociado.

- Body:
  
```json
[
    {
        "id": 32003,
        "descrip": "A Arnoia"
    },
    {
        "id": 15007,
        "descrip": "A Baña"
    }

]
```

## Obtención de información en formato Datex II v.3.4

Toda la información ha sido generada en este formato para facilitar la integración del cliente


- Method: GET

- URL: {baseUrl}/v1/zbedatex/{ine_cod}

- Respuesta:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<payload xsi:type="conz:ControlledZoneTablePublication" xmlns:com="http://levelC/schema/3/common" xmlns:par="http://levelC/schema/3/parking" xmlns:loc="http://levelC/schema/3/locationReferencing" xmlns:tra="http://levelC/schema/3/trafficRegulation" xmlns:locex="http://levelC/schema/3/locationExtension" xmlns:conz="http://levelC/schema/3/controlledZone" xmlns:d2="http://levelC/schema/3/d2Payload" xmlns:ns3="http://levelC/schema/3/commonExtension" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <com:publicationTime>2023-08-31T07:56:26.423Z</com:publicationTime>
    <com:publicationCreator>
        <com:country>ES</com:country>
        <com:nationalIdentifier>DGT</com:nationalIdentifier>
    </com:publicationCreator>
    <conz:controlledZoneTable>
        <conz:controlledZone id="15001_A Coruña - Ciudad Vieja">
            <conz:name>
                <com:values>
                    <com:value lang="ES">A Coruña - Ciudad Vieja</com:value>
                </com:values>
            </conz:name>
            <conz:controlledZoneDescription>
                <com:values>
                    <com:value lang="ES">Permitido acceso a servicios públicos, emergencias y autorizados. Carga y descarga de 6h a 11h.</com:value>
                </com:values>
            </conz:controlledZoneDescription>
            <conz:controlledZoneRecordVersionTime>2023-08-11T09:15:56.111Z</conz:controlledZoneRecordVersionTime>
            <conz:urlForFurtherInformation>https://www.coruna.gal/mobilidade/gl/detalle-contenido/proxecto-piloto-de-zonas-de-baixas-emisions/contenido/1453823979361</conz:urlForFurtherInformation>
            <conz:status>active</conz:status>
            <conz:trafficRegulationOrder>
                <tra:trafficRegulation>
                    <tra:typeOfRegulation xsi:type="tra:AccessRestriction">
                        <tra:accessRestrictionType>noEntry</tra:accessRestrictionType>
                    </tra:typeOfRegulation>
                    <tra:condition xsi:type="tra:ConditionSet">
                        <tra:operator>and</tra:operator>
                        <tra:conditions xsi:type="tra:LocationCondition">
                            <tra:implementedLocation xsi:type="loc:LocationGroupByList">
                                <loc:locationContainedInGroup xsi:type="loc:AreaLocation">
                                    <loc:openlrAreaLocationReference xsi:type="loc:OpenlrPolygonLocationReference">
                                        <loc:openlrPolygonCorners>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370064</loc:latitude>
                                                <loc:longitude>-8.394828</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37001</loc:latitude>
                                                <loc:longitude>-8.394898</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369953</loc:latitude>
                                                <loc:longitude>-8.3949795</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370102</loc:latitude>
                                                <loc:longitude>-8.395345</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370026</loc:latitude>
                                                <loc:longitude>-8.395346</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36998</loc:latitude>
                                                <loc:longitude>-8.395224</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36997</loc:latitude>
                                                <loc:longitude>-8.395194</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369946</loc:latitude>
                                                <loc:longitude>-8.39514</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369896</loc:latitude>
                                                <loc:longitude>-8.39502</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369884</loc:latitude>
                                                <loc:longitude>-8.39499</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369877</loc:latitude>
                                                <loc:longitude>-8.395</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36985</loc:latitude>
                                                <loc:longitude>-8.395038</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36985</loc:latitude>
                                                <loc:longitude>-8.3950405</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369846</loc:latitude>
                                                <loc:longitude>-8.395042</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369797</loc:latitude>
                                                <loc:longitude>-8.395113</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36979</loc:latitude>
                                                <loc:longitude>-8.395125</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369785</loc:latitude>
                                                <loc:longitude>-8.395131</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369778</loc:latitude>
                                                <loc:longitude>-8.39514</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369774</loc:latitude>
                                                <loc:longitude>-8.395144</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36977</loc:latitude>
                                                <loc:longitude>-8.395149</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36977</loc:latitude>
                                                <loc:longitude>-8.39515</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36977</loc:latitude>
                                                <loc:longitude>-8.395152</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369762</loc:latitude>
                                                <loc:longitude>-8.395154</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369755</loc:latitude>
                                                <loc:longitude>-8.395154</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369755</loc:latitude>
                                                <loc:longitude>-8.395154</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369755</loc:latitude>
                                                <loc:longitude>-8.395154</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369747</loc:latitude>
                                                <loc:longitude>-8.395154</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369743</loc:latitude>
                                                <loc:longitude>-8.395153</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36974</loc:latitude>
                                                <loc:longitude>-8.395152</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369736</loc:latitude>
                                                <loc:longitude>-8.395149</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369728</loc:latitude>
                                                <loc:longitude>-8.395144</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36972</loc:latitude>
                                                <loc:longitude>-8.395141</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369717</loc:latitude>
                                                <loc:longitude>-8.395138</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36968</loc:latitude>
                                                <loc:longitude>-8.395114</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369675</loc:latitude>
                                                <loc:longitude>-8.395112</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3696</loc:latitude>
                                                <loc:longitude>-8.395061</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3696</loc:latitude>
                                                <loc:longitude>-8.39506</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36959</loc:latitude>
                                                <loc:longitude>-8.395055</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369587</loc:latitude>
                                                <loc:longitude>-8.39505</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36958</loc:latitude>
                                                <loc:longitude>-8.3950405</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369576</loc:latitude>
                                                <loc:longitude>-8.395038</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369568</loc:latitude>
                                                <loc:longitude>-8.395033</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369564</loc:latitude>
                                                <loc:longitude>-8.39504</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369564</loc:latitude>
                                                <loc:longitude>-8.395043</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369522</loc:latitude>
                                                <loc:longitude>-8.3950205</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369514</loc:latitude>
                                                <loc:longitude>-8.395018</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369503</loc:latitude>
                                                <loc:longitude>-8.39501</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369495</loc:latitude>
                                                <loc:longitude>-8.395006</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36948</loc:latitude>
                                                <loc:longitude>-8.394996</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36946</loc:latitude>
                                                <loc:longitude>-8.394986</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369457</loc:latitude>
                                                <loc:longitude>-8.394984</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36941</loc:latitude>
                                                <loc:longitude>-8.394955</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369385</loc:latitude>
                                                <loc:longitude>-8.394939</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369377</loc:latitude>
                                                <loc:longitude>-8.394935</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369366</loc:latitude>
                                                <loc:longitude>-8.394928</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36935</loc:latitude>
                                                <loc:longitude>-8.394918</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369335</loc:latitude>
                                                <loc:longitude>-8.39491</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369328</loc:latitude>
                                                <loc:longitude>-8.394904</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36932</loc:latitude>
                                                <loc:longitude>-8.394902</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369263</loc:latitude>
                                                <loc:longitude>-8.394867</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369175</loc:latitude>
                                                <loc:longitude>-8.394814</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369087</loc:latitude>
                                                <loc:longitude>-8.394754</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369045</loc:latitude>
                                                <loc:longitude>-8.394726</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369026</loc:latitude>
                                                <loc:longitude>-8.39471</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36895</loc:latitude>
                                                <loc:longitude>-8.394654</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368896</loc:latitude>
                                                <loc:longitude>-8.394595</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368862</loc:latitude>
                                                <loc:longitude>-8.394533</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368828</loc:latitude>
                                                <loc:longitude>-8.394468</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368763</loc:latitude>
                                                <loc:longitude>-8.394355</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368744</loc:latitude>
                                                <loc:longitude>-8.39432</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368736</loc:latitude>
                                                <loc:longitude>-8.394161</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368828</loc:latitude>
                                                <loc:longitude>-8.393924</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36883</loc:latitude>
                                                <loc:longitude>-8.393913</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368855</loc:latitude>
                                                <loc:longitude>-8.393853</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36886</loc:latitude>
                                                <loc:longitude>-8.393848</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368893</loc:latitude>
                                                <loc:longitude>-8.39376</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368954</loc:latitude>
                                                <loc:longitude>-8.393603</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368965</loc:latitude>
                                                <loc:longitude>-8.393573</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369045</loc:latitude>
                                                <loc:longitude>-8.393372</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369015</loc:latitude>
                                                <loc:longitude>-8.393351</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369015</loc:latitude>
                                                <loc:longitude>-8.393356</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36895</loc:latitude>
                                                <loc:longitude>-8.39331</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368965</loc:latitude>
                                                <loc:longitude>-8.393273</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36898</loc:latitude>
                                                <loc:longitude>-8.393236</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369026</loc:latitude>
                                                <loc:longitude>-8.393121</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369057</loc:latitude>
                                                <loc:longitude>-8.393036</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36905</loc:latitude>
                                                <loc:longitude>-8.393031</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36905</loc:latitude>
                                                <loc:longitude>-8.393029</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369045</loc:latitude>
                                                <loc:longitude>-8.393026</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369072</loc:latitude>
                                                <loc:longitude>-8.392956</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36909</loc:latitude>
                                                <loc:longitude>-8.392894</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36911</loc:latitude>
                                                <loc:longitude>-8.39284</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369118</loc:latitude>
                                                <loc:longitude>-8.39281</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36912</loc:latitude>
                                                <loc:longitude>-8.392778</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36913</loc:latitude>
                                                <loc:longitude>-8.392746</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369133</loc:latitude>
                                                <loc:longitude>-8.392697</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36914</loc:latitude>
                                                <loc:longitude>-8.392612</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36914</loc:latitude>
                                                <loc:longitude>-8.392592</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369144</loc:latitude>
                                                <loc:longitude>-8.392546</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36915</loc:latitude>
                                                <loc:longitude>-8.392508</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369156</loc:latitude>
                                                <loc:longitude>-8.3925085</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369156</loc:latitude>
                                                <loc:longitude>-8.392489</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369152</loc:latitude>
                                                <loc:longitude>-8.392307</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369152</loc:latitude>
                                                <loc:longitude>-8.392207</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369152</loc:latitude>
                                                <loc:longitude>-8.392197</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369152</loc:latitude>
                                                <loc:longitude>-8.392162</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36915</loc:latitude>
                                                <loc:longitude>-8.391926</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36915</loc:latitude>
                                                <loc:longitude>-8.391856</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369144</loc:latitude>
                                                <loc:longitude>-8.391856</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369144</loc:latitude>
                                                <loc:longitude>-8.391832</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369144</loc:latitude>
                                                <loc:longitude>-8.391824</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369083</loc:latitude>
                                                <loc:longitude>-8.391715</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369083</loc:latitude>
                                                <loc:longitude>-8.391712</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36908</loc:latitude>
                                                <loc:longitude>-8.391704</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369015</loc:latitude>
                                                <loc:longitude>-8.391584</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369007</loc:latitude>
                                                <loc:longitude>-8.391579</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369003</loc:latitude>
                                                <loc:longitude>-8.391574</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368927</loc:latitude>
                                                <loc:longitude>-8.391517</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368927</loc:latitude>
                                                <loc:longitude>-8.391514</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368942</loc:latitude>
                                                <loc:longitude>-8.391483</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368935</loc:latitude>
                                                <loc:longitude>-8.391478</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368908</loc:latitude>
                                                <loc:longitude>-8.391459</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368908</loc:latitude>
                                                <loc:longitude>-8.3914585</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36894</loc:latitude>
                                                <loc:longitude>-8.391392</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368942</loc:latitude>
                                                <loc:longitude>-8.391383</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368935</loc:latitude>
                                                <loc:longitude>-8.391376</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36886</loc:latitude>
                                                <loc:longitude>-8.391307</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368847</loc:latitude>
                                                <loc:longitude>-8.391298</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368767</loc:latitude>
                                                <loc:longitude>-8.391222</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36874</loc:latitude>
                                                <loc:longitude>-8.391197</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36868</loc:latitude>
                                                <loc:longitude>-8.391144</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36868</loc:latitude>
                                                <loc:longitude>-8.391145</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368675</loc:latitude>
                                                <loc:longitude>-8.3911495</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368675</loc:latitude>
                                                <loc:longitude>-8.391152</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36867</loc:latitude>
                                                <loc:longitude>-8.391159</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36867</loc:latitude>
                                                <loc:longitude>-8.391163</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368668</loc:latitude>
                                                <loc:longitude>-8.391167</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368668</loc:latitude>
                                                <loc:longitude>-8.39117</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368664</loc:latitude>
                                                <loc:longitude>-8.391172</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368664</loc:latitude>
                                                <loc:longitude>-8.391176</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36866</loc:latitude>
                                                <loc:longitude>-8.391179</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368652</loc:latitude>
                                                <loc:longitude>-8.391185</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36865</loc:latitude>
                                                <loc:longitude>-8.391188</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36865</loc:latitude>
                                                <loc:longitude>-8.39119</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36864</loc:latitude>
                                                <loc:longitude>-8.3911915</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368637</loc:latitude>
                                                <loc:longitude>-8.391193</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368633</loc:latitude>
                                                <loc:longitude>-8.391193</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36863</loc:latitude>
                                                <loc:longitude>-8.391194</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368626</loc:latitude>
                                                <loc:longitude>-8.391193</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36862</loc:latitude>
                                                <loc:longitude>-8.391193</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368618</loc:latitude>
                                                <loc:longitude>-8.391192</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368614</loc:latitude>
                                                <loc:longitude>-8.39119</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36861</loc:latitude>
                                                <loc:longitude>-8.391186</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368607</loc:latitude>
                                                <loc:longitude>-8.391182</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368603</loc:latitude>
                                                <loc:longitude>-8.391177</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3686</loc:latitude>
                                                <loc:longitude>-8.391176</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368595</loc:latitude>
                                                <loc:longitude>-8.391163</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368587</loc:latitude>
                                                <loc:longitude>-8.391145</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36858</loc:latitude>
                                                <loc:longitude>-8.391113</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368515</loc:latitude>
                                                <loc:longitude>-8.390948</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368515</loc:latitude>
                                                <loc:longitude>-8.390948</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36849</loc:latitude>
                                                <loc:longitude>-8.390888</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368492</loc:latitude>
                                                <loc:longitude>-8.390885</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368458</loc:latitude>
                                                <loc:longitude>-8.390791</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368443</loc:latitude>
                                                <loc:longitude>-8.390751</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36844</loc:latitude>
                                                <loc:longitude>-8.390739</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368435</loc:latitude>
                                                <loc:longitude>-8.390731</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36843</loc:latitude>
                                                <loc:longitude>-8.390725</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368427</loc:latitude>
                                                <loc:longitude>-8.390712</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368427</loc:latitude>
                                                <loc:longitude>-8.390704</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368427</loc:latitude>
                                                <loc:longitude>-8.3907</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368427</loc:latitude>
                                                <loc:longitude>-8.3906975</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368412</loc:latitude>
                                                <loc:longitude>-8.390698</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368412</loc:latitude>
                                                <loc:longitude>-8.390693</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368412</loc:latitude>
                                                <loc:longitude>-8.390686</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36841</loc:latitude>
                                                <loc:longitude>-8.39066</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36841</loc:latitude>
                                                <loc:longitude>-8.390649</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36841</loc:latitude>
                                                <loc:longitude>-8.390637</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36841</loc:latitude>
                                                <loc:longitude>-8.3906145</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36841</loc:latitude>
                                                <loc:longitude>-8.390592</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368412</loc:latitude>
                                                <loc:longitude>-8.39058</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368412</loc:latitude>
                                                <loc:longitude>-8.390577</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368412</loc:latitude>
                                                <loc:longitude>-8.390565</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368412</loc:latitude>
                                                <loc:longitude>-8.3905525</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368416</loc:latitude>
                                                <loc:longitude>-8.390547</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368416</loc:latitude>
                                                <loc:longitude>-8.39054</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36842</loc:latitude>
                                                <loc:longitude>-8.390526</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368423</loc:latitude>
                                                <loc:longitude>-8.3905115</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368427</loc:latitude>
                                                <loc:longitude>-8.390505</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368427</loc:latitude>
                                                <loc:longitude>-8.390497</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36843</loc:latitude>
                                                <loc:longitude>-8.3904915</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368435</loc:latitude>
                                                <loc:longitude>-8.390485</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368435</loc:latitude>
                                                <loc:longitude>-8.390479</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36844</loc:latitude>
                                                <loc:longitude>-8.390472</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368473</loc:latitude>
                                                <loc:longitude>-8.390415</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36848</loc:latitude>
                                                <loc:longitude>-8.390403</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368484</loc:latitude>
                                                <loc:longitude>-8.390396</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368492</loc:latitude>
                                                <loc:longitude>-8.390385</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368496</loc:latitude>
                                                <loc:longitude>-8.390379</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368504</loc:latitude>
                                                <loc:longitude>-8.390368</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36851</loc:latitude>
                                                <loc:longitude>-8.390362</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36851</loc:latitude>
                                                <loc:longitude>-8.390359</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36852</loc:latitude>
                                                <loc:longitude>-8.390351</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368526</loc:latitude>
                                                <loc:longitude>-8.390343</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36853</loc:latitude>
                                                <loc:longitude>-8.390338</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36854</loc:latitude>
                                                <loc:longitude>-8.390326</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368557</loc:latitude>
                                                <loc:longitude>-8.390309</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368565</loc:latitude>
                                                <loc:longitude>-8.390302</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368587</loc:latitude>
                                                <loc:longitude>-8.390279</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368595</loc:latitude>
                                                <loc:longitude>-8.39027</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368603</loc:latitude>
                                                <loc:longitude>-8.390264</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368607</loc:latitude>
                                                <loc:longitude>-8.390261</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368607</loc:latitude>
                                                <loc:longitude>-8.39026</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36861</loc:latitude>
                                                <loc:longitude>-8.390258</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36861</loc:latitude>
                                                <loc:longitude>-8.390256</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368618</loc:latitude>
                                                <loc:longitude>-8.390254</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36862</loc:latitude>
                                                <loc:longitude>-8.390253</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368626</loc:latitude>
                                                <loc:longitude>-8.390252</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368637</loc:latitude>
                                                <loc:longitude>-8.390251</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36864</loc:latitude>
                                                <loc:longitude>-8.390251</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36864</loc:latitude>
                                                <loc:longitude>-8.390251</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36865</loc:latitude>
                                                <loc:longitude>-8.390252</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36866</loc:latitude>
                                                <loc:longitude>-8.390253</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368668</loc:latitude>
                                                <loc:longitude>-8.390254</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36868</loc:latitude>
                                                <loc:longitude>-8.390257</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368683</loc:latitude>
                                                <loc:longitude>-8.390259</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368687</loc:latitude>
                                                <loc:longitude>-8.390261</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36874</loc:latitude>
                                                <loc:longitude>-8.390278</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368782</loc:latitude>
                                                <loc:longitude>-8.390295</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3688</loc:latitude>
                                                <loc:longitude>-8.390304</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36881</loc:latitude>
                                                <loc:longitude>-8.390308</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368816</loc:latitude>
                                                <loc:longitude>-8.390314</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368824</loc:latitude>
                                                <loc:longitude>-8.39032</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368828</loc:latitude>
                                                <loc:longitude>-8.390323</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36883</loc:latitude>
                                                <loc:longitude>-8.390326</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36884</loc:latitude>
                                                <loc:longitude>-8.390332</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368847</loc:latitude>
                                                <loc:longitude>-8.39034</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368862</loc:latitude>
                                                <loc:longitude>-8.390355</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368866</loc:latitude>
                                                <loc:longitude>-8.390359</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368893</loc:latitude>
                                                <loc:longitude>-8.390401</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368916</loc:latitude>
                                                <loc:longitude>-8.390427</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368927</loc:latitude>
                                                <loc:longitude>-8.390441</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36894</loc:latitude>
                                                <loc:longitude>-8.390454</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36895</loc:latitude>
                                                <loc:longitude>-8.390465</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36896</loc:latitude>
                                                <loc:longitude>-8.390475</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368965</loc:latitude>
                                                <loc:longitude>-8.390478</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368965</loc:latitude>
                                                <loc:longitude>-8.390479</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368973</loc:latitude>
                                                <loc:longitude>-8.390487</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.368973</loc:latitude>
                                                <loc:longitude>-8.390488</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36898</loc:latitude>
                                                <loc:longitude>-8.390492</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36898</loc:latitude>
                                                <loc:longitude>-8.390492</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36899</loc:latitude>
                                                <loc:longitude>-8.390503</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369</loc:latitude>
                                                <loc:longitude>-8.390509</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369007</loc:latitude>
                                                <loc:longitude>-8.3905115</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369015</loc:latitude>
                                                <loc:longitude>-8.3905115</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369034</loc:latitude>
                                                <loc:longitude>-8.39051</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369038</loc:latitude>
                                                <loc:longitude>-8.39051</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36911</loc:latitude>
                                                <loc:longitude>-8.390497</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369213</loc:latitude>
                                                <loc:longitude>-8.390481</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36924</loc:latitude>
                                                <loc:longitude>-8.390476</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369267</loc:latitude>
                                                <loc:longitude>-8.390472</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369316</loc:latitude>
                                                <loc:longitude>-8.390465</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36936</loc:latitude>
                                                <loc:longitude>-8.39046</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369423</loc:latitude>
                                                <loc:longitude>-8.390452</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36954</loc:latitude>
                                                <loc:longitude>-8.390437</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369614</loc:latitude>
                                                <loc:longitude>-8.3904295</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36968</loc:latitude>
                                                <loc:longitude>-8.390423</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369728</loc:latitude>
                                                <loc:longitude>-8.390419</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369743</loc:latitude>
                                                <loc:longitude>-8.390418</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369774</loc:latitude>
                                                <loc:longitude>-8.390415</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36984</loc:latitude>
                                                <loc:longitude>-8.3904085</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36986</loc:latitude>
                                                <loc:longitude>-8.390409</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36989</loc:latitude>
                                                <loc:longitude>-8.39041</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.36991</loc:latitude>
                                                <loc:longitude>-8.390412</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369934</loc:latitude>
                                                <loc:longitude>-8.390414</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.369984</loc:latitude>
                                                <loc:longitude>-8.390421</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370007</loc:latitude>
                                                <loc:longitude>-8.390426</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370033</loc:latitude>
                                                <loc:longitude>-8.39043</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37008</loc:latitude>
                                                <loc:longitude>-8.390442</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370106</loc:latitude>
                                                <loc:longitude>-8.390449</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37015</loc:latitude>
                                                <loc:longitude>-8.390467</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37018</loc:latitude>
                                                <loc:longitude>-8.390476</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3702</loc:latitude>
                                                <loc:longitude>-8.390486</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37025</loc:latitude>
                                                <loc:longitude>-8.390507</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370274</loc:latitude>
                                                <loc:longitude>-8.390518</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370296</loc:latitude>
                                                <loc:longitude>-8.390531</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37032</loc:latitude>
                                                <loc:longitude>-8.390543</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370327</loc:latitude>
                                                <loc:longitude>-8.390547</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370407</loc:latitude>
                                                <loc:longitude>-8.390592</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370434</loc:latitude>
                                                <loc:longitude>-8.390605</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370533</loc:latitude>
                                                <loc:longitude>-8.390655</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370613</loc:latitude>
                                                <loc:longitude>-8.390695</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370686</loc:latitude>
                                                <loc:longitude>-8.390732</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37076</loc:latitude>
                                                <loc:longitude>-8.39077</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370827</loc:latitude>
                                                <loc:longitude>-8.390803</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370853</loc:latitude>
                                                <loc:longitude>-8.390818</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37087</loc:latitude>
                                                <loc:longitude>-8.390824</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370888</loc:latitude>
                                                <loc:longitude>-8.390836</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370907</loc:latitude>
                                                <loc:longitude>-8.390847</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37092</loc:latitude>
                                                <loc:longitude>-8.390853</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370937</loc:latitude>
                                                <loc:longitude>-8.390865</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370945</loc:latitude>
                                                <loc:longitude>-8.390872</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370956</loc:latitude>
                                                <loc:longitude>-8.390879</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370964</loc:latitude>
                                                <loc:longitude>-8.390886</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370975</loc:latitude>
                                                <loc:longitude>-8.390893</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370995</loc:latitude>
                                                <loc:longitude>-8.390909</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371014</loc:latitude>
                                                <loc:longitude>-8.390926</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371033</loc:latitude>
                                                <loc:longitude>-8.390944</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371044</loc:latitude>
                                                <loc:longitude>-8.390955</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371056</loc:latitude>
                                                <loc:longitude>-8.390965</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371075</loc:latitude>
                                                <loc:longitude>-8.390987</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371082</loc:latitude>
                                                <loc:longitude>-8.390998</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371094</loc:latitude>
                                                <loc:longitude>-8.391009</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371113</loc:latitude>
                                                <loc:longitude>-8.391032</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37112</loc:latitude>
                                                <loc:longitude>-8.391044</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37114</loc:latitude>
                                                <loc:longitude>-8.3910675</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371162</loc:latitude>
                                                <loc:longitude>-8.391098</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37118</loc:latitude>
                                                <loc:longitude>-8.391127</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371193</loc:latitude>
                                                <loc:longitude>-8.391146</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371216</loc:latitude>
                                                <loc:longitude>-8.391174</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371227</loc:latitude>
                                                <loc:longitude>-8.391196</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37124</loc:latitude>
                                                <loc:longitude>-8.391216</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37125</loc:latitude>
                                                <loc:longitude>-8.391229</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371258</loc:latitude>
                                                <loc:longitude>-8.391242</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371265</loc:latitude>
                                                <loc:longitude>-8.391255</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371265</loc:latitude>
                                                <loc:longitude>-8.391259</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371265</loc:latitude>
                                                <loc:longitude>-8.391268</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391274</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391281</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391288</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391292</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391305</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371265</loc:latitude>
                                                <loc:longitude>-8.391312</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391318</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391321</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391328</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.391331</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371273</loc:latitude>
                                                <loc:longitude>-8.391336</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3713</loc:latitude>
                                                <loc:longitude>-8.391407</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371307</loc:latitude>
                                                <loc:longitude>-8.391431</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37132</loc:latitude>
                                                <loc:longitude>-8.391465</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37133</loc:latitude>
                                                <loc:longitude>-8.3915</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37134</loc:latitude>
                                                <loc:longitude>-8.391536</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371346</loc:latitude>
                                                <loc:longitude>-8.391556</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371353</loc:latitude>
                                                <loc:longitude>-8.391577</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371357</loc:latitude>
                                                <loc:longitude>-8.391597</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371365</loc:latitude>
                                                <loc:longitude>-8.391618</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37137</loc:latitude>
                                                <loc:longitude>-8.391639</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371372</loc:latitude>
                                                <loc:longitude>-8.39166</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37138</loc:latitude>
                                                <loc:longitude>-8.391681</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371384</loc:latitude>
                                                <loc:longitude>-8.391703</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371387</loc:latitude>
                                                <loc:longitude>-8.391724</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371395</loc:latitude>
                                                <loc:longitude>-8.391767</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371418</loc:latitude>
                                                <loc:longitude>-8.391883</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37144</loc:latitude>
                                                <loc:longitude>-8.391908</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37144</loc:latitude>
                                                <loc:longitude>-8.39191</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371445</loc:latitude>
                                                <loc:longitude>-8.391917</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371445</loc:latitude>
                                                <loc:longitude>-8.391917</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371483</loc:latitude>
                                                <loc:longitude>-8.392108</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371487</loc:latitude>
                                                <loc:longitude>-8.392138</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371513</loc:latitude>
                                                <loc:longitude>-8.3922615</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37154</loc:latitude>
                                                <loc:longitude>-8.392385</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37153</loc:latitude>
                                                <loc:longitude>-8.392387</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371532</loc:latitude>
                                                <loc:longitude>-8.392397</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371536</loc:latitude>
                                                <loc:longitude>-8.392419</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371536</loc:latitude>
                                                <loc:longitude>-8.392419</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371502</loc:latitude>
                                                <loc:longitude>-8.392433</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371506</loc:latitude>
                                                <loc:longitude>-8.392443</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371582</loc:latitude>
                                                <loc:longitude>-8.392828</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371597</loc:latitude>
                                                <loc:longitude>-8.392822</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371597</loc:latitude>
                                                <loc:longitude>-8.392821</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371628</loc:latitude>
                                                <loc:longitude>-8.392812</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37163</loc:latitude>
                                                <loc:longitude>-8.392836</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371662</loc:latitude>
                                                <loc:longitude>-8.392979</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37168</loc:latitude>
                                                <loc:longitude>-8.393074</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37169</loc:latitude>
                                                <loc:longitude>-8.393134</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371696</loc:latitude>
                                                <loc:longitude>-8.393187</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3717</loc:latitude>
                                                <loc:longitude>-8.393224</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371704</loc:latitude>
                                                <loc:longitude>-8.39326</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3717</loc:latitude>
                                                <loc:longitude>-8.393336</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371696</loc:latitude>
                                                <loc:longitude>-8.39341</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37169</loc:latitude>
                                                <loc:longitude>-8.393458</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371685</loc:latitude>
                                                <loc:longitude>-8.39348</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371677</loc:latitude>
                                                <loc:longitude>-8.393502</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371666</loc:latitude>
                                                <loc:longitude>-8.393524</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371647</loc:latitude>
                                                <loc:longitude>-8.393559</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37163</loc:latitude>
                                                <loc:longitude>-8.393586</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371613</loc:latitude>
                                                <loc:longitude>-8.393609</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371593</loc:latitude>
                                                <loc:longitude>-8.393629</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37151</loc:latitude>
                                                <loc:longitude>-8.393704</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371475</loc:latitude>
                                                <loc:longitude>-8.393733</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371475</loc:latitude>
                                                <loc:longitude>-8.393735</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37147</loc:latitude>
                                                <loc:longitude>-8.393736</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37147</loc:latitude>
                                                <loc:longitude>-8.393738</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371468</loc:latitude>
                                                <loc:longitude>-8.393742</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371464</loc:latitude>
                                                <loc:longitude>-8.393743</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371464</loc:latitude>
                                                <loc:longitude>-8.393744</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371456</loc:latitude>
                                                <loc:longitude>-8.393751</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371452</loc:latitude>
                                                <loc:longitude>-8.393754</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371445</loc:latitude>
                                                <loc:longitude>-8.393761</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37144</loc:latitude>
                                                <loc:longitude>-8.3937645</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371433</loc:latitude>
                                                <loc:longitude>-8.393771</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37143</loc:latitude>
                                                <loc:longitude>-8.393774</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3714</loc:latitude>
                                                <loc:longitude>-8.393802</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37136</loc:latitude>
                                                <loc:longitude>-8.393835</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371357</loc:latitude>
                                                <loc:longitude>-8.393839</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371353</loc:latitude>
                                                <loc:longitude>-8.393842</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37128</loc:latitude>
                                                <loc:longitude>-8.393904</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371277</loc:latitude>
                                                <loc:longitude>-8.393907</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371273</loc:latitude>
                                                <loc:longitude>-8.393909</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.393912</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37127</loc:latitude>
                                                <loc:longitude>-8.393913</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37126</loc:latitude>
                                                <loc:longitude>-8.393916</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371258</loc:latitude>
                                                <loc:longitude>-8.393918</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371254</loc:latitude>
                                                <loc:longitude>-8.393919</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37125</loc:latitude>
                                                <loc:longitude>-8.39392</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371246</loc:latitude>
                                                <loc:longitude>-8.39392</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371235</loc:latitude>
                                                <loc:longitude>-8.393921</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37123</loc:latitude>
                                                <loc:longitude>-8.393921</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371227</loc:latitude>
                                                <loc:longitude>-8.39392</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371227</loc:latitude>
                                                <loc:longitude>-8.393919</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37122</loc:latitude>
                                                <loc:longitude>-8.393916</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371216</loc:latitude>
                                                <loc:longitude>-8.393915</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371258</loc:latitude>
                                                <loc:longitude>-8.394017</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371304</loc:latitude>
                                                <loc:longitude>-8.394089</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371246</loc:latitude>
                                                <loc:longitude>-8.394136</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37122</loc:latitude>
                                                <loc:longitude>-8.394163</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3712</loc:latitude>
                                                <loc:longitude>-8.39414</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37116</loc:latitude>
                                                <loc:longitude>-8.394145</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37115</loc:latitude>
                                                <loc:longitude>-8.394146</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.3711</loc:latitude>
                                                <loc:longitude>-8.394152</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.371006</loc:latitude>
                                                <loc:longitude>-8.394163</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370983</loc:latitude>
                                                <loc:longitude>-8.394186</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370975</loc:latitude>
                                                <loc:longitude>-8.394192</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37096</loc:latitude>
                                                <loc:longitude>-8.394209</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370937</loc:latitude>
                                                <loc:longitude>-8.394233</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370914</loc:latitude>
                                                <loc:longitude>-8.3942585</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37089</loc:latitude>
                                                <loc:longitude>-8.394282</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370872</loc:latitude>
                                                <loc:longitude>-8.394302</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370872</loc:latitude>
                                                <loc:longitude>-8.394336</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370872</loc:latitude>
                                                <loc:longitude>-8.394339</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370876</loc:latitude>
                                                <loc:longitude>-8.394345</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370876</loc:latitude>
                                                <loc:longitude>-8.394349</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37083</loc:latitude>
                                                <loc:longitude>-8.394358</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370815</loc:latitude>
                                                <loc:longitude>-8.3943615</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370808</loc:latitude>
                                                <loc:longitude>-8.394367</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370773</loc:latitude>
                                                <loc:longitude>-8.394404</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370766</loc:latitude>
                                                <loc:longitude>-8.394412</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37076</loc:latitude>
                                                <loc:longitude>-8.394414</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370705</loc:latitude>
                                                <loc:longitude>-8.394473</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370617</loc:latitude>
                                                <loc:longitude>-8.394565</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37059</loc:latitude>
                                                <loc:longitude>-8.394591</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37057</loc:latitude>
                                                <loc:longitude>-8.394609</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37057</loc:latitude>
                                                <loc:longitude>-8.394611</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370552</loc:latitude>
                                                <loc:longitude>-8.394631</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37055</loc:latitude>
                                                <loc:longitude>-8.394634</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37052</loc:latitude>
                                                <loc:longitude>-8.39466</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37047</loc:latitude>
                                                <loc:longitude>-8.394715</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370434</loc:latitude>
                                                <loc:longitude>-8.394751</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37037</loc:latitude>
                                                <loc:longitude>-8.394817</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370365</loc:latitude>
                                                <loc:longitude>-8.394822</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370377</loc:latitude>
                                                <loc:longitude>-8.394837</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370407</loc:latitude>
                                                <loc:longitude>-8.394886</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370426</loc:latitude>
                                                <loc:longitude>-8.39491</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370426</loc:latitude>
                                                <loc:longitude>-8.39491</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370426</loc:latitude>
                                                <loc:longitude>-8.394925</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37043</loc:latitude>
                                                <loc:longitude>-8.3949995</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370434</loc:latitude>
                                                <loc:longitude>-8.395014</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370438</loc:latitude>
                                                <loc:longitude>-8.395078</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370438</loc:latitude>
                                                <loc:longitude>-8.395082</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37044</loc:latitude>
                                                <loc:longitude>-8.395153</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370445</loc:latitude>
                                                <loc:longitude>-8.39516</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370445</loc:latitude>
                                                <loc:longitude>-8.395189</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370445</loc:latitude>
                                                <loc:longitude>-8.395197</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370445</loc:latitude>
                                                <loc:longitude>-8.395201</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370445</loc:latitude>
                                                <loc:longitude>-8.395202</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37042</loc:latitude>
                                                <loc:longitude>-8.3952055</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370384</loc:latitude>
                                                <loc:longitude>-8.395211</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37038</loc:latitude>
                                                <loc:longitude>-8.39519</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370373</loc:latitude>
                                                <loc:longitude>-8.395084</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370354</loc:latitude>
                                                <loc:longitude>-8.395045</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37019</loc:latitude>
                                                <loc:longitude>-8.394758</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370163</loc:latitude>
                                                <loc:longitude>-8.394708</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37016</loc:latitude>
                                                <loc:longitude>-8.394707</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370064</loc:latitude>
                                                <loc:longitude>-8.394828</loc:longitude>
                                            </loc:openlrCoordinates>
                                        </loc:openlrPolygonCorners>
                                    </loc:openlrAreaLocationReference>
                                </loc:locationContainedInGroup>
                                <loc:locationContainedInGroup xsi:type="loc:AreaLocation">
                                    <loc:openlrAreaLocationReference xsi:type="loc:OpenlrPolygonLocationReference">
                                        <loc:openlrPolygonCorners>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370354</loc:latitude>
                                                <loc:longitude>-8.394801</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370354</loc:latitude>
                                                <loc:longitude>-8.394803</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.37035</loc:latitude>
                                                <loc:longitude>-8.394806</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>43.370354</loc:latitude>
                                                <loc:longitude>-8.394801</loc:longitude>
                                            </loc:openlrCoordinates>
                                        </loc:openlrPolygonCorners>
                                    </loc:openlrAreaLocationReference>
                                </loc:locationContainedInGroup>
                            </tra:implementedLocation>
                        </tra:conditions>
                        <tra:conditions xsi:type="tra:ConditionSet">
                            <tra:negate>true</tra:negate>
                            <tra:operator>or</tra:operator>
                            <tra:conditions xsi:type="conz:NonCodableCondition">
                                <tra:active>true</tra:active>
                                <conz:condition>
                                    <com:values>
                                        <com:value lang="ES">0</com:value>
                                    </com:values>
                                </conz:condition>
                                <conz:type>stickerCondition</conz:type>
                            </tra:conditions>
                            <tra:conditions xsi:type="conz:NonCodableCondition">
                                <tra:active>true</tra:active>
                                <conz:condition>
                                    <com:values>
                                        <com:value lang="ES">ECO</com:value>
                                    </com:values>
                                </conz:condition>
                                <conz:type>stickerCondition</conz:type>
                            </tra:conditions>
                            <tra:conditions xsi:type="conz:NonCodableCondition">
                                <tra:active>true</tra:active>
                                <conz:condition>
                                    <com:values>
                                        <com:value lang="ES">C</com:value>
                                    </com:values>
                                </conz:condition>
                                <conz:type>stickerCondition</conz:type>
                            </tra:conditions>
                            <tra:conditions xsi:type="conz:NonCodableCondition">
                                <tra:active>true</tra:active>
                                <conz:condition>
                                    <com:values>
                                        <com:value lang="ES">B</com:value>
                                    </com:values>
                                </conz:condition>
                                <conz:type>stickerCondition</conz:type>
                            </tra:conditions>
                        </tra:conditions>
                        <tra:conditions xsi:type="tra:ValidityCondition">
                            <tra:implementedValidity>
                                <com:validityStatus>definedByValidityTimeSpec</com:validityStatus>
                                <com:validityTimeSpecification>
                                    <com:overallStartTime>2023-01-06T00:00:01.000+01:00</com:overallStartTime>
                                    <com:validPeriod>
                                        <com:periodName>
                                            <com:values>
                                                <com:value lang="ES">L</com:value>
                                            </com:values>
                                        </com:periodName>
                                        <com:recurringTimePeriodOfDay>
                                            <com:startTimeOfPeriod>00:00:00Z</com:startTimeOfPeriod>
                                            <com:endTimeOfPeriod>23:59:59Z</com:endTimeOfPeriod>
                                        </com:recurringTimePeriodOfDay>
                                    </com:validPeriod>
                                    <com:validPeriod>
                                        <com:periodName>
                                            <com:values>
                                                <com:value lang="ES">F</com:value>
                                            </com:values>
                                        </com:periodName>
                                        <com:recurringTimePeriodOfDay>
                                            <com:startTimeOfPeriod>00:00:00Z</com:startTimeOfPeriod>
                                            <com:endTimeOfPeriod>23:59:59Z</com:endTimeOfPeriod>
                                        </com:recurringTimePeriodOfDay>
                                        <com:recurringSpecialDay>
                                            <com:intersectWithApplicableDays>false</com:intersectWithApplicableDays>
                                            <com:specialDayType>publicHoliday</com:specialDayType>
                                        </com:recurringSpecialDay>
                                    </com:validPeriod>
                                </com:validityTimeSpecification>
                            </tra:implementedValidity>
                        </tra:conditions>
                    </tra:condition>
                </tra:trafficRegulation>
            </conz:trafficRegulationOrder>
        </conz:controlledZone>
    </conz:controlledZoneTable>
</payload>
```
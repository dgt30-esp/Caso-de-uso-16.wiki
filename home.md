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

> [General Autenticación · (cmobility30.es)](https://gitlab.cs.cmobility30.es/dgt3.0_esp/general/-/wikis/home)


### Información relativa a los atributos de la ZBE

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

Atributo|Descripción
--|--
Type|Tipo de geometría
name|Nombre de la entidad que gestiona la ZBE. Puede ser un Ayuntamiento o entidad, como el Área Metropolitana de XXXXXX
city_ine|Array con los códigos INE de los municipios que gestiona
excluded|Indica si la geometría está exlcluida de la ZBE, al estar dentro de ella pero permitirse el tráfico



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
city_ine|Array con los códigos INE de los municipios que gestiona
affected_labels|Tipo de vehiculos etiquetas medioambientales afectadas
access_conditions|Condiciones de acceso a la ZBE
information_url|URL donde se describe información de la ZBE
timetable|Horario de aplicación de la ZBE. Este puede ser diferente para Laborables “L”, o Festivos “F”
start_time|Fecha prevista de entrada en vigor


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
city_ine|Array con los códigos INE de los municipios que gestiona
affected_labels|Tipo de vehiculos etiquetas medioambientales afectadas
access_conditions|Condiciones de acceso a la ZBE
information_url|URL donde se describe información de la ZBE
timetable|Horario de aplicación de la ZBE. Este puede ser diferente para Laborables “L”, o Festivos “F”
start_time|Fecha prevista de entrada en vigor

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
name|Nombre de la entidad que gestiona la ZBE. Puede ser un Ayuntamiento o entidad, como el Área Metropolitana de XXXXXX. El nombre debe ser el mismo que el descrito en la información de la ZBE
city_ine|Array con los códigos INE de los municipios que gestiona
affected_labels|Tipo de vehiculos etiquetas medioambientales afectadas
access_conditions|Condiciones de acceso a la ZBE
information_url|URL donde se describe información de la ZBE
timetable|Horario de aplicación de la ZBE. Este puede ser diferente para Laborables “L”, o Festivos “F”. Debe estar construido como un Array de Arrays
start_time|Fecha prevista de entrada en vigor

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

#### Obtención de información en formato Datex II v.3.4

Toda la información ha sido generada en este formato para facilitar la integración del cliente


- Method: GET

- URL: URL: {baseUrl}/v1/datex/getzberestric/{ine_cod}

- Respuesta:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<payload xsi:type="conz:ControlledZoneTablePublication" xmlns:com="http://levelC/schema/3/common" xmlns:par="http://levelC/schema/3/parking" xmlns:loc="http://levelC/schema/3/locationReferencing" xmlns:ns5="http://levelC/schema/3/commonExtension" xmlns:tra="http://levelC/schema/3/trafficRegulation" xmlns:locex="http://levelC/schema/3/locationExtension" xmlns:conz="http://levelC/schema/3/controlledZone" xmlns:d2="http://levelC/schema/3/d2Payload" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <com:publicationTime>2023-08-07T10:02:47.440+02:00</com:publicationTime>
    <com:publicationCreator>
        <com:country>ES</com:country>
        <com:nationalIdentifier>DGT</com:nationalIdentifier>
    </com:publicationCreator>
    <conz:controlledZoneTable>
        <conz:controlledZone id="41091_Sevilla">
            <conz:name>
                <com:values>
                    <com:value lang="ES">Sevilla</com:value>
                </com:values>
            </conz:name>
            <conz:controlledZoneDescription>
                <com:values>
                    <com:value lang="ES">Ejemplo</com:value>
                </com:values>
            </conz:controlledZoneDescription>
            <conz:urlForFurtherInformation>https://www.sevilla.org</conz:urlForFurtherInformation>
            <conz:trafficRegulationOrder>
                <tra:trafficRegulation>
                    <tra:typeOfRegulation xsi:type="tra:AccessRestriction">
                        <tra:accessRestrictionType>noEntry</tra:accessRestrictionType>
                    </tra:typeOfRegulation>
                    <tra:condition xsi:type="tra:ConditionSet">
                        <tra:operator>and</tra:operator>
                        <tra:conditions xsi:type="tra:ValidityCondition">
                            <tra:implementedValidity>
                                <com:validityStatus>definedByValidityTimeSpec</com:validityStatus>
                                <com:validityTimeSpecification>
                                    <com:overallStartTime>2023-01-01T00:00:00.000+01:00</com:overallStartTime>
                                    <com:validPeriod>
                                        <com:periodName>
                                            <com:values>
                                                <com:value lang="ES">L</com:value>
                                            </com:values>
                                        </com:periodName>
                                        <com:recurringTimePeriodOfDay>
                                            <com:startTimeOfPeriod>07:00:00+02:00</com:startTimeOfPeriod>
                                            <com:endTimeOfPeriod>18:59:59+02:00</com:endTimeOfPeriod>
                                        </com:recurringTimePeriodOfDay>
                                    </com:validPeriod>
                                </com:validityTimeSpecification>
                            </tra:implementedValidity>
                        </tra:conditions>
                        <tra:conditions xsi:type="tra:LocationCondition">
                            <tra:implementedLocation xsi:type="loc:LocationGroupByList">
                                <loc:locationContainedInGroup xsi:type="loc:AreaLocation">
                                    <loc:openlrAreaLocationReference xsi:type="loc:OpenlrPolygonLocationReference">
                                        <loc:openlrPolygonCorners>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.396034</loc:latitude>
                                                <loc:longitude>-6.012108</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.395374</loc:latitude>
                                                <loc:longitude>-6.007982</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.398876</loc:latitude>
                                                <loc:longitude>-6.005106</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405502</loc:latitude>
                                                <loc:longitude>-6.0033393</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40554</loc:latitude>
                                                <loc:longitude>-6.00349</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40538</loc:latitude>
                                                <loc:longitude>-6.0038304</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.406174</loc:latitude>
                                                <loc:longitude>-6.0086617</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.400227</loc:latitude>
                                                <loc:longitude>-6.010204</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.400425</loc:latitude>
                                                <loc:longitude>-6.011186</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.396305</loc:latitude>
                                                <loc:longitude>-6.012225</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.396034</loc:latitude>
                                                <loc:longitude>-6.012108</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.396034</loc:latitude>
                                                <loc:longitude>-6.012108</loc:longitude>
                                            </loc:openlrCoordinates>
                                        </loc:openlrPolygonCorners>
                                    </loc:openlrAreaLocationReference>
                                </loc:locationContainedInGroup>
                                <loc:locationContainedInGroup xsi:type="loc:AreaLocation">
                                    <loc:openlrAreaLocationReference xsi:type="loc:OpenlrPolygonLocationReference">
                                        <loc:openlrPolygonCorners>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405666</loc:latitude>
                                                <loc:longitude>-6.0034237</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40514</loc:latitude>
                                                <loc:longitude>-6.00043</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40514</loc:latitude>
                                                <loc:longitude>-6.0003643</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405144</loc:latitude>
                                                <loc:longitude>-6.0002985</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405155</loc:latitude>
                                                <loc:longitude>-6.000233</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405174</loc:latitude>
                                                <loc:longitude>-6.0001693</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405197</loc:latitude>
                                                <loc:longitude>-6.0001073</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405323</loc:latitude>
                                                <loc:longitude>-5.9994526</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405342</loc:latitude>
                                                <loc:longitude>-5.9993668</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40537</loc:latitude>
                                                <loc:longitude>-5.9992824</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.4054</loc:latitude>
                                                <loc:longitude>-5.9992</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405434</loc:latitude>
                                                <loc:longitude>-5.9991198</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405476</loc:latitude>
                                                <loc:longitude>-5.9990425</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405525</loc:latitude>
                                                <loc:longitude>-5.9989686</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405575</loc:latitude>
                                                <loc:longitude>-5.998898</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405632</loc:latitude>
                                                <loc:longitude>-5.9988313</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405697</loc:latitude>
                                                <loc:longitude>-5.998769</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40576</loc:latitude>
                                                <loc:longitude>-5.998711</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408653</loc:latitude>
                                                <loc:longitude>-5.996231</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408688</loc:latitude>
                                                <loc:longitude>-5.99621</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408726</loc:latitude>
                                                <loc:longitude>-5.9961944</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408764</loc:latitude>
                                                <loc:longitude>-5.9961853</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408806</loc:latitude>
                                                <loc:longitude>-5.996182</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408844</loc:latitude>
                                                <loc:longitude>-5.996185</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408886</loc:latitude>
                                                <loc:longitude>-5.996194</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40892</loc:latitude>
                                                <loc:longitude>-5.996209</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408955</loc:latitude>
                                                <loc:longitude>-5.99623</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.408985</loc:latitude>
                                                <loc:longitude>-5.996256</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.40901</loc:latitude>
                                                <loc:longitude>-5.996286</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.409035</loc:latitude>
                                                <loc:longitude>-5.99632</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.411747</loc:latitude>
                                                <loc:longitude>-5.9997535</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412327</loc:latitude>
                                                <loc:longitude>-6.002943</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412407</loc:latitude>
                                                <loc:longitude>-6.0032473</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412704</loc:latitude>
                                                <loc:longitude>-6.005073</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.413055</loc:latitude>
                                                <loc:longitude>-6.0049577</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412994</loc:latitude>
                                                <loc:longitude>-6.0054803</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412968</loc:latitude>
                                                <loc:longitude>-6.00566</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412937</loc:latitude>
                                                <loc:longitude>-6.0058384</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.4129</loc:latitude>
                                                <loc:longitude>-6.006016</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412853</loc:latitude>
                                                <loc:longitude>-6.0061913</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412804</loc:latitude>
                                                <loc:longitude>-6.0063653</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412746</loc:latitude>
                                                <loc:longitude>-6.006538</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.41268</loc:latitude>
                                                <loc:longitude>-6.0067077</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412613</loc:latitude>
                                                <loc:longitude>-6.0068755</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.41254</loc:latitude>
                                                <loc:longitude>-6.007041</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.41246</loc:latitude>
                                                <loc:longitude>-6.0072036</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412373</loc:latitude>
                                                <loc:longitude>-6.0073633</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.41228</loc:latitude>
                                                <loc:longitude>-6.0075197</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412186</loc:latitude>
                                                <loc:longitude>-6.007673</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.412083</loc:latitude>
                                                <loc:longitude>-6.0078225</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.411976</loc:latitude>
                                                <loc:longitude>-6.0079684</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.41186</loc:latitude>
                                                <loc:longitude>-6.008111</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.411087</loc:latitude>
                                                <loc:longitude>-6.008302</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.410915</loc:latitude>
                                                <loc:longitude>-6.0073357</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.406757</loc:latitude>
                                                <loc:longitude>-6.0084577</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405945</loc:latitude>
                                                <loc:longitude>-6.0036783</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405666</loc:latitude>
                                                <loc:longitude>-6.0034237</loc:longitude>
                                            </loc:openlrCoordinates>
                                            <loc:openlrCoordinates>
                                                <loc:latitude>37.405666</loc:latitude>
                                                <loc:longitude>-6.0034237</loc:longitude>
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
                    </tra:condition>
                </tra:trafficRegulation>
            </conz:trafficRegulationOrder>
        </conz:controlledZone>
    </conz:controlledZoneTable>
</payload>
```
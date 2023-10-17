# Proyecto Vinilos

## Contexto del problema

Pese al auge de las plataformas digitales de música como iTunes o Spotify, existe un creciente grupo de personas que prefieren escuchar música en formatos tradicionales como los discos en vinilo. Es por esta razón que se quiere desarrollar una aplicación que proporcione al coleccionista aficionado la posibilidad de adquirirlos nuevos o usados, ya sea mediante compra o intercambio.

Se espera que por medio de este sistema los usuarios visitantes y los coleccionistas puedan conocer los vinilos disponibles. Por cada uno, la información de los músicos, las canciones y, para los artistas, los premios que el artista ha recibido (si es que tiene alguno). Adicionalmente, un coleccionista debe poder comprar, vender o intercambiar álbumes.

Un coleccionista puede ser comprador, vendedor o ambos. La información del coleccionista debe incluir su nombre, información de contacto (teléfono y correo electrónico) la cual es privada para el sistema, y sus artistas favoritos

La funcionalidad principal de la aplicación es permitir que un coleccionista, que cumpla el rol de vendedor, pueda registrar los álbumes que tiene para vender o hacer trueque; y quien cumpla el rol de comprador, pueda realizar la compra o el intercambio.

La aplicación debe ser muy llamativa para los usuarios e incluir una galería en donde sea fácil filtrar y buscar por distintos criterios como el nombre del album, del artista, de la casa discográfica o del género.

Cada álbum debe caracterizarse por un nombre, la imagen de la carátula, la fecha de salida al mercado, una descripción, el género, la casa discográfica, el artista (o lista de artistas) y el listado de tracks. Los usuarios registrados en la aplicación pueden hacer comentarios sobre los álbumes.

Del artista (que puede ser un músico o una banda) se requiere información como su nombre, una fotografía y un texto con una breve descripción. Si es una banda se debe conocer la fecha de formación, mientras que si es un músico se requiere su fecha de nacimiento.

También es importante conocer los premios que ha recibido el artista y la organización que otorga los premios.

## Equipo de trabajo.

### Miembros

| Nombre                  | Correo                      |  Usuario github | Slack          | Rol Scrum        |
| ------------------------| ----------------------------|-----------------|-----------|------------------|
|Fabio Castagnola Valencia|f.castagnola@uniandes.edu.co |[https://github.com/fcastagnola92](https://github.com/fcastagnola92)                 |[Slack](https://uniandes-miso.slack.com/archives/D04NA9GGHH6)           |Developer         |
|Miguel Angel Vega|m.vegar@uniandes.edu.co|[https://github.com/mvegaruniandes](https://github.com/mvegaruniandes)             |[Slack](https://uniandes-miso.slack.com/archives/D04MLLE8FU2)              | Developer            |
|Miguel Angel Tovar|ma.tovarb12@uniandes.edu.co|[https://github.com/mttm774](https://github.com/mttm774)        |[Slack](https://uniandes-miso.slack.com/archives/D054CKW8GG4)                   | Developer      |
|Pedro Capriles |p.caprilespe@uniandes.edu.co|[https://github.com/zearkiatos](https://github.com/zearkiatos)    |[Slack](https://uniandes-miso.slack.com/archives/D04BZGUDCE9)   |Developer          |


### Acuerdos del equipo y reglas de trabajo
[Acuerdos de Equipo.pdf](https://github.com/The-Software-Design-Company/tsdc-vynils-app/files/12910685/Acuerdos.de.Equipo.pdf)



## Requerimientos

### Product Backlog

|Id| Nombre| Resumen|Puntos de historia|UX/UI|
|--|-------|--------|------------------|-----|
|[HU01](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/2)|Consultar catálogo de álbumes|**COMO** usuario visitante <br /> **QUIERO** navegar el catálogo de los álbumes <br />**PARA** escoger los que más me interesan| | |
|[HU02](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/8)|Consultar la información detallada de un álbum|**COMO** usuario visitante <br/> **QUIERO** ver el detalle de un álbum <br /> **PARA** ampliar la información sobre él| | |
|[HU03](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/9)|Consultar el listado de artistas|**COMO** usuario visitante<br /> **QUIERO** ver el listado de artistas <br />**PARA** escoger lo que más me interesan| | |
|[HU04](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/7)|Consultar la información detallada de un artista|**COMO** usuario visitante<br /> **QUIERO** ver el detalle de un artista<br /> **PARA** ampliar la información sobre él| | |
|[HU05](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/4)|Consultar listado de coleccionistas|**COMO** usuario visitante<br /> **QUIERO** consultar el listado de coleccionistas<br /> **PARA** seleccionar el que más me interese| | |
|[HU06](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/5)|Consultar la información detallada de coleccionista|**COMO** usuario visitante<br /> **QUIERO** ver el detalle de un coleccionista<br /> **PARA** conocer sus gustos musicales| | |
|[HU07](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/3)|Crear un álbum|**COMO** coleccionista<br /> **QUIERO** agregar un álbum al listado<br /> **PARA** que haga parte del catalogo| | |
|[HU08](https://github.com/The-Software-Design-Company/tsdc-vynils-app/issues/10)|Asociar tracks con un álbum|**COMO** coleccionista<br /> **QUIERO** agregar tracks a un álbum<br /> **PARA** actualizar el catálogo| | |


## Planificación

### User Story Mapping

![Móviles - StoryMap](https://github.com/The-Software-Design-Company/tsdc-vynils-app/assets/123474270/c6eb6dc9-4c7e-4934-8316-fb3a430ee3ad)

### Definición de Riesgos


### Arquitectura

[Vistas de arquitectura](https://github.com/The-Software-Design-Company/tsdc-vynils-app/wiki/Arquitectura)


### Repositorio

[Enlace al repositorio](https://github.com/The-Software-Design-Company)

## Seguimiento

### Reuniones
|Iteración|Fecha reunión|Enlace reunión |
|---------|-------------|---------------|
|Inception|15/10/2023   |[Ver Video](https://uniandes-my.sharepoint.com/:f:/r/personal/ma_tovarb12_uniandes_edu_co/Documents/Ciclo%204/M%C3%B3viles/Semana%201/Video%20Inception%20-%20Grupo%2009?csf=1&web=1&e=et54Ov)|
|Inception|16/10/2023   ||


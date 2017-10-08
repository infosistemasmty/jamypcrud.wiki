## Configuración
Con tan solo unos cuantos pasos, tendrás tus formularios de **altas**,**bajas** y **cambios**,además de **listados** y 
**eliminación** de registros, listos para usarse.

* Edita el archivo **config.php** con los datos correspondientes a la conexión a tu servidor y base de datos

`define("DBHOST","");//servidor de la base de datos.Normalmente es localhost`
`define("DBU","");//usuario con permisos para usar la base de datos`
`define("DBP","");//password del usuario de la base de datos`
`define("DBN","");//nombre de la base de datos existente`

La base de datos,el usuario y la tabla que se vaya a manipular, deben existir.

* Edita el archivo **index.html** , busca estas líneas

`<table class="tabla_flexible table table-bordered table-hover table-condensed" tabla="TablaOrigen">`
`<input type="button" value="Todos" id="todos" tabla-orig="TablaOrigen" class="btn btn-primary"/>`
`<input type="button" value="Anterior" id="anterior" tabla-orig="TablaOrigen" class="btn btn-primary"/>`
`<input type="button" id="siguiente" tabla-orig="TablaOrigen" value="Siguiente" class="btn btn-primary"/>`
`<input type="button" value="Últimos" id="ultimos" tabla-orig="TablaOrigen" class="btn btn-primary"/>`

En donde diga **TablaOrigen** sustituir por el nombre de la tabla que se quiera manipular en la base de datos

### Opcional

Editar el archivo **js/callbacks.js** y ahí puede definir qué campo omitir al desplegar los formularios y el listado de registros de dicha tabla

_filtros_listado($(".tabla_flexible").attr("tabla"),"**id"**);_

En este ejemplo, se omite el campo id.

## ¡Eso es todo!

Contacto: [infosistemasmty@gmail.com](mailto: infosistemasmty@gmail.com)
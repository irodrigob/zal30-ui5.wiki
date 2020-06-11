# Introducción / Introduction

Si a través de la aplicación [ZAL30](https://github.com/irodrigob/ZAL30) es posible editar cualquier tabla usando los ALV en vez de la transacción SM30. Con ZAL30-UI5 es posible hacer lo mismo pero en Web y usando el framework Open UI5. / If through the application [ZAL30](https://github.com/irodrigob/ZAL30) it is possible to edit any table using ALVs instead of transaction SM30. With ZAL30-UI5 it is possible to do the same but on the Web and using the Open UI5 framework.

Esto permite que la entrada sea más usable, permite usar los estilos de personalizados de cada cliente, integrarse en distintas páginas ya que permite el paso de parámetros y, opinión personal, la visualización de errores sea más clara que en los ALV. / This allows the entry to be more usable, allows the custom styles of each client to be used, integrates into different pages since it allows the passing of parameters and, personal opinion, the display of errors is clearer than in ALVs.

# Prerequisitos / Prerequisites

Tiene que estar instalada la aplicación [ZAL30](https://github.com/irodrigob/ZAL30) / The [ZAL30](https://github.com/irodrigob/ZAL30) The application must be installed.

# Funcionalidad / Functionality

Actualmente la funcionalidad es la siguiente: / Currently the functionality is as follows:

* Pantalla inicial para seleccionar la vista(a la que se tenga autorización) a editar. La tabla se puede escoger mediante una ayuda para búsqueda o introduciendo el nombre o descripción. / Initial screen to select the view (to which you have authorization) to edit. The table can be chosen by means of a search aid or by entering the name or description.

* La tabla donde se muestran los datos permite filtrar y/o ordenador valores por todas las columnas mostradas. / The table where the data is displayed allows filtering and / or computer values by all the columns shown.

* Los campos de fecha e importe usan la configuración a nivel de usuario de conexión. / Date and amount fields use connection user level settings.

* Casi toda la configuración que se hace a nivel de tabla con el programa ZAL30_MAIN_CONF en SAP, aplica en los campos que se muestran: campos obligatorios, checkbox, campos virtuales, etc. Queda pendiente la opción de campos no visibles por defecto. / Almost all the configuration that is done at table level with the ZAL30_MAIN_CONF program in SAP, applies in the fields that are shown: mandatory fields, checkbox, virtual fields, etc. The option of fields not visible by default is pending.

* Los errores en los datos que se introduzcan se resaltan a nivel de campo y estando en el campo se ve el texto asociado al error. Además, hay un campo fijo al inicio de la columna que permite ver todos los errores de la fila. / Errors in the data entered are highlighted at the field level and the text associated with the error is displayed in the field. Also, there is a fixed field at the beginning of the column that allows you to see all the errors in the row.

* Si el campo de la tabla tiene una tabla de verificación o un dominio con valores de manera automática aparecerá una ayuda para búsqueda en el campo. Esto permitirá escoger uno de los valores que se muestran en la ventana. / If the table field has a check table or a domain with values automatically, a search help will appear in the field. This will allow you to choose one of the values shown in the window.

* Todas las exit que se implementen a nivel de tabla afectarán también en la versión Web. Además se han añadido las siguientes exits especificas: / All exits that are implemented at the table level will also affect the web version. In addition the following specific exits have been added
  * Se puede ajustar los valores de la definición de la ayuda para búsqueda de un campo. Es posible cambiar los textos de cabecera o indicar que un campo no tiene ayuda para búsqueda. / You can adjust the values of the search aid definition for a field. You can change the header texts or indicate that a field has no search help.
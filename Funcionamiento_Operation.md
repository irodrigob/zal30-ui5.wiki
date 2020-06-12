# Inicio / Init
La aplicación solo tiene dos pantallas. La primera es donde se selecciona la vista, si se tiene permisos que se quiere editar o visualizar, según permisos. La segunda pantalla es donde se mantienen los valores. / The app only has two screens. The first is where the view is selected, if you have permissions that you want to edit or display, according to permissions. The second screen is where the values are kept.

# Pantalla inicial / Initial screen

La pantalla inicial es la siguiente: / The initial screen is as follows:

![Initial screen](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal03_ui5_initial_screen.png)

El campo de entrada se puede introducir el nombre técnico o descripción y aparecerán las tablas que coincidan con la búsqueda. / In the input field you can enter the technical name or description and the tables that match the search will appear.

También se puede seleccionar la vista a través de la ayuda para búsqueda: / You can also select the view through the search help:

![Search help](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal03_ui5_initial_screen_search_help.png)

Una vez selecciona la vista pulsando el botón "Go View" se pasarán a la pantalla de edición. / Once you select the view by pressing the "Go View" button, you will go to the editing screen.

# Pantalla de edición / Edit screen

![Edit screen](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen.png)

En esta pantalla aparecerán todos los campos que no esten marcados como técnicos en la configuración de la tabla. / On this screen, all the fields that are not marked as technical will appear in the table configuration.

Y solo se podrán editar aquellos campos que: / And you can only edit those fields that:
* No sean campos clave en la tabla, los campos clave solo se puede editar cuando se añade una nueva linea. / Other than key fields in the table, key fields can only be edited when adding a new line.
* Que a través de las exit se haya indicado que un campo no sea editable. / That through the exits it has been indicated that a field is not editable.

## Funcionalidades / Features

### Filtros en columnas / Filters in columns

Se puede filtrar valores en cada columna: / Values can be filtered in each column:

![Filter in columns](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_column_filter.png)

### Errores / Errores

Cuando una fila tiene errores se muestra de esta manera: / When a row has errors it is shown like this:

![Row with errors](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_row_with_error.png)

El texto del error se puede a nivel de campo o mediante el icono ![Show errors](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_button_show_errors.png) se podrá ver todos los errores: / The text of the error can be done at the field level or through the icon ![Show errors](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_button_show_errors.png) you can see all the errors:

![Popup errors](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_popup_errors.png)

### Ayuda para búsqueda / Search Help

Los campos que tienen este icono ![Icon Search Help](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_icon_popup.png) tiene ayuda para búsqueda. / Fields with this icon ![Icon Search Help](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_icon_popup.png) have search help.

Cuando se pulsa se muestran los valores posibles: / When pressed, the possible values are displayed:

![Popup Search Help](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_popup_searchhelp.png)
### Log de SAP / SAP Log

Cualquier llamada que se haga a SAP y que produzcar algún tipo de error técnico aparecerá el siguiente icono: / Any call that is made to SAP and that produces some type of technical error will display the following icon:

![SAP Log Icon](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_icon_log_result.png)

Este icono también aparecerá al grabar y transportar datos con los mensajes que devuelve SAP. / This icon will also appear when recording and transporting data with the messages returned by SAP.

Al pulsarlo aparecerán los mensajes que se produzcan: / When you press it, the messages that appear will appear:

![SAP Log messages](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_messages_log_result.png)

Los mensajes se limpian en cada llamada a SAP. / Messages are cleaned on every call to SAP.

## Acciones / Actions

En la parte superior de la tabla tenemos las acciones de: Borrar y añadir filas. / At the top of the table we have the actions of: Delete and add rows.

Y la parte inferior tenemos las acciones de: Verificar datos en SAP, grabar datos y transportar líneas seleccionadas. / And the lower part we have the actions of: Verify data in SAP, record data and transport selected lines.

### Borrar / Delete
Icono / Icon: ![Delete button](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_button_delete.png)

El botón de borrar solo se activa cuando se seleccionar una fila. / The delete button is only activated when a row is selected.

Cuando se pulsa se pedirá confirmación para borrar los registros:

![Delete confirmation](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_delete_confirmation.png)

### Añadir / Add

Icono / Icon: ![Delete button](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_button_add.png)

El botón añade una línea al final de la tabla: / The button adds a line to the end of the table:

![Empty row](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_empty_row.png)

Al añadir se hacen las validaciones internas: Campos obligatorios y que los datos de los campos clave no coincidan con algún registro existente. / When adding the internal validations are made: Mandatory fields and that the data of the key fields do not coincide with any existing record.

Como en la tabla hay campos obligatorio se muestra la línea como errónea. / As there are mandatory fields in the table, the line is shown as wrong.

### Verificar / Check

Icono / Icon: ![Check button](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_button_check.png)

Al pulsar el icono se validan los datos en SAP y los errores se mostrarán tal como se ha indicado más arriba. / Pressing the icon validates the data in SAP and the errors will be shown as indicated above.

### Grabar / Save

Icono / Icon: ![Save button](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_button_save.png)

Si la tabla tiene habilitado que se puede transportar el contenido, y el sistema de SAP lo permite, se mostrará el siguiente popup para seleccionar la orden de transporte: / If the table has enabled that the content can be transported, and the SAP system allows it, the following popup will be shown to select the transport order:

![Select transport order](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_select_transport_order.png)

Una vez se han grabado los datos se mostrará el siguiente popup con el resultado del proceso: / Once the data has been saved, the following popup will be displayed with the result of the process:

![Save result](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_popup_result_save.png)

En el icono del log de SAP aoarecerán los mensajes con el resultado. / Messages with the result will appear in the SAP log icon.

### Transporte / Transport

Icono / Icon: ![Transport button](https://github.com/irodrigob/ZAL30-ui5/blob/master/docs/zal30_ui5_edit_screen_button_transport.png)

Este icono solo aparece cuando la tabla tiene configurado que puede transporte el contenido y el sistema de SAP permite los transportes, sistemas de desarrollo. / This icon only appears when the table has configured that it can transport the content and the SAP system allows transports, development systems.

Y solo se habilitada cuando se selecciona filas cuyos datos están grabados en SAP. / And only enabled when you select rows whose data is saved in SAP.

Cuando se pulsa aparecerá la misma ventana de selección de la orden que en el procesos de grabar. El resultado del proceso se mostrará de la misma manera que el proceso de grabar. / When pressed, the same order selection window will appear as in the recording process. The result of the process will be displayed in the same way as the recording process.
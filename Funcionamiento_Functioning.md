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


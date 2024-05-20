## Crear un tag

Para la creación de tags se usaron 15 aproximaciones diferentes en los que se probaron diferentes pools de datos y casos de borde, a continuación se describen los diferentes pasos que se llevaron a cabo para cada escenario:

1. Loguearse
2. Ingresar a tags
3. Ingresar a nuevo tag
4. Ingresar un nombre
5. Ingresar el color
6. Ingresar un slug
7. Ingresar la descripción
8. Guardar el tag
9. Verificar el resultado del proceso

Y la estructura de los datos que se usaron para las 15 pruebas se describen en la siguiente tabla:

| metodo   | name       | color   | slug       | description        | resultado |
|----------|------------|---------|------------|--------------------|-----------|
| a-priori |            |         |            |                    | fallida   |
| a-priori |            |         |            | fqwfwdfqwd         | fallida   |
| a-priori |            |         | asdasd     | fqwfwdfqwd         | fallida   |
| a-priori |            | ffffff  | asdasd     | fqwfwdfqwd         | fallida   |
| a-priori | soyuntest1 |         |            |                    | exitosa   |
| a-priori | soyuntest2 | 00ff00  |            |                    | exitosa   |
| a-priori | soyuntest3 | xx33zz  |            |                    | fallida   |
| a-priori | soyuntest4 | ttt666  | soyunslug4 |                    | fallida   |
| a-priori | soyuntest5 | 00dd1c  | soyunslug5 |                    | exitosa   |
| a-priori | soyuntest6 | dd00ff  | soyunslug6 | soyunadescripcion3 | exitosa   |
| pseudo1  | valido     | valido  | valido     | valido             | exitosa   |
| pseudo2  | mayor a 191 caracteres           | valido             | valido                |  valido                       | fallida   |
| pseudo3  | valido                | valido             | mayor a 191 caracteres           | valido                   | fallida   |
| pseudo4  | valido                | valido             | valido                | mayor a 191 caracteres                   | fallida   |
| random   | aleatorio           | aleatorio        | aleatorio           | aleatorio                   | fallida   |



## Editar un tag

Para la edición de tags se usaron 15 aproximaciones diferentes en los que se probaron diferentes pools de datos y casos de borde, a continuación se describen los diferentes pasos que se llevaron a cabo para cada escenario:

1. Loguearse
2. Ingresar a tags
3. Seleccionar un tag aleatorio
4. Ingresar un nombre
5. Ingresar el color
6. Ingresar un slug
7. Ingresar la descripción
8. Guardar el tag
9. Verificar el resultado del proceso

Y la estructura de los datos que se usaron para las 15 pruebas se describen en la siguiente tabla:

| metodo   | name       | color   | slug       | description        | resultado |
|----------|------------|---------|------------|--------------------|-----------|
| a-priori |            |         |            |                    | fallida   |
| a-priori |            |         |            | fqwfwdfqwd         | fallida   |
| a-priori |            |         | asdasd     | fqwfwdfqwd         | fallida   |
| a-priori |            | ffffff  | asdasd     | fqwfwdfqwd         | fallida   |
| a-priori | soyuntest1 |         |            |                    | exitosa   |
| a-priori | soyuntest2 | 00ff00  |            |                    | exitosa   |
| a-priori | soyuntest3 | xx33zz  |            |                    | fallida   |
| a-priori | soyuntest4 | ttt666  | soyunslug4 |                    | fallida   |
| a-priori | soyuntest5 | 00dd1c  | soyunslug5 |                    | exitosa   |
| a-priori | soyuntest6 | dd00ff  | soyunslug6 | soyunadescripcion3 | exitosa   |
| pseudo1  | valido     | valido  | valido     | valido             | exitosa   |
| pseudo2  | mayor a 191 caracteres           | valido             | valido                |  valido                       | fallida   |
| pseudo3  | valido                | valido             | mayor a 191 caracteres           | valido                   | fallida   |
| pseudo4  | valido                | valido             | valido                | mayor a 191 caracteres                   | fallida   |
| random   | aleatorio           | aleatorio        | aleatorio           | aleatorio                   | fallida   |
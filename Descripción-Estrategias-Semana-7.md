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

## Logearse

Para la creacion de post se usaron 7 aproximaciones diferentes en los que se probaron diferentes pools de datos y casos de borde, a continuación se describen los diferentes pasos que se llevaron a cabo para cada escenario:

1. Loguearse
2. Ingresar un email
3. Ingresar una contraseña
4. Realizar el login

Y la estructura de los datos que se usaron para las 7 pruebas se describen en la siguiente tabla:

| metodo| email | password | status |
|------|--------|---------|-----------|
| A priori| admin@example.com      | admin12345 | exitoso |
| A priori| incorrecto@example.com | admin12345 | fallido |
| A priori|                        |            | fallido |
| A priori| admin@example.com      |            | fallido |
| A priori|                        | admin12345 | fallido |
|pseudo| pseudo                 | pseudo     | fallido |
|random| random                 | random     | fallido |

## Crear un post

Para la creacion de post se usaron 5 aproximaciones diferentes en los que se probaron diferentes pools de datos y casos de borde, a continuación se describen los diferentes pasos que se llevaron a cabo para cada escenario:

1. Loguearse
2. Ingresar a post
3. Ingresar un titulo
4. Ingresar un contenido
5. Verificar el resultado del proceso

Y la estructura de los datos que se usaron para las 5 pruebas se describen en la siguiente tabla:

|metodo| titulo                     | contenido                                        | status  |
|-----|-----|-----|----|
| A priori | Pruebas automatizadas      | Las pruebas automatizadas son muy importantes... | exitoso |
| A priori |                            | Las pruebas automatizadas son muy importantes... | exitoso |
| A priori | Pruebas automatizadas      |                                                  | exitoso |
| pseudo| pseudo                     | pseudo                                           | exitoso |
| random | random                     | random                                           | exitoso |

## Crear una pagina

Para la creacion de pagina se usaron 5 aproximaciones diferentes en los que se probaron diferentes pools de datos y casos de borde, a continuación se describen los diferentes pasos que se llevaron a cabo para cada escenario:

1. Loguearse
2. Ingresar a paginas
3. Ingresar un titulo
4. Ingresar un contenido
5. Verificar el resultado del proceso

Y la estructura de los datos que se usaron para las 5 pruebas se describen en la siguiente tabla:

|metodo| titulo                     | contenido                                        | status  |
|-----|-----|-----|----|
| A priori | Pruebas automatizadas      | Las pruebas automatizadas son muy importantes... | exitoso |
| A priori |                            | Las pruebas automatizadas son muy importantes... | exitoso |
| A priori | Pruebas automatizadas      |                                                  | exitoso |
| pseudo| pseudo                     | pseudo                                           | exitoso |
| random | random                     | random                                           | exitoso |

## Crear una usuario

Para la creacion de un usuario se usaron 15 aproximaciones diferentes en los que se probaron diferentes pools de datos y casos de borde, a continuación se describen los diferentes pasos que se llevaron a cabo para cada escenario:

1. Loguearse
2. Ingresar a miembros
3. Ingresar un nombre
4. Ingresar un correo
5. Ingresar un label
6. Ingresar una nota
7. Guardar el miembro

Y la estructura de los datos que se usaron para las 15 pruebas se describen en la siguiente tabla:

|metodo| nombre | email | label | nota | status  |
|----|----|-----|-----|----|----|
| A priori| Jhon Doe | jhon@example.com | Ingeniero | Ingeniero tiktoker | fallido |
| A priori|          |                  |           |                    | fallido |
| A priori| Jhon Doe | jhon@example.com |           |                    | fallido |
| A priori| Jhon Doe |                  |           |                    | fallido |
| A priori|          | jhon@example.com |           |                    | fallido |
| A priori|          |                  | Ingeniero |                    | fallido |
| A priori|          |                  |           | Ingeniero tiktoker | fallido |
|pseudo| Jhon Doe | pseudo           | Ingeniero | Ingeniero tiktoker | exitoso |
|pseudo| pseudo   | pseudo           | pseudo    | pseudo             | fallido |
|pseudo| pseudo   | pseudo           |           |                    | fallido |
|random| random   | random           |           |                    | fallido |
|random| random   | random           | random    | random             | fallido |
|random|          |                  | random    |                    | fallido |
|random|          |                  |           | random             | fallido |
|pseudo| Jhon Doe | pseudo | Ingeniero | 123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890 | fallido |



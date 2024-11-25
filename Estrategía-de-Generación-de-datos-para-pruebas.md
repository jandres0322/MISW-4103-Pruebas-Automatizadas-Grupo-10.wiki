Se construyeron 120 escenarios implementado 3 estrategias de generación de datos :

* (i) pool de datos a-priori
* (ii) pool de datos (pseudo) aleatorio dinámico
* (iii) escenario aleatorio.

A continuación se detallan cada una de las estrategias y los escenarios de cada una:

# Estrategia de pool de datos a-priori

Para la estrategia se utilizo la herramienta Mackaroo, permite crear y generar pools de datos con anticipación generando un archivo .json con los datos requeridos para la ejecución de los escenarios correspondientes.

![image](https://github.com/user-attachments/assets/39124f6d-13b0-40ca-a32b-75f063d9ae48)

Los archivos JSON son descargados y adjuntados la carpeta `cypress/cypress/fixtures/data`.

### Escenarios de prueba
### Escenarios Realizados en Cypress
| ID        | Escenario                                                   | Funcionalidad     | Tipo de escenario  | Errores encontrados (Id de las incidencias) |
|-----------|-------------------------------------------------------------|-------------------|---------------------|---------------------------------------------|
| EP-001    | Crear cuenta en Ghost con campos del registro vacíos         | Crear Cuenta en Ghost | Negativo            |                                             |
| EP-002    | Crear cuenta en Ghost con correo electrónico inválido        | Crear Cuenta en Ghost | Negativo            |                                             |
| EP-003    | Crear cuenta en Ghost con contraseña menor a 3 caracteres    | Crear Cuenta en Ghost | Negativo            |                                             |
| EP-004    | Crear cuenta en Ghost con los campos diligenciados correctamente | Crear Cuenta en Ghost | Positivo         |                                             |
| EP-005    | Crear página sin agregar el título de la página              | Crear página       | Negativo            |                                             |
| EP-006    | Crear página diligenciando todos los campos correctamente    | Crear página       | Positivo            |                                             |
| EP-007    | Crear tag con campos inválidos                               | Gestionar tag      | Negativo            |                                             |
| EP-008    | Crear tag con campo de color inválido                        | Gestionar tag      | Negativo            |                                             |
| EP-009    | Crear tag con los campos diligenciados correctamente         | Gestionar tag      | Positivo            |                                             |
| EP-010    | Escribir un post sin agregar el título del post              | Crear post         | Negativo            | [[#PAG2C-99] Validación del campo _Excerpt_ en la creación de páginas.pdf](https://github.com/user-attachments/files/17896989/PAG2C-99.Validacion.del.campo._Excerpt_.en.la.creacion.de.paginas.pdf)                                            |
| EP-011    | Escribir un post con todos los campos diligenciados pero programado | Crear post   | Positivo            |                                           |
| EP-012    | Crear un post con todos los campos diligenciados             | Crear post         | Positivo            |                                           |
| EP-013    | Escribir un post con todos los campos diligenciados agregando una imagen desde el dispositivo | Crear post | Positivo |                                             |
| EP-014    | Editar post agregando imagen desde Unsplash                  | Editar post        | Positivo            |                                             |
| EP-015    | Editar post agregando tag creado previamente                 | Editar post        | Positivo            |  [[#PAG2C-102] Error _Unknown Error_ al intentar publicar un post.pdf](https://github.com/user-attachments/files/17896977/PAG2C-102.Error._Unknown.Error_.al.intentar.publicar.un.post.pdf)                                             |
| EP-016    | Crear miembro con campos inválidos                           | Crear miembro      | Negativo            |                                             |
| EP-017    | Crear miembro administrador de manera correcta               | Crear miembro      | Positivo            |                                             |
| EP-018    | Crear miembro con campos diligenciados correctamente         | Crear miembro      | Positivo            |                                             |
| EP-019    | Crear miembros mediante el archivo CSV ingresando en el archivo un correo electrónico con formato inválido | Crear miembro | Negativo | |
| EP-020    | Crear dos miembros mediante el archivo CSV                   | Crear miembro      | Positivo            |                                             |


# Estrategia de pool de datos pseudoAleatoriosDinámico

Los escenarios descritos a continuación fueron implementados con Kraken. Obtenemos los valores necesarios para las pruebas antes de iniciarlas, lo que nos permite disponer de ellos durante todo el escenario. Esto facilita la comparación de los valores y asegura que los escenarios se ejecuten correctamente.

Los archivos correspondientes a los escenarios se encuentran en la ruta: data_pools_dinamicos

![image](https://github.com/user-attachments/assets/7326720f-4c35-4beb-a0b5-2cadd9720d2a)

### Apis generadas para data pools
Las apis utilizadas para las pruebas son las siguientes:

[Para members](https://my.api.mockaroo.com/ghost_member.json?key=e7ea47e0)

[Para Tags](https://my.api.mockaroo.com/ghost_tags.json?key=e7ea47e0)

[Para Tags con Meta Data](https://my.api.mockaroo.com/ghost_tags_meta.json?key=e7ea47e0)

**Configuración de Ejecución**
   
   Abre el archivo properties.json y cambia las credenciales: url, username, y password según tu configuración de ambiente.
   
**Ejecutar pruebas**

   Abrir el archivos properties.json y cambiar las credenciales: url, username y password según haya configurado el ambiente.

   Para ejecutar las pruebas con Kraken, utiliza el siguiente comando en tu terminal gitbash:
  ```bash
   ./node_modules/kraken-node/bin/kraken-node run
   ```

   Ejecutar los escenarios de forma individual de la siguiente manera: 

   ```bash
   ./node_modules/kraken-node/bin/kraken-node run EP-001-DP.feature --properties=properties.json
   ```


## Escenarios de Pruebas:

### Escenarios Realizados en Kraken
| **ID** | **Feature** | **Escenario**                                                   |**api** | Generador de datos| Ubicación| Bug reportado en jira|
|--------|-------------|-----------------------------------------------------------------|-------------|-------------|-------------|-------------|
| EP-001-DP    | Member | Crear un nuevo miembro con datos válidos.                               | Kraken | Mockaroo |\data_pools_dinamicos\member\EP-001-DP.feature||
| EP-002-DP  | Member | No debe agregar miembro con correo vacío                      |Kraken|Mockaroo |\data_pools_dinamicos\member\EP-002-DP.feature||
| EP-003-DP    | Member | No debe agregar miembro con correo en un formato no permitido                                                  |Kraken|Mockaroo |\data_pools_dinamicos\member\EP-003-DP.feature||
| EP-004-DP    | Member | No debe agregar miembro con nota mayor a 500 caracteres                                                  |Kraken|Mockaroo |\data_pools_dinamicos\member\EP-004-DP.feature||
| EP-005-DP    | Member | No debe agregar miembro con datos peligrosos en name                                                  |Kraken|Mockaroo |\data_pools_dinamicos\member\EP-005-DP.feature| [Jira](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-96?atlOrigin=eyJpIjoiMzM0MTA3MWIyMDRmNGQ5YjgyMzU4OWI1MmI0ZjdjMTAiLCJwIjoiaiJ9) [HU-Registro-Comandos-Peligrosos-Miembro.pdf](https://github.com/user-attachments/files/17880186/HU-Registro-Comandos-Peligrosos-Miembro.pdf)|
| EP-006-DP    | Tags | Crear tags con datos correctos                                                  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-006-DP.feature| |
| EP-007-DP    | Tags | No debe agregar tags con name vacío                                        |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-007-DP.feature| |
| EP-008-DP    | Tags | No debe agregar tags con descripción mayor a 500 caracteres                                       |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-008-DP.feature| |
| EP-009-DP    | Tags | No debe agregar tags con datos peligrosos en name                                       |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-009-DP.feature| [Jira](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-97?atlOrigin=eyJpIjoiZmQyNWJmMjZmNWM3NGY0ZWJmOGJkMzlkODI3M2NmNmEiLCJwIjoiaiJ9)  [HU-Restricción de datos peligrosos en la creación de tags..pdf](https://github.com/user-attachments/files/17882019/HU-Restriccion.de.datos.peligrosos.en.la.creacion.de.tags.pdf)|
| EP-010-DP    | Tags | No debe agregar tags con slug mayor a 191 caracteres                                       |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-010-DP.feature| |
| EP-011-DP    | Tags Meta Data | Crear tags y Meta Data con datos correctos                                                |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-011-DP.feature| |
| EP-012-DP    | Tags Meta Data | Crear tags y Meta Data con Meta title mayor a 77 caracteres                                            |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-012-DP.feature| [Jira](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-98?atlOrigin=eyJpIjoiOTEzYjIxNzAwNDhhNDY2YWIwMDA0OGFlMjYyZDk5N2MiLCJwIjoiaiJ9) [HU-Mensaje predeterminado para límite de caracteres en Meta title.pdf](https://github.com/user-attachments/files/17891837/HU-Mensaje.predeterminado.para.limite.de.caracteres.en.Meta.title.pdf)|
| EP-013-DP    | Tags Meta Data | Crear tags y Meta Data con Url sin formato https                                               |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-013-DP.feature| |
| EP-014-DP    | Tags Meta Data | No debe agregar tags en Meta Data con datos peligrosos en title |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-014-DP.feature| [Jira](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-100?atlOrigin=eyJpIjoiMzMxZDMzOTJiNDk4NDNiOWJjMmJjZWQ5ZjVlNzA3ZDgiLCJwIjoiaiJ9) [HU- Restringir la adición de tags con datos peligrosos en el campo title.pdf](https://github.com/user-attachments/files/17895658/HU-.Restringir.la.adicion.de.tags.con.datos.peligrosos.en.el.campo.title.pdf)|
| EP-015-DP    | Tags Meta Data | Debe agregar tags en Meta Data con datos vacío en title |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-015-DP.feature| |
| EP-016-DP    | Tags Meta Data | Debe agregar tags en Meta Data con datos vacío en rul |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-016-DP.feature| |
| EP-017-DP    | Tags  | En editar del tag, con nombre de tag vacío,  debe presentar el mensaje de error  en pantalla:'You must specify a name for the tag.' |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-017-DP.feature| |
| EP-018-DP    | Tags  | En editar del tag, con nombre de tag mayor a 191,  debe presentar el mensaje de error  en pantalla:'Tag names cannot be longer than 191 characters.' |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-018-DP.feature| |
| EP-019-DP    | Tags  | En editar del tag, con nombre de tag entre 1 -190,  debe dejar editar |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-019-DP.feature| |
| EP-020-DP    | Tags  | En editar del tag, con slug mayor a 191 caracteres , debe presentar el mensaje de error  en pantalla:'URL cannot be longer than 191 characters.' |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-020-DP.feature| |
| EP-021-DP    | Tags | En editar del tag, con descripción mayor a 500 caracteres , debe presentar el mensaje de error en pantalla:'Description cannot be longer than 500 characters.' |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-021-DP.feature| |
| EP-022-DP    | Tags Meta Data | En editar del tag y en Meta Data, con datos vacío en Meta title |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-022-DP.feature| |
| EP-023-DP    | Tags Meta Data | En editar del tag y en Meta Data, con datos con mas de 300 catracteres en Meta title, debe presetnar el mensaje:'Meta Title cannot be longer than 300 characters.'  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-023-DP.feature| |
| EP-024-DP    | Tags Meta Data | En editar del tag y en Meta Data, con datos con mas de 500 catracteres en Meta descripcion, debe presetnar el mensaje:'Meta Description cannot be longer than 500 characters..'  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-024-DP.feature| |
| EP-025-DP    | Tags Meta Data | En editar del tag y en Meta Data, con datos entre 1 y 500 catracteres en Meta descripcion, debe dejarlo editar.'  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-025-DP.feature| |
| EP-026-DP    | Tags Meta Data | En editar del tag y en Meta Data, con dato vacio en Meta descripcion, debe dejarlo editar.  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-026-DP.feature| |
| EP-027-DP    | Tags Meta Data | En editar del tag y en Meta Data, con dato vacio en Meta Canonical URL, debe dejarlo editar.  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-027-DP.feature| |
| EP-028-DP    | Tags Meta Data | En editar del tag y en Meta Data, con dato no formato url en Meta Canonical URL, debe mostrar un mensaje de dato no valido: 'The url should be a valid url'.  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-028-DP.feature| |
| EP-029-DP    | Tags Meta Data | En editar del tag y en Meta Data, con dato url mayor a 300 en Meta Canonical URL, debe mostrar un mensaje de dato no valido: 'The url should be a valid url'.  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-029-DP.feature|  [Jira](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-101?atlOrigin=eyJpIjoiOTlhNjI3MWQ1ZWFmNDMyN2E3MWViNWUyYWNkNTQ1OGMiLCJwIjoiaiJ9) [HU- Validación de longitud para Meta Canonical URL en la edición de Tags.pdf](https://github.com/user-attachments/files/17896629/HU-.Validacion.de.longitud.para.Meta.Canonical.URL.en.la.edicion.de.Tags.pdf)|
| EP-030-DP    | Tags Meta Data | En editar del tag y en Meta Data, con dato formato url valida  en Meta Canonical URL, debe dejar editar.  |Kraken|Mockaroo |\data_pools_dinamicos\tags\EP-030-DP.feature| |



### Escenarios Realizados en Cypress
| ID        | Escenario                                                   | Funcionalidad     | Tipo de escenario  | Errores encontrados (Id de las incidencias) |
|-----------|-------------------------------------------------------------|-------------------|---------------------|---------------------------------------------|
| EP-001    | Crear cuenta en Ghost con campos del registro vacíos         | Crear Cuenta en Ghost | Negativo            |                                             |
| EP-002    | Crear cuenta en Ghost con correo electrónico inválido        | Crear Cuenta en Ghost | Negativo            |                                             |
| EP-003    | Crear cuenta en Ghost con contraseña menor a 3 caracteres    | Crear Cuenta en Ghost | Negativo            |                                             |
| EP-004    | Crear cuenta en Ghost con los campos diligenciados correctamente | Crear Cuenta en Ghost | Positivo         |                                             |
| EP-005    | Crear página sin agregar el título de la página              | Crear página       | Negativo            |                                             |
| EP-006    | Crear página diligenciando todos los campos correctamente    | Crear página       | Positivo            |                                             |
| EP-007    | Crear tag con campos inválidos                               | Gestionar tag      | Negativo            |                                             |
| EP-008    | Crear tag con campo de color inválido                        | Gestionar tag      | Negativo            |                                             |
| EP-009    | Crear tag con los campos diligenciados correctamente         | Gestionar tag      | Positivo            |                                             |
| EP-010    | Escribir un post sin agregar el título del post              | Crear post         | Negativo            | [[#PAG2C-99] Validación del campo _Excerpt_ en la creación de páginas.pdf](https://github.com/user-attachments/files/17896989/PAG2C-99.Validacion.del.campo._Excerpt_.en.la.creacion.de.paginas.pdf)                                            |
| EP-011    | Escribir un post con todos los campos diligenciados pero programado | Crear post   | Positivo            |                                           |
| EP-012    | Crear un post con todos los campos diligenciados             | Crear post         | Positivo            |                                           |
| EP-013    | Escribir un post con todos los campos diligenciados agregando una imagen desde el dispositivo | Crear post | Positivo |                                             |
| EP-014    | Editar post agregando imagen desde Unsplash                  | Editar post        | Positivo            |                                             |
| EP-015    | Editar post agregando tag creado previamente                 | Editar post        | Positivo            |  [[#PAG2C-102] Error _Unknown Error_ al intentar publicar un post.pdf](https://github.com/user-attachments/files/17896977/PAG2C-102.Error._Unknown.Error_.al.intentar.publicar.un.post.pdf)                                             |
| EP-016    | Crear miembro con campos inválidos                           | Crear miembro      | Negativo            |                                             |
| EP-017    | Crear miembro administrador de manera correcta               | Crear miembro      | Positivo            |                                             |
| EP-018    | Crear miembro con campos diligenciados correctamente         | Crear miembro      | Positivo            |                                             |
| EP-019    | Crear miembros mediante el archivo CSV ingresando en el archivo un correo electrónico con formato inválido | Crear miembro | Negativo | |
| EP-020    | Crear dos miembros mediante el archivo CSV                   | Crear miembro      | Positivo            |                                             |



# Estrategia de pool de datos aleatorios

**pool de datos (pseudo)**

Para la funcionalidad de Tags con Kraken, generando variables por medio de Faker y reutilizando estas variables dentro de algunos de los escenarios.

### Escenarios Realizados en Kraken
| **ID** | **Feature** | **Escenario**                                                   |**api** | Generador de datos| Ubicación| Bug reportado en jira|
|--------|-------------|-----------------------------------------------------------------|-------------|-------------|-------------|-------------|
| EP-031-DP    | Tags | Crear un tag                          | Kraken | Facker |\data_aleatoreos\tags\EP-031-DP.feature||
| EP-032-DP    | Tags | Editar tag                                        |Kraken| Facker |\data_aleatoreos\tags\EP-032-DP.feature| |
| EP-033-DP    | Tags | Crear tag con slug vacio y campos aleatorio válido                                        |Kraken| Facker |\data_aleatoreos\tags\EP-033-DP.feature| |
| EP-034-DP    | Tags | Crear tag con note vacio y campos aleatorio válido                                        |Kraken| Facker |\data_aleatoreos\tags\EP-034-DP.feature| |
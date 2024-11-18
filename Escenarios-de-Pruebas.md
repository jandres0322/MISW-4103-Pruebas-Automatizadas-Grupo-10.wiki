# Escenarios de pruebas

| ID        | Escenario               | Funcionalidad                                 | Tipo de escenario  | Estado Kraken  | Estado Cypress  | VRT |Errores encontrados  (Id de las incidencias)|
|-----------|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------- |-----------|-------|-------|-------|
| EP-001    | Crear cuenta en Ghost con campos del registro vacíos     | Crear Cuenta en Ghost | Negativo  |  Realizado|Realizado | Kraken - ResembleJS||
| EP-002    | Crear cuenta en Ghost con correo electronico invalido     | Crear Cuenta en Ghost | Negativo  |Realizado| Realizado | Kraken - ResembleJS||
| EP-003    | Crear cuenta en Ghost con contraseña menor a 3 caracteres     | Crear Cuenta en Ghost | Negativo  |Realizado| Realizado |||
| EP-004    | Crear cuenta en Ghost con los campos diligenciados correctamente     | Crear Cuenta en Ghost | Positivo  |Realizado|Realizado | Kraken - ResembleJS |[Iddue PAG2C-93](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-93?atlOrigin=eyJpIjoiOWE1NmZmMTU4OWI3NGE2NjhiMTZkMjU0MzJlODYyMzAiLCJwIjoiaiJ9) [Error EP004.pdf](https://github.com/user-attachments/files/17787540/Error.EP004.pdf)|
| EP-005    | Crear pagina sin agregar el titulo de la página     | Crear pagina | Negativo  |Realizado| Realizado | Kraken - ResembleJS |[Error EP005](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-94?atlOrigin=eyJpIjoiODlmNWY0MTY2YTYzNDAxNzg1ZWYwMGU3ZGYxY2U4NzAiLCJwIjoiaiJ9)   [Error EP005.pdf](https://github.com/user-attachments/files/17787820/Error.EP005.pdf) |
| EP-006    | Crear pagina diligenciado todos los campos correctamente     | Crear pagina | Positivo  |Realizado| Realizado | Kraken - ResembleJS| [Issue PAG2C-92](https://uniandes-pruebas-automatizadas-2024-z95djm2g.atlassian.net/browse/PAG2C-92?atlOrigin=eyJpIjoiNjgxNjgwMDdhZDMwNDQ0MWFiMWIxNmFjMWRhMGFjOGEiLCJwIjoiaiJ9) [Error EP006.pdf](https://github.com/user-attachments/files/17787522/Error.EP006.pdf) |
| EP-007    | Crear tag con campos invalidos     | Gestionar tag | Negativo  |Realizado| Realizado |Cypress||
| EP-008    | Crear tag con campo de color invalido     | Gestionar tag | Negativo  |Realizado| Realizado |||
| EP-009    | Crear tag con los campos diligenciados correctamente     | Gestionar tag | Positivo  |Realizado| Realizado |||
| EP-010    | Escribir un post sin agregar el titulo del post     | Crear post | Negativo  |Realizado|Realizado ||
| EP-011    | Escribir un post con todos los campos diligenciados pero programado     | Crear post | Positivo  |Realizado| Realizado |Cypress||
| EP-012    | Crear un post con todos los campos diligenciados     | Crear post | Positivo  | Realizado| Realizado |||
| EP-013    | Escribir un post con todos los campos diligenciados agregando una imagen desde el dispositivo       | Crear post | Positivo |Realizado| Realizado |||
| EP-014    | Editar post agregando imagen desde unplash     | Editar post | Positivo  |Realizado| Realizado |||
| EP-015    | Editar post agregando tag creado previamente     | Editar post | Positivo  |Realizado| Realizado |||
| EP-016    | Crear miembro con campos invalidos     | Crear miembro | Negativo  |Realizado| Realizado |Cypress||
| EP-017    | Crear miembro administrador de manera correcta     | Crear miembro | Positivo  || Realizado |||
| EP-018    | Crear miembro con campos diligenciados correctamente     | Crear miembro | Positivo  |Realizado| Realizado |Cypress||
| EP-019    | Crear miembros mediante el archivo CSV ingresando en el archivo un correo electronico con formato invalido     | Crear miembro | Negativo  || |||
| EP-020    | Crear dos miembros mediante el archivo CSV     | Crear miembro | Positivo  || Realizado |Cypress||

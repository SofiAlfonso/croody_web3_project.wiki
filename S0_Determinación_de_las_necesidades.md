# Requisitos Funcionales

## Listado de Requisitos funcionales
### 1.	Autenticación y sesión de usuario
RF-01. Conexión de wallet
> La aplicación debe permitir que el usuario se autentique mediante una billetera digital compatible, sin necesidad de crear usuario y contraseña tradicionales.

RF-02. Desconexión de wallet
> La aplicación debe permitir al usuario desconectar su wallet en cualquier momento.

RF-03. Persistencia de sesión de wallet
> El sistema debe mantener la sesión del usuario mientras su wallet se encuentre conectada.
 
### 2.	Visualización y gestión de NFTs del usuario
RF-04. Consulta de NFTs del usuario
> El sistema debe permitir al usuario visualizar todos los NFTs asociados a su dirección en la blockchain en formato de galería.

RF-05. Visualización de metadata del NFT
> Para cada NFT, la aplicación debe mostrar su nombre, descripción, imagen y atributos, obtenidos desde IPFS.

RF-06. Detalle de NFT
> El usuario debe poder acceder a una vista detallada de un NFT específico.
 
### 3.	Creación (mint) de NFTs
RF-07. Carga de recursos del NFT
> El sistema debe permitir al usuario cargar los archivos necesarios para la creación de un NFT (imagen y datos descriptivos) mediante un formulario.

RF-08. Almacenamiento en IPFS
> La aplicación debe almacenar los recursos y la metadata del NFT en IPFS y obtener su identificador (hash).

RF-09. Creación del NFT en blockchain
> El sistema debe permitir al usuario crear (mintear) un NFT registrando su referencia (tokenURI) en un smart contract.

RF-10. Confirmación visual de creación de NFT
> La aplicación debe mostrar una confirmación visual cuando el NFT haya sido creado exitosamente.
 
### 4.	Marketplace y exploración de NFTs
RF-11. Pantalla de inicio (Home)
> El sistema debe mostrar una pantalla de inicio donde se presenten NFTs destacados y subastas activas.

RF-12. Exploración de NFTs
> El sistema debe permitir a los usuarios visualizar NFTs disponibles en el marketplace.

RF-13. Visualización de información del marketplace
> Para cada NFT listado, la aplicación debe mostrar información relevante como precio, estado y propietario actual.

RF-14. Filtrado y búsqueda
> El sistema debe permitir filtrar y buscar NFTs según criterios definidos (ej. categoría, estado o creador).

RF-15. Compra directa de NFT
> El sistema debe permitir a un usuario comprar un NFT a un precio fijo definido por el vendedor, mediante una transacción firmada con su wallet.
 
### 5.	Subastas de NFTs
RF-16. Creación de subasta
> El sistema debe permitir al propietario de un NFT crear una subasta definiendo condiciones como precio inicial y duración.

RF-17. Visualización de subastas activas
> La aplicación debe permitir visualizar las subastas activas junto con su información actualizada.

RF-18. Pantalla de detalle de subasta
> La aplicación debe mostrar una vista detallada de la subasta con información actualizada.

RF-19. Visualización de historial de pujas
> El sistema debe mostrar el historial de pujas realizadas en una subasta.

RF-20. Realización de pujas
> El sistema debe permitir a los usuarios realizar pujas sobre una subasta activa mediante transacciones firmadas con su wallet, donde cada puja debe ser obligatoriamente más alta que la anterior.

RF-21. Actualización del estado de subasta
> El sistema debe reflejar en tiempo real o cuasi-real los cambios de estado de una subasta.

RF-22. Cierre automático de subasta
> La subasta debe cerrarse automáticamente al cumplirse el tiempo establecido, según la lógica del smart contract, transfiriendo el dinero al vendedor y el NFT al último pujador.

RF-23. Cancelación de la subasta
> El creador de la subasta debe poder cancelarla si esta aún no se encuentra cerrada, manteniendo el NFT en su propiedad.
 
### 6.	Token del sistema (coin propia)
RF-24. Visualización de saldo del token
> El sistema debe permitir al usuario visualizar el saldo de la moneda propia del sistema asociada a su wallet.

RF-25. Actualización del saldo
> La aplicación debe actualizar el saldo del usuario cuando se confirme una transacción que afecte su balance.

RF-26. Envío de tokens a otro usuario
> El sistema debe permitir al usuario enviar la moneda propia del sistema a otra dirección de wallet.

RF-27. Validación de saldo suficiente
> El sistema debe validar que el usuario cuente con saldo suficiente antes de permitir una transferencia.

RF-28. Formulario de envío de tokens
> El sistema debe mostrar un formulario donde el usuario pueda ingresar la dirección destino y el monto a transferir.

RF-29. Visualización del historial de transacciones
> El sistema debe permitir al usuario visualizar un historial de transferencias entrantes y salientes del token del sistema.

RF-30. Validación de formato de dirección
> El sistema debe validar que la dirección destino tenga un formato válido antes de ejecutar una transferencia.

RF-31. Prevención de autoenvío
> El sistema debe advertir al usuario si intenta enviar tokens a su propia dirección.
 
### 7️. Interacción, estados y feedback al usuario
RF-32. Visualización de estados de carga
> La aplicación debe mostrar indicadores de carga mientras se consultan datos desde la blockchain, IPFS o backend.

RF-33. Mensajes de error y validación
> El sistema debe mostrar mensajes claros ante errores de conexión, transacciones fallidas o datos inválidos.

RF-34. Confirmación de transacciones
> La aplicación debe mostrar el estado de las transacciones (pendiente, confirmada o fallida).

RF-35. Mensajes de confirmación
> El sistema debe mostrar mensajes de confirmación antes de ejecutar acciones críticas como subastar un NFT o enviar tokens.
 
### 8️. Backend e integración técnica
RF-36. Indexación de NFTs y subastas
> El backend debe indexar NFTs y subastas a partir de eventos emitidos por la blockchain.

RF-37. Exposición de endpoints de consulta
> El backend debe exponer endpoints para consultar NFTs, subastas y metadata indexada.

RF-38. Manejo de errores de blockchain
> El backend debe manejar errores de conexión o lectura desde la blockchain.

RF-39. Sincronización con IPFS
> El backend debe facilitar la recuperación de metadata almacenada en IPFS.
 
### 9️. Seguridad funcional
RF-40. Firma obligatoria de transacciones
> Toda acción que modifique el estado de la blockchain debe requerir la firma explícita del usuario.

## Proceso

Para el proceso de definición de los requisitos funcionales se realizó una primera aproximación mediante un **Brainstorming** basado en un [documento](https://eafit-my.sharepoint.com/:b:/g/personal/asalfonsom_eafit_edu_co/IQDWsvt4eSP_TocvE1dSRqkFAY49tmgorlL1dzovR70RNuo?e=GR5alG) que el P.O nos compartió, esta lluvia de ideas se dio durante la primera weekly del equipo, en la cual  participamos todos los miembros exceptuando al P.O. Allí pudimos poner en contraste la definición que cada uno tenía del proyecto y logramos llegar a la redacción de Casos de uso básico sobre los cuáles se fueron construyendo los requisitos.

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/7e307968-bc7a-4aa1-8cac-040ccbe2a539" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/4664f3a3-8c12-4b1c-a24d-c6e8506716d2" />


El segundo espacio en el que pudimos aterrizar los requisitos que la página necesita satisfacer se dio el 31/01/2026 de manera virtual junto al P.O, aquí compartimos los casos de uso con los que habíamos concluido, además de unos mocks o pantallas iniciales (no funcionales) que ayudaban a dar una idea de qué flujo tendrá el usuario dentro de la aplicación y de las funcionalidades que este va a poder realizar en el sistema. Las técnicas usadas durante este espacio pueden definirse como Entrevista y  exploración de prototipos.

<img width="400" height="300" alt="Captura de pantalla 2026-02-10 a la(s) 1 43 59 p m" src="https://github.com/user-attachments/assets/ca9ba653-abaa-45ab-8ab0-073dd3600b38" />
<img width="400" height="300" alt="Captura de pantalla 2026-02-10 a la(s) 1 44 13 p m" src="https://github.com/user-attachments/assets/02fb7b74-c908-44c3-9ea1-2337e70cda5a" />
<img width="400" height="300" alt="Captura de pantalla 2026-02-10 a la(s) 1 44 32 p m" src="https://github.com/user-attachments/assets/f58e943e-244e-4704-b3f6-20b7d3b58d9d" />


El tercer acercamiento se dio durante la clase presencial realizada el 04/02/2026, en este espacio pudimos iniciar la creación del User Story Mapping y crear herramientas como el mapa de empatía que nos ayudó a comprender el `dolor` de nuestros usuarios y público objetivo, aproximándonos a un entendimiento más profundo de sus necesidades y por ende de lo que la aplicación debía satisfacer. En este espacio participó todo el equipo exceptuando el P.O.
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/4a043b0d-9c21-416a-8de1-70edb6f4349e" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/58ea24b3-025b-45d1-8221-e79a4c783132" />

Finalmente, los requisitos funcionales fueron definidos luego de la realización del user story mapping a cargo de Ana Sofia Alfonso M. y se compartieron durante una reunión grupal para aprobarlos el 10/02/2026. 

![PHOTO-2026-02-10-11-47-00](https://github.com/user-attachments/assets/e3f8752f-5fd7-4537-8ab9-e521efac83b1)


 



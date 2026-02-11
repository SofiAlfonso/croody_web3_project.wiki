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
 
RF-07. Enviar NFT
> El sistema debe permitir a un usuario enviar un NFT propio a la wallet de otro usuario.
 
### 3.	Marketplace y exploración de NFTs
RF-08. Pantalla de inicio (Home)
> El sistema debe mostrar una pantalla de inicio donde se presenten NFTs destacados y subastas activas.

RF-09. Exploración de NFTs
> El sistema debe permitir a los usuarios visualizar NFTs disponibles en el marketplace.

RF-10. Visualización de información del marketplace
> Para cada NFT listado, la aplicación debe mostrar información relevante como precio, estado y propietario actual.

RF-11. Filtrado y búsqueda
> El sistema debe permitir filtrar y buscar NFTs según criterios definidos (ej. categoría, estado o creador).

 
### 4.	Subastas de NFTs
RF-12. Creación de subasta
> El sistema debe permitir al propietario de un NFT crear una subasta definiendo condiciones como precio inicial y duración.

RF-13. Visualización de subastas activas
> La aplicación debe permitir visualizar las subastas activas junto con su información actualizada.

RF-14. Pantalla de detalle de subasta
> La aplicación debe mostrar una vista detallada de la subasta con información actualizada.

RF-15. Visualización de historial de pujas
> El sistema debe mostrar el historial de pujas realizadas en una subasta.

RF-16. Realización de pujas
> El sistema debe permitir a los usuarios realizar pujas sobre una subasta activa mediante transacciones firmadas con su wallet, donde cada puja debe ser obligatoriamente más alta que la anterior.

RF-17. Actualización del estado de subasta
> El sistema debe reflejar en tiempo real o cuasi-real los cambios de estado de una subasta.

RF-18. Cierre automático de subasta
> La subasta debe cerrarse automáticamente al cumplirse el tiempo establecido, según la lógica del smart contract, transfiriendo el dinero al vendedor y el NFT al último pujador.

RF-19. Cancelación de la subasta
> El creador de la subasta debe poder cancelarla si esta aún no se encuentra cerrada, manteniendo el NFT en su propiedad.
 
### 5.	Token del sistema (coin propia)
RF-20. Visualización de saldo del token
> El sistema debe permitir al usuario visualizar el saldo de la moneda propia del sistema asociada a su wallet.

RF-21. Actualización del saldo
> La aplicación debe actualizar el saldo del usuario cuando se confirme una transacción que afecte su balance.

RF-22. Envío de tokens a otro usuario
> El sistema debe permitir al usuario enviar la moneda propia del sistema a otra dirección de wallet.

RF-23. Validación de saldo suficiente
> El sistema debe validar que el usuario cuente con saldo suficiente antes de permitir una transferencia.

RF-24. Formulario de envío de tokens
> El sistema debe mostrar un formulario donde el usuario pueda ingresar la dirección destino y el monto a transferir.

RF-25. Visualización del historial de transacciones
> El sistema debe permitir al usuario visualizar un historial de transferencias entrantes y salientes del token del sistema.

RF-26. Validación de formato de dirección
> El sistema debe validar que la dirección destino tenga un formato válido antes de ejecutar una transferencia.

RF-27. Prevención de autoenvío
> El sistema debe advertir al usuario si intenta enviar tokens a su propia dirección.
 
### 6. Interacción, estados y feedback al usuario
RF-28. Visualización de estados de carga
> La aplicación debe mostrar indicadores de carga mientras se consultan datos desde la blockchain, IPFS o backend.

RF-29. Mensajes de error y validación
> El sistema debe mostrar mensajes claros ante errores de conexión, transacciones fallidas o datos inválidos.

RF-30. Confirmación de transacciones
> La aplicación debe mostrar el estado de las transacciones (pendiente, confirmada o fallida).

RF-31. Mensajes de confirmación
> El sistema debe mostrar mensajes de confirmación antes de ejecutar acciones críticas como subastar un NFT o enviar tokens.
 
### 7. Backend e integración técnica
RF-32. Indexación de NFTs y subastas
> El backend debe indexar NFTs y subastas a partir de eventos emitidos por la blockchain.

RF-33. Exposición de endpoints de consulta
> El backend debe exponer endpoints para consultar NFTs, subastas y metadata indexada.

RF-34. Manejo de errores de blockchain
> El backend debe manejar errores de conexión o lectura desde la blockchain.

RF-35. Sincronización con IPFS
> El backend debe facilitar la recuperación de metadata almacenada en IPFS.
 
### 8. Seguridad funcional
RF-36. Firma obligatoria de transacciones
> Toda acción que modifique el estado de la blockchain debe requerir la firma explícita del usuario.

## Proceso de Elicitación de Requisitos Funcionales

Con el fin de identificar y definir los principales requisitos funcionales del sistema, se llevó a cabo un proceso de elicitación de requerimientos estructurado en varias etapas, utilizando diferentes técnicas, actores y artefactos. A continuación, se documenta el proceso a manera de bitácora, detallando las técnicas empleadas, los participantes, las fechas y las evidencias asociadas.

### 1. Primera aproximación – Brainstorming inicial

Fecha: Enero de 2026 (primera weekly del equipo)

Modalidad: Reunión de equipo

Participantes: Equipo de desarrollo (sin participación del Product Owner)

Técnica utilizada: Brainstorming

En esta primera etapa se realizó una sesión de lluvia de ideas basada en un documento de referencia compartido previamente por el Product Owner. El objetivo fue alinear la comprensión del proyecto entre los miembros del equipo y contrastar las diferentes interpretaciones sobre el alcance y funcionalidades del sistema.

Durante esta sesión se identificaron ideas clave y se construyó una primera versión de casos de uso básicos, los cuales sirvieron como insumo inicial para la posterior definición de los requisitos funcionales.

Evidencias:

* [Documento base compartido por el P.O.](https://eafit-my.sharepoint.com/:b:/g/personal/asalfonsom_eafit_edu_co/IQDWsvt4eSP_TocvE1dSRqkFAY49tmgorlL1dzovR70RNuo?e=L7BM8f)

* Notas resultantes del brainstorming.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/07919852-b2f4-4ad1-9e6f-d0e326730d5c" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/83e18b50-d4e5-4f44-8ce5-ef465cbf455a" />

### 2. Refinamiento de requisitos – Entrevista y exploración de prototipos

Fecha: 31/01/2026

Modalidad: Reunión virtual

Participantes: Equipo de desarrollo y Product Owner

Técnicas utilizadas:
* Entrevista
* Exploración de prototipos (mockups no funcionales)

En este segundo espacio se presentó al Product Owner el conjunto de casos de uso definidos durante la fase anterior, junto con una serie de pantallas iniciales (mockups) que representaban de manera visual el flujo del usuario dentro de la aplicación.

A través de la entrevista con el P.O. y la exploración de los prototipos, se validaron funcionalidades, se aclararon dudas sobre el comportamiento esperado del sistema y se identificaron ajustes necesarios en los flujos propuestos. Esta etapa permitió aterrizar los requisitos desde la perspectiva del negocio y del usuario final.

Evidencias:

* Capturas de la reunión virtual

<img width="400" height="300" alt="Captura de pantalla 2026-02-10 a la(s) 1 43 59 p m" src="https://github.com/user-attachments/assets/ca9ba653-abaa-45ab-8ab0-073dd3600b38" />
<img width="400" height="300" alt="Captura de pantalla 2026-02-10 a la(s) 1 44 13 p m" src="https://github.com/user-attachments/assets/02fb7b74-c908-44c3-9ea1-2337e70cda5a" />
<img width="400" height="300" alt="Captura de pantalla 2026-02-10 a la(s) 1 44 32 p m" src="https://github.com/user-attachments/assets/f58e943e-244e-4704-b3f6-20b7d3b58d9d" />

* Mockups compartidos y discutidos durante la sesión

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/eabdb140-6483-47da-b238-de843b50773e" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/9b56d08f-1c9c-4dcc-b9b5-7e96518e2e7b" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/e98fc049-3842-439d-9a84-9f0ff5ba02fa" />


### 3. Profundización en las necesidades del usuario – User Story Mapping y mapa de empatía

Fecha: 04/02/2026

Modalidad: Clase presencial

Participantes: Equipo de desarrollo (sin participación del Product Owner)

Técnicas utilizadas:
* User Story Mapping
* Mapa de empatía

Durante esta sesión presencial se inició la construcción del User Story Mapping, lo cual permitió organizar las funcionalidades desde la perspectiva del usuario y priorizarlas de acuerdo con el valor que aportan.

Adicionalmente, se elaboró un mapa de empatía, herramienta que facilitó la identificación del dolor, necesidades y expectativas del público objetivo. Este ejercicio contribuyó a un entendimiento más profundo del usuario, fortaleciendo la definición de los requisitos funcionales que el sistema debía satisfacer.

Evidencias:

* Fotografías del User Story Mapping
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/4a043b0d-9c21-416a-8de1-70edb6f4349e" />

* Mapa de empatía elaborado por el equipo
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/58ea24b3-025b-45d1-8221-e79a4c783132" />

### 4. Definición y validación final de los requisitos funcionales

Fecha: 10/02/2026

Modalidad: Reunión grupal

Responsable: Ana Sofía Alfonso M.

Participantes: Equipo de desarrollo

Finalmente, a partir del User Story Mapping y los insumos recolectados en las etapas anteriores, se realizó la redacción final de los requisitos funcionales. Estos fueron socializados con el equipo durante una reunión grupal, en la cual se revisaron y aprobaron de manera conjunta.

Evidencias:
* User story Mapping
<img width="1071" height="695" alt="image" src="https://github.com/user-attachments/assets/48d95d1a-2572-4012-ba9d-bd59f4700fcc" />

# Análisis de la competencia

Para el desarrollo del proyecto se analizaron tres aplicaciones Web3 que presentan funcionalidades similares a las que se planean implementar en Croody, principalmente en la gestión de NFTs, subastas y uso de wallets no custodiales.

## 1. OpenSea

### Empresa: 
Ozone Networks Inc. (Estados Unidos)

### Costo:
* 1% de comisión en ventas secundarias
* Hasta 10% en drops primarios

### Descripción:
OpenSea es el marketplace de NFTs más grande y generalista del mercado. Permite a los usuarios comprar, vender, transferir y subastar NFTs en múltiples blockchains como Ethereum, Polygon y Solana, integrándose con diversas wallets no custodiales.

### Factor diferenciador frente a Croody:
OpenSea se enfoca exclusivamente en el marketplace y no integra un token propio ni una wallet interna. Croody, en cambio, propone un ecosistema completo que integra wallet no custodial, token propio (ERC-20), NFTs y subastas dentro de una sola aplicación, con una UX simplificada y sin comisiones.

## 2. Magic Eden

### Empresa: 
Magic Eden Inc. (Estados Unidos)

### Costo:
* Aproximadamente 2% de comisión por transacción
* Publicación de NFTs sin costo inicial

### Descripción:
Magic Eden es un marketplace NFT con fuerte presencia en la red Solana y expansión a Ethereum. Destaca por su enfoque en comunidad, herramientas para creadores, subastas y sistemas de incentivos.

### Factor diferenciador frente a Croody:
A diferencia de Magic Eden, que utiliza su token principalmente como sistema de incentivos dentro de un marketplace de alta complejidad y múltiples redes, Croody integra un token propio como moneda central del ecosistema y prioriza una experiencia de usuario simplificada, orientada a reducir la fricción para usuarios no expertos en Web3.

## 3. Exchange.art

### Empresa: 
Exchange Art Inc.

### Costo:
* Comisión variable aplicada a subastas

### Descripción:
Exchange.art es una plataforma especializada en NFTs de arte digital, donde las subastas son el principal mecanismo de venta. Ofrece curaduría de contenido y protección fuerte de regalías para artistas.

### Factor diferenciador frente a Croody:
Exchange.art se enfoca en un nicho específico (arte digital), mientras que Croody busca ser un ecosistema más general que permita no solo subastas, sino también gestión directa de tokens y envío de NFTs entre usuarios.

## Diferenciación de la solución propuesta (Croody)

A diferencia de las plataformas analizadas, Croody no es únicamente un marketplace, sino un ecosistema Web3 integrado que incluye:

* Wallet no custodial integrada.

* Token propio ERC-20 como moneda interna del sistema.

* Gestión de NFTs (visualización, transferencia y subasta).

* Subastas automatizadas mediante smart contracts.

* Código open source y sin comisiones por transacción.



 



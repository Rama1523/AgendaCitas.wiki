1. Introducción 

1.1 Propósito 

El propósito de este manual es proporcionar una descripción técnica detallada del sistema AgendaCitas . Este documento sirve como guía para desarrolladores y administradores de sistemas encargados del mantenimiento, escalabilidad y despliegue de la aplicación. Se detallan la arquitectura de la solución, la lógica de negocio basada en objetos persistentes (XPO) y la configuración de la interfaz de usuario mediante el Model Editor. 

1.2 Alcance 

Este manual cubre los siguientes aspectos técnicos: 

    Arquitectura de la solución compuesta por 6 proyectos bajo el estándar de DevExpress XAF. 

    Definición de Business Objects y reglas de validación. 

    Configuración del servidor ASP.NET v21.2 e IIS. 

    Gestión de la base de datos a través de la capa de persistencia XPO. 

    Personalización de la interfaz web y controladores de lógica específica. 

1.3 Publico Objetivo 

Este documento está dirigido a: 

    Desarrolladores .NET que necesiten entender la estructura de clases y controladores para realizar cambios. 

    Administradores de Bases de Datos (DBA): Para comprender cómo XAF genera y gestiona las tablas y relaciones. 

    Ingenieros de DevOps/Soporte: Para el despliegue en entornos de producción y resolución de errores de configuración en el web.config 

 

2. Descripción general del sistema 

2.1 Arquitectura 

El sistema AgendaCitas utiliza una arquitectura modular basada en el framework DevExpress XAF (v21.2). La lógica se centraliza en un módulo base y se extiende hacia plataformas específicas (Web y Windows Desktop), permitiendo que el 80% del código sea reutilizable entre ambas interfaces. 

La solución está organizada en los siguientes 6 proyectos: 

    AgendaCitas.Module: Es el núcleo del sistema. Define el modelo de datos mediante XPO, las reglas de validación y la navegación principal. Aquí residen los Business Objects como “Negocios.cs”. 

    AgendaCitas.Module.Web: Implementa la lógica específica para el entorno ASP.NET. Contiene controladores que interactúan con componentes web, editores de propiedades personalizados para el navegador y ajustes del modelo exclusivos para la interfaz web. 

    AgendaCitas.Web: Proyecto de arranque para la plataforma Web. Aloja el archivo “Web.config”, los scripts de cliente, archivos CSS y gestiona el ciclo de vida de la sesión ASP.NET. 

    AgendaCitas.Module.Win: Similar al módulo web, pero dedicado a la plataforma Windows Forms. Contiene controladores y configuraciones que solo tienen sentido en una aplicación de escritorio (como atajos de teclado complejos o diálogos locales). 

    AgendaCitas.Win: Proyecto de ejecución para la versión de escritorio. Incluye el archivo “App.config”y gestiona la autenticación local y el renderizado de la interfaz WinForms. 

    ValidarDatos: Proyecto especializado en la subida de datos en formato XSLX. 

2.2 Tecnologías utilizadas 

 

    Lenguaje: C# con .NET Framework 4.5.2. 

    Framework de UI: DevExpress XAF v21.2. 

    ORM (Capa de Datos): eXpress Persistent Objects (XPO). 

    Motor de Base de Datos: SQLServer2014. 

    Entornos de Ejecución: Internet Information Services (IIS) para Web y entorno Windows para Win. 

2.3 Dependencias 

El sistema AgendaCitas ha sido desarrollado utilizando exclusivamente la suite de componentes de DevExpress v21.2. Al ser una solución basada en el framework XAF, las dependencias se gestionan de manera integrada, eliminando la necesidad de librerías externas adicionales, salvo los conectores nativos de base de datos. 

A. Core Framework (DevExpress XAF) 

    DevExpress.ExpressApp.v21.2: Motor principal encargado de la generación dinámica de la interfaz de usuario y la orquestación de módulos. 

    DevExpress.Persistent.Base: Define las clases y atributos base para los Business Objects (como XPObject). 

    DevExpress.ExpressApp.Validation: Procesa las reglas de integridad de datos definidas mediante atributos (ej. [RuleRequiredField]). 

B. Capa de Persistencia y Datos (XPO) 

    DevExpress.Xpo.v21.2: ORM utilizado para el mapeo de objetos C# hacia SQL Server 2014. Gestiona automáticamente la creación de tablas, índices y relaciones. 

    System.Data.SqlClient: Proveedor de datos de .NET necesario para la comunicación física con la instancia de SQL Server. 

C. Módulos de Extensión y UI 

    DevExpress.ExpressApp.FileAttachment: Módulo encargado de la gestión de archivos adjuntos, fundamental para la carga de documentos. 

    ExcelDataReader: Librería ligera utilizada para la lectura de archivos Excel (.xls, .xlsx). Permite acceder al contenido de los documentos de forma secuencial y rápida, ideal para procesos de importación masiva. 

    ExcelDataSet: Extensión de ExcelDataReader que permite volcar automáticamente la información leída en objetos DataSet o DataTable, facilitando la manipulación de filas y columnas mediante índices o nombres. 

    DevExpress.Web.v21.2: Componentes de renderizado para la interfaz ASP.NET WebForms. 

 

 

3. Guía de instalación 

 

3.1 Requisitos previos 

Antes de iniciar la instalación, asegúrese de contar con los siguientes elementos: 

    Instancia de Base de Datos: Acceso a un servidor con Microsoft SQL Server 2014 

    Servidor Web: IIS 8.5+ con soporte para ASP.NET 4.5.2  

    Permisos de Usuario: Una cuenta con privilegios de db_owner en SQL Server (necesario para que XPO cree/actualice el esquema en la primera ejecución). 

    Binarios del Proyecto: La carpeta de publicación generada desde el proyecto 

3.2 Requisitos del sistema 

Para un rendimiento óptimo del ecosistema DevExpress XAF, se recomiendan los siguientes parámetros mínimos: 

Componentes 
	

Requisito mínimo 
	

Requisito Recomendado 

CPU 
	

2 Cores (2.0GHz) 
	

4 Cores+ 

RAM 
	

4 GB  
	

8 GB+ 

Sistema Operativo/ Servidor 
	

Windows7 /Windows Server2012R2 
	

Windows10+/Windows Server 2019+ 

Base de datos 
	

SQLServer2014 Express 
	

SQLServer2014 Enterprise/Standar 

Navegador 
	

Chrome, Edge, Firefox 
	

- 

 
3.3 Pasos de instalación 

 

En esta solución, la instalación está simplificada gracias a la capacidad de Auto-Generación de DevExpress XAF. 

    Despliegue de Binarios: Se copian los archivos compilados del proyecto AgendaCitas.Web al servidor de aplicaciones. 

    Vinculación de Base de Datos: Se edita el archivo Web.config con la cadena de conexión hacia SQL Server 2014. 

    Generación Automática del Esquema (XPO): El sistema está configurado para que, en su primer inicio, detecte la ausencia de tablas. XPO creará automáticamente toda la estructura de la base de datos (tablas, índices y relaciones) basándose en las clases de C#. No se requiere la ejecución de scripts SQL externos. 

    Carga de Módulos Core: Durante el arranque, el sistema registra automáticamente los módulos de Seguridad, Validación y el plugin de carga de archivos Excel. 

 

 

4. Guía de configuración 

4.1 Parámetros de configuración 

Aunque gran parte de la configuración es automática, el comportamiento del sistema se ajusta en dos puntos clave que tú controlas desde el código: 

    Model Editor: Es el archivo donde reside la "inteligencia" visual. Aquí se configuró automáticamente la apariencia de las vistas de "Negocios" y la ubicación de los menús. 

    Web.config: Es el único lugar donde metiste mano para decirle al sistema dónde está el SQL Server 2014. 

    Diccionario XPO: La estructura de la base de datos está definida en el código C#. El parámetro AutoCreateOption está configurado para que el sistema cree las tablas automáticamente si no existen en SQL Server 2014. 

 

4.2 Configuración del entorno 

Para que el sistema opere correctamente en el entorno de SQL Server 2014, se han establecido las siguientes configuraciones automáticas: 

    Modo de Actualización de Base de Datos: El sistema utiliza el Database.Update() en el arranque. Esto permite que el esquema de la base de datos evolucione junto con el código sin intervención manual. 

    Seguridad de Hilos (ThreadSafeDataLayer): Configurado para entornos multiusuario, permitiendo que las consultas de XPO sean eficientes y no bloqueen la base de datos durante la importación de archivos Excel. 

    Manejo de Archivos Temporales: Para el proceso de subida de archivos .xlsx, el sistema utiliza la carpeta temporal del servidor configurada en el ASP.NET, procesando los datos en memoria para mayor velocidad. 

 

4.3 Integración de servicios externos 

 

El sistema está diseñado para ser modular. Actualmente, la integración principal se realiza mediante: 

    Proyecto ValidarDatos: Este proyecto actúa como una librería de utilidades de lógica de negocio. Su función es interceptar los datos crudos provenientes del Excel antes de que XPO intente guardarlos en SQL Server 2014. 

    Clase ValidarString: Es la encargada de procesar las cadenas de texto del archivo Excel. Realiza tareas como: 

    Limpieza de caracteres especiales. 

    Verificación de longitudes máximas. 

    Formateo de texto para asegurar la integridad referencial en la base de datos. 

    Conector SQL Nativo: El sistema se comunica directamente con el motor de base de datos mediante el proveedor System.Data.SqlClient, optimizado para la versión 2014 de SQL Server. 

 

5. Guía de uso 

5.1 Descripciones generales de la interfaz de usuario 

 

Barra de navegación: 

La barra de navegación está situada al lado izquierdo de la interfaz, con esta podremos movernos entre las distintas secciones  
	

 

Área de trabajo:  

Muestra las vistas de lista (Grids) y los formularios de detalle. 
	

 

Barra de Herramientas: 

Contiene las acciones automáticas de XAF: Nuevo, Guardar, Eliminar, Buscar y Exportar. 
	

 

Buscadores Dinámicos: 

En la parte superior de cada columna de las tablas, el usuario puede filtrar datos en tiempo real. 
	

 

 

5.2 Autenticación de usuario 

El sistema cuenta con un módulo de seguridad robusto: 

    Inicio de Sesión: El usuario debe ingresar sus credenciales (Usuario y Contraseña). 

    Roles y Permisos: Dependiendo del perfil (Admin, Cliente, Empleado, Supervisor), el sistema ocultará o mostrará ciertos botones o módulos completos. 

    Cierre de Sesión: Disponible en la esquina superior derecha para garantizar la seguridad de los datos. 

 

5.3 Funcionalidad Principal 

    Registro de Negocios: Permite crear y editar la información base de los comercios. 

    Gestión de Sucursales: Cada negocio puede tener múltiples sedes vinculadas mediante la relación de XPO. 

    Calendario de Citas: Visualización y asignación de horarios. Gracias a XAF, las citas se pueden ver en una vista tipo calendario. 

 

5.4 Funcionalidad Principal 

 

    Carga de Archivos: A través de un botón específico, el usuario sube un archivo .xlsx. 

 

    Proceso de Validación Técnica: Antes de registrar cualquier fila en la base de datos, el sistema invoca la clase ValidarString del proyecto ValidarDatos. 

    Si un texto excede el límite o contiene caracteres inválidos, la lógica lo sanea o notifica el error. 

    Persistencia Atómica: Una vez que la validación es exitosa, XPO inserta los registros masivamente en SQL Server 2014. 

6. Esquema de base de datos 

6.1 Diagrama Entidad-Relación 

 

 

6.2 Definición de Tablas 

Negocios: Oid, Id, Negocio, Ubicacion, Fecha, Horario, Ambito 

CAT_Ambitos: Oid, Ambito, Visible 

Sucursales: Oid, Sucursal, Ubicacion, Activo, Negocio 

Users: Oid, Usuario, Contraseña, Negocio, Sucursal  

Role: Oid, Nombre 

CitaBase: Oid, Dni, Nombre, Apellido1, Apellido2, Negocio ,UsuarioAsignado, Sucursal, ClienteUsuario 

CitaMedica: Oid, Negocio 

CitaPeluqueria: Oid, Servicio, primeraCita, Negocio 

CitaRestaurante: Oid, Comensales, tipo, Negocio 

CitaTaller: Oid, PrimeraRevision, Negocio 

CitaJuego: Oid, Juegos, HoraReservada, Negocio 

CitaTecnologia: Oid,  Negocio 

CitaDeporte: Oid, Principiante, HorasReservada , Negocio 

 

7.  Pruebas 

7.1 Plan de pruebas 

 

El objetivo del plan es verificar la integridad de la carga masiva desde Excel, la correcta aplicación de la seguridad por roles y la persistencia en SQL Server 2014. 

    Entorno de pruebas: LocalDB (localdb)\mssqllocaldb. 

    Herramientas: Módulo de Importación de XAF, SQL Server Management Studio (para verificar el impacto). 

    Alcance:  

     Validación de datos de entrada (ValidarDatos). 

    Consistencia de herencia de citas (Cita Médica, Cita Peluquería, etc.). 

    Restricciones de seguridad por usuario (Administrador, Supervisor, Empleado, Cliente). 

7.2 Casos de prueba 

 

ID 
	

Escenario 
	

Procedimiento 
	

Resultado Esperado 

C-01 
	

Carga archivo .xslx sin datos 
	

Intentar subir un .xslx recién creado sin introducir nada. 
	

ValidarDatos detecta el error y aborta la carga antes de tocar SQL. 

C-02 
	

Acceso de Usuario Empleado 
	

Iniciar sesión como Empleado e intentar borrara Cita. 
	

El Empleado no podrá ver el botón de eliminación de cita 

C-03 
	

Persistencia de Herencia 
	

Crear una "Cita Peluquería". 
	

Deben salir todos los campos de “Cita Base” más los de la propia cita creada 

C-04 
	

Cruze de Sucursales 
	

Con un usuario empleado intenta acceder a citas de otras sucursales 
	

El empleado no podrá ver las citas de otras sucursales  

C-05 
	

Solapado de horarios 
	

Intenta crear una cita que se solape con una ya reservada por otro cliente en esa misma sucursal 
	

El sistema te dará un error y te avisará que ese rango se está solapando con otra reserva 

 

7.3 Resultados de las pruebas 

 

Tras la ejecución del plan de pruebas, se concluye lo siguiente: 

    Robustez en la Importación: El caso C-01 demuestra que el sistema no permite "basura" en la base de datos. Si el Excel no cumple el esquema, el programa no procesa nada. 

    Seguridad Granular: Los casos C-02 y C-04 confirman que el sistema de usuarios funciona correctamente. La protección no es solo visual, sino que ocurre a nivel de base de datos en SQL Server 2014. 

    Verificación de Herencia: En el caso C-03, se verificó en SQL Server que el registro se guarda correctamente repartido entre la tabla CitaBase y la tabla hija correspondiente, manteniendo el mismo Oid. 

    Lógica de Negocio (C-05): El control de solapamiento garantiza que la agenda sea fiable. Esta validación es crítica para evitar conflictos en negocios como restaurantes o peluquerías. 

 

8.  Implementación 

8.1 Proceso de implementación 

Para el despliegue del sistema en un entorno de producción, se debe seguir estrictamente el siguiente flujo de trabajo: 

    Aprovisionamiento del Servidor de Datos: Instalar SQL Server 2014 (o versión compatible) y verificar que el servicio de la instancia esté en ejecución. Debido a la arquitectura Code-First, no es necesaria la creación previa de esquemas; el motor de persistencia generará la estructura de tablas automáticamente durante el primer despliegue. 

    Configuración de la Cadena de Conexión (Connection String): Localizar el archivo de configuración del proyecto de inicio (App.config para aplicaciones de escritorio o Web.config para entornos web). Se debe actualizar la cadena de conexión para que apunte al servidor de base de datos definitivo, asegurando las credenciales de acceso necesarias. 

    Integración y Compilación de la Solución: Ejecutar un proceso de "Clean & Build" sobre la solución completa. Esto es crítico para garantizar que los 6 proyectos estén sincronizados y que las referencias del proyecto ValidarDatos estén correctamente vinculadas con los módulos de XAF. 

    Inicialización de Identidades y Seed Data: Al ejecutar la aplicación por primera vez, el sistema activa el módulo de seguridad. En este paso se realiza el "Seeding" automático: la creación de la estructura de permisos, los roles de Supervisor y Empleado, y la cuenta del administrador del sistema. 

    Parametrización de Catálogos Maestros: Antes de proceder con la importación masiva de datos desde archivos Excel, es obligatorio dar de alta los Ámbitos y los Negocios a través de la interfaz de usuario. Esto garantiza la integridad referencial, asegurando que cada cita importada apunte a un identificador (ID) de negocio y categoría válido en la base de datos. 

 

8.2 Notas de la versión 

Esta versión (1.0.0) incluye las funcionalidades núcleo del sistema: 

    Gestión Multinegocio: Soporte para múltiples entidades independientes en una misma base de datos. 

    Especialización de Citas: 7 tipos de citas distintas (Médica, Peluquería, Deporte, etc.) con campos personalizados mediante herencia. 

    Motor de Validación: Integración de  ValidarDatos para la limpieza de strings y prevención de errores en carga masiva mediante ficheros xslx. 

    Seguridad por Sucursal: Los empleados están restringidos a ver únicamente la información de su sede asignada. 

 

8.3 Problemas conocidos y limitaciones 

 

    Limitación de Excel: El sistema actualmente solo procesa archivos con extensión .xlsx. Los archivos .csv o .xls antiguos podrían dar error de formato. 

    Concurrencia en Solapados: La validación de solapamiento de horarios (C-05) se realiza a nivel de aplicación. En caso de miles de usuarios simultáneos, podría haber una pequeña brecha de milisegundos entre la validación y el guardado. 

    Dependencia de SQL 2014: El uso de tipos de datos específicos de esta versión podría causar inconsistencias si se intenta migrar a versiones de SQL muy antiguas (como 2005). 

 

9.  Soporte y mantenimiento 

 

9.1 Guía de solución de problemas 

Esta guía rápida ayuda a resolver los errores técnicos más comunes sin necesidad de acceder al código fuente: 

    Error de conexión a la base de datos: 

    Síntoma: El programa muestra un error "Login failed" o "Server not found". 

    Solución: Verificar que el servicio SQL Server (MSSQLSERVER) esté en ejecución en el panel de Servicios de Windows y que el Connection String en el archivo config sea correcto. 

    Fallo al importar el Excel: 

    Síntoma: El sistema muestra un mensaje de "Formato no válido". 

    Solución: Asegurarse que el archivo no esté abierto mientras se importa. Verificar mediante el log si la clase “ValidarString” rechazó algún dato por caracteres prohibidos o campos vacíos. 

    El botón de importación no aparece: 

    Síntoma: Un usuario no puede ver la opción de carga masiva. 

    Solución: Revisar el Role del usuario. Solo el rol “Admin” tiene permisos de ejecución para el módulo de importación. 

9.2 Preguntas Frecuentes (FAQ) 

1. ¿Puedo añadir nuevos tipos de citas (ej. Cita Veterinaria) en el futuro? Sí. Gracias a la arquitectura de herencia, solo necesitas crear una nueva clase que herede de CitaBase y el sistema la integrará automáticamente. 

2. ¿Qué pasa si el Excel tiene 10,000 filas? El sistema procesará la carga, pero el tiempo dependerá de la capacidad de procesamiento de SQL Server 2014. Se recomienda hacer cargas por bloques si el volumen es masivo. 

3. ¿El sistema funciona sin internet? Sí, siempre que la base de datos SQL Server esté instalada en el mismo servidor o en la red local (Intranet). 

 

9.3 Información de contacto 

 
Para reportar errores críticos, solicitar nuevas funcionalidades o mantenimiento preventivo del esquema de base de datos, contacte con al administrador del sistema: 

    Desarrollador: Marcos Rico Rodríguez 

    Correo Electrónico: EmailDeContacto@gmail.com 

    Repositorio de Documentación: http://www.documentacion.AgendaCitas.com 

    Horario de Soporte Técnico: Lunes a Viernes de 9:00 a 17:00. 

10.  Registro de cambios 

 

10.1 Historial de versiones 

V1.0.0 --> -- 9/02/26 -- 

 

11.  Glosario 

11.1 Términos y definiciones 

 

A. Arquitectura del Framework (DevExpress XAF) 

    XAF (eXpress App Framework): Plataforma sobre la que se construye AgendaCitas que genera automáticamente la interfaz web y de escritorio basándose en el código C#. 

    Business Objects (BO): Clases de C# (como Negocios.cs o CitaBase.cs) que definen tanto las tablas de la base de datos como los campos que el usuario ve en pantalla. 

    Model Editor: Herramienta visual de XAF (archivo .xafml) donde se configura el comportamiento de la interfaz, como el orden de las columnas en los Grids o el nombre de los menús. 

    Módulo (Module): Proyectos individuales (como AgendaCitas.Module.Web) que segmentan la lógica para que el sistema sea organizado y escalable. 

 

B. Capa de Datos y Persistencia 

    XPO (eXpress Persistent Objects): El motor (ORM) encargado de "traducir" los objetos de C# a tablas de SQL Server 2014. Es lo que permite que no tengas que escribir consultas SQL manuales. 

    Oid (Object Identifier): Clave primaria única generada automáticamente por el sistema para cada registro (Negocio, Cita, Usuario). 

    Herencia de Objetos: Técnica utilizada en las Citas (Médica, Peluquería, etc.) donde todas comparten una base común (CitaBase) pero tienen campos únicos según el tipo de negocio. 

    Auto-Generación de Esquema: Capacidad de XPO para crear las tablas en SQL Server automáticamente la primera vez que se ejecuta el programa, basándose en la configuración AutoCreateOption. 

C. Procesamiento e Importación (Excel) 

    ExcelDataReader: Librería de alto rendimiento que lee los archivos .xlsx de forma secuencial sin necesidad de tener instalado Microsoft Office en el servidor. 

    ExcelDataSet: Extensión que convierte los datos del Excel en un objeto DataSet (una tabla temporal en memoria) para que el sistema pueda procesarlos fila por fila. 

    ValidarDatos (Proyecto): Capa de lógica intermedia diseñada específicamente para este sistema. Su función es filtrar y limpiar los datos del Excel antes de que lleguen a la base de datos. 

    ValidarString: Método técnico encargado de "sanear" los textos (quitar caracteres extraños o recortar largos excedidos) para evitar errores de inserción. 

D. Seguridad y Entorno 

    Rol: Conjunto de permisos (Admin, Empleado, etc.) que determina qué botones y qué datos puede ver un usuario. 

    Seguridad por Sucursal: Filtro lógico que impide que un empleado de la "Sucursal A" vea las citas o datos de la "Sucursal B". 

    Web.config: Archivo de configuración principal donde se define la conexión física (IP, usuario y contraseña) al servidor de SQL Server 2014. 
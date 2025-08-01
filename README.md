DOCUMENTACIÓN COMPLETA DEL PROYECTO CEDER

Aquí te explico la Estructura y Propósito de Cada Elemento, para que así mismo puedas agregar codigo:

PROPÓSITO GENERAL DEL PROYECTO:
CEDER (Centro de Emergencias, Defensa, Estrategia y Rescate) ¿Por qué cambio? Porque el nombre de SecricaReport era más de proyecto normal de clase, este es más profesional, encaminado a un proyecto serio y real y sus siglas lo confirman, espero te guste o si tienes una idea de nombre, super. Recuerda que somos los únicos que vamos a trabajar un proyecto anterior, eso significa que al instructor le gusto y le ve futuro, así que saquemosla del estadio.

ESTRUCTURA PRINCIPAL

FRONTEND/ - Aplicación React + TypeScript
Propósito: Interfaz de usuario que verán voluntarios, coordinadores y funcionarios.
Tecnología: React 18 + TypeScript + Vite + Tailwind CSS
FRONTEND/SRC/COMPONENTES/
ui/ - esta carpeta contiene los Componentes Base Reutilizables
Boton.tsx: Botón personalizable con estados (cargando, deshabilitado, variantes de color)
EntradaTexto.tsx: Campo de entrada con validación, iconos y tipos (texto, email, contraseña)
Modal.tsx: Ventana emergente para confirmaciones, alertas y formularios
Alerta.tsx: Notificaciones toast para éxito, error, advertencia
Spinner.tsx: Indicador de carga animado

¿Por qué separados? Para reutilizar en toda la app sin duplicar código, ni tener problemas despues.

sistema/ - esta carpeta tendría todos los Componentes del Sistema
PaginaMantenimiento.tsx: Página completa que ven usuarios cuando hay mantenimiento
ModalMantenimiento.tsx: Modal de aviso de mantenimiento programado
EstadoSistema.tsx: Indicador visual del estado del sistema (activo/mantenimiento)
ContadorTiempo.tsx: Cuenta regresiva hasta fin del mantenimiento

¿Por qué? Se le agrega pagina de mantenimiento porque los sistemas críticos necesitan mantenimiento sin perder usuarios.

formularios/ - esta carpeta contendría los Formularios Especializados
FormularioReporte.tsx: Crear reportes de emergencia con GPS y fotos
FormularioAyudas.tsx: Registrar entrada/salida de ayudas humanitarias
FormularioLogin.tsx: Inicio de sesión con 2FA
FormularioRegistro.tsx: Registro de nuevos usuarios por roles

¿Por qué separados? Cada formulario tiene validaciones y una lógica específica.

mapa/ - tendría todos los Componentes del Mapa
MapaPrincipal.tsx: Mapa interactivo principal con Leaflet.js
MarcadorIncidente.tsx: Marcador personalizado para cada emergencia
ClusterIncidentes.tsx: Agrupación de marcadores cuando hay muchos cercanos

¿Por qué? El mapa es complejo y necesita componentes especializados.
chat/ - esta carpeta tendría el Chat del Agente IA
ChatAgenteIA.tsx: Interfaz principal del chat inteligente
MensajeChat.tsx: Burbuja individual de mensaje (usuario/IA)
EntradaVoz.tsx: Botón y funcionalidad de voz-a-texto

¿Por qué? El agente IA es una funcionalidad clave que necesita UI especializada, por esa razón cree la carpeta ui al inicio.

FRONTEND/SRC/PAGINAS/ - tendría las Páginas Principales que son:
TableroVoluntario.tsx: Dashboard para voluntarios (reportes asignados, estado personal)
TableroCoordinador.tsx: Dashboard para coordinadores (asignar voluntarios, mapa zonal)
TableroFuncionario.tsx: Dashboard para funcionarios (estadísticas, reportes PDF)
TableroAdministrador.tsx: Dashboard para admins (gestión completa del sistema)

¿Por qué 4 dashboards? Por que cada rol tiene necesidades y permisos diferentes.

FRONTEND/SRC/GANCHOS/ - esta carpeta tendría todos los Custom Hooks
usoAutenticacion.ts: Maneja login, logout, verificar sesión, roles
usoReportes.ts: CRUD de reportes, filtros, paginación
usoAyudas.ts: Gestión de ayudas humanitarias (inventario, entradas, salidas)
usoEstadoSistema.ts: Verifica si el sistema está en mantenimiento
usoVerificarMantenimiento.ts: Hook automático que verifica cada 30 segundos

¿Qué son los hooks? Son todas las Funciones reutilizables que manejan lógica compleja entre componentes.

FRONTEND/SRC/SERVICIOS/ - esta carpeta es esencial es la Comunicación con las APIs
apiGeneral.ts: Configuración base de Axios, interceptors, manejo errores
servicioReportes.ts: Todas las llamadas API relacionadas con reportes
servicioAyudas.ts: APIs para gestión de ayudas humanitarias
servicioAgenteIA.ts: Comunicación con el agente de inteligencia artificial

¿Por qué separados? Para una mejor Organización y fácil mantenimiento de endpoints.

FRONTEND/SRC/ESTADO/ - esta carpeta tiene todo el Estado Global (Zustand)
estadoUsuario.ts: Datos del usuario logueado, permisos, preferencias
estadoReportes.ts: Lista de reportes, filtros activos, reporte seleccionado
estadoAyudas.ts: Inventario actual, historial de movimientos

¿Qué es Zustand? Esto es una Librería para manejar estado global sin complejidad de Redux.

FRONTEND/SRC/TIPOS/ - esta carpeta tendría todas las Definiciones TypeScript
Usuario.d.ts: Tipos para usuarios (voluntario, coordinador, funcionario, admin)
Reporte.d.ts: Estructura de reportes de emergencia
AyudaHumanitaria.d.ts: Tipos para ayudas (agua, alimentos, medicinas, etc.)

¿Por qué TypeScript? Porque es lo que vamos a manejar este trimestre y porque viéndolo en bien, previene errores, tiene mejora en el  autocompletado, el código es más robusto, etc.
FRONTEND/SRC/UTILIDADES/ - esta carpeta contiene Funciones Auxiliares
validaciones.ts: Validadores para formularios (email, teléfono, cedula)
formatosFecha.ts: Formatear fechas en español colombiano
constantes.ts: Valores fijos (roles, estados, tipos de emergencia)

¿Por qué? Así evitamos duplicar código y centralizamos la lógica común.

FRONTEND/SRC/ESTILOS/ - esta carpeta tiene todas las Hojas de Estilo CSS
estiloPrincipal.css: Variables globales, reset, tipografía base
responsive.css: Media queries para dispositivos (1280px, 1279px, 920px, 768px, 480px)
componentes.css: Estilos para botones, inputs, cards
formularios.css: Estilos específicos para formularios
dashboard.css: Estilos para los 4 dashboards
mapa.css: Estilos para el mapa interactivo
chat.css: Estilos para el chat del agente IA
autenticacion.css: Login, registro, verificación 2FA
reportes.css: Listados y detalles de reportes
ayudas.css: Gestión de ayudas humanitarias
mantenimiento.css: Página de mantenimiento

¿Por qué tantos CSS? Organización modular, fácil mantenimiento, trabajo en paralelo, evitando los errores de la vez pasada.




FRONTEND/ASSETS/IMAGENES/ - esta carpeta tiene todos los Recursos Gráficos
generales/: Logos, iconos, fondos generales
usuarios/: Fotos de perfil de usuarios
voluntarios/: Imágenes específicas de voluntarios
coordinadores/: Imágenes específicas de coordinadores
funcionarios/: Imágenes específicas de funcionarios

¿Por qué subcarpetas? Por una mejor Organización por tipo de usuario, fácil gestión de recursos.

BACKEND/ - API Node.js + Express + TypeScript
Propósito: Servidor que maneja datos, autenticación, lógica de negocio
Tecnología: Node.js + Express + TypeScript + MySQL + Prisma ORM

BACKEND/SRC/CONTROLADORES/  esta carpeta tendría toda la Lógica de Rutas
ControladorAutenticacion.ts: Login, registro, verificación 2FA, refresh tokens
ControladorReportes.ts: CRUD de reportes, asignación de voluntarios
ControladorAyudas.ts: Gestión de inventario de ayudas humanitarias
ControladorSistema.ts: Activar/desactivar modo mantenimiento

¿Qué hacen? Reciben requests HTTP, procesan datos, retornan respuestas JSON, etc.




BACKEND/SRC/MODELOS/ contendría toda la Estructura de Datos
Usuario.ts: Esquema de usuarios con roles y permisos
Reporte.ts: Estructura completa de reportes de emergencia
AyudaHumanitaria.ts: Modelo para ayudas (agua, alimentos, medicinas)
EstadoSistema.ts: Estado del sistema (activo/mantenimiento)

¿Qué son? En ellos definiriamos cómo se van a guardar los datos en MySQL.

BACKEND/SRC/RUTAS/ esta carpeta contiene los Endpoints de las API
RutasAutenticacion.ts: /api/auth/login, /api/auth/register, etc.
RutasReportes.ts: /api/reportes GET, POST, PUT, DELETE
RutasAyudas.ts: /api/ayudas para gestión de inventario
RutasSistema.ts: /api/sistema/mantenimiento

¿Por qué separadas? Igual, por Organización, por funcionalidad, fácil mantenimiento, etc.

BACKEND/SRC/MIDDLEWARE/ contendría todos los Interceptores
VerificarJWT.ts: Verifica que el token de autenticación sea válido
ControlRoles.ts: Verifica permisos según rol de usuario
VerificarMantenimiento.ts: Bloquea acceso si hay mantenimiento activo

¿Qué son? Estas serian como las Funciones que se ejecutan antes de llegar al controlador.



BACKEND/SRC/SERVICIOS/ aquí estaría lo que es la Lógica de Negocio
ServicioPDF.ts: Generar reportes en PDF con gráficos
ServicioExcel.ts: Exportar datos en formato Excel
ServicioMantenimiento.ts: Lógica para activar/desactivar mantenimiento
ServicioNotificaciones.ts: Enviar WhatsApp, SMS, emails

¿Por qué servicios? Para poder Separar la lógica compleja de los controladores.

AGENTEIA/ aquí estaría lo solicitado por el instructor, el agente como tal Inteligencia Artificial
Propósito: Agente inteligente que entiende español y ayuda a usuarios
Tecnología: Python + FastAPI + LangChain + Ollama

AGENTEIA/SRC/
AgentePrincipal.py: Cerebro del agente, coordina todas las herramientas
HerramientaInventario.py: Busca y gestiona ayudas humanitarias
•	Ejemplo: "¿Tenemos agua potable?" → Busca en inventario
•	Ejemplo: "Agrega 50 litros de agua" → Actualiza inventario
Esta seria la idea del agente, estoy revisando posibilidades de mantener el agente en el local, pero debo estudiar mas esa posibilidad

AGENTEIA/SRC/DATOSCONOCIMIENTO/
misionVision.txt: Información institucional de Defensa Civil
protocolos.md: Procedimientos paso a paso para emergencias
inventarioInicial.json: Datos iniciales de ayudas humanitarias

¿Para qué? El agente necesita conocer la institución para responder bien así que debemos entrenarlo muy bien.
BASEDATOS/ los Scripts de MySQL
creacionTablas.sql: Script para crear todas las tablas
datosEjemplo.sql: Datos iniciales para pruebas

PRUEBAS/ aquí estaría el Testing Automatizado
frontend/: Pruebas de componentes React
backend/: Pruebas de APIs y funciones
agenteIA/: Pruebas del agente inteligente

¿Para qué? Para verificar que el código funciona correctamente antes de desplegarlo.

DOCKER/ los Contenedores
composeDesarrollo.yml: Configuración para desarrollo local
composeProduccion.yml: Configuración para servidor de producción
Dockerfile.frontend: Instrucciones para contenedor del frontend
Dockerfile.backend: Instrucciones para contenedor del backend
Dockerfile.agente: Instrucciones para contenedor del agente IA

¿Qué es Docker? Ya lo habíamos manejadop antes con Arlepero se encargaría de Empaquetar la aplicación para que funcione igual en cualquier servidor.

CONFIG/ serian las Configuraciones Globales
mantenimiento.json: aquí controlaríamos el Estado del sistema (activo/mantenimiento)



SCRIPTS/ en el estaría lo que es la Automatización
activarMantenimiento.sh: Script para activar modo mantenimiento
desactivarMantenimiento.sh: Script para desactivar modo mantenimiento
notificarMantenimiento.sh: Script para avisar a usuarios

¿Para qué? Con ellos Automatizariamos las tareas repetitivas y emergencias del sistema.
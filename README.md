MedCitas - Sistema de Gestión de Citas Médicas
Aplicación móvil para gestionar citas médicas en el sistema de salud colombiano
Proyecto Académico
Corporación Universitaria Iberoamericana
Ingeniería de Software - Análisis y Diseño de Sistemas
Docente: Mtr. Tatiana Cabrera Vargas
Octubre 2025

Tabla de Contenidos

Sobre el Proyecto
El Problema
La Solución
Funcionalidades
Tecnologías
Instalación
Estructura del Proyecto
Requisitos
Riesgos y Mitigación
Competencia
Roadmap
Equipo
Referencias


Sobre el Proyecto
MedCitas es una aplicación móvil diseñada para facilitar la gestión de citas médicas en Colombia. Permite a los pacientes apartar, visualizar y cancelar citas desde su celular, reduciendo los tiempos de gestión y mejorando el acceso a los servicios de salud.
Por qué existe este proyecto
El acceso oportuno a servicios de salud es un derecho fundamental establecido en la Ley 1751 de 2015. Sin embargo, el sistema actual presenta problemas significativos que afectan a millones de colombianos.
Enfoque
Usamos Design Thinking para entender las necesidades reales de los usuarios y Kanban para gestionar el desarrollo. El diseño prioriza la simplicidad: cualquier tarea debe completarse en máximo 5 pasos.

El Problema
Situación actual del sistema de salud

36 días de espera promedio para medicina general
92 días para consultas especializadas
450,000 llamadas mensuales al call center solo en Bogotá
15-30 minutos por gestión telefónica
13% de inasistencia que genera pérdidas de $16,000 millones anuales en Bogotá
63% de usuarios experimenta frustración con el sistema actual

Causas principales

Falta de herramientas digitales: La mayoría de prestadores no tienen aplicaciones móviles
Apps complejas: Las pocas opciones disponibles son difíciles de usar
No pensadas para Colombia: No consideran problemas de conectividad ni diferentes niveles de alfabetización digital


La Solución
MedCitas aborda estos problemas con:

Reducción del tiempo de gestión de 15-30 minutos a 3-5 minutos
Acceso 24/7 sin depender de call centers
Funcionamiento offline para zonas con mala conexión
Interfaz simple diseñada para personas de cualquier edad
Reducción proyectada del 30% en inasistencias con recordatorios automáticos

Diseñado para Colombia

Compatible con el 79% de dispositivos (Android)
Optimizado para gama baja (2GB RAM)
Funciona sin internet para consultar citas
Tamaño de app menor a 30MB


Funcionalidades
1. Apartar Citas

Seleccionar especialidad médica
Ver horarios disponibles en calendario
Confirmar cita en máximo 5 pasos
Recibir código único y notificación
Tiempo total: 3-5 minutos

2. Visualizar Citas

Ver todas las citas en lista o calendario
Consultar detalles completos (fecha, hora, médico, lugar)
Funciona sin internet
Historial de últimos 6 meses

3. Cancelar Citas

Cancelar con mínimo 24 horas de anticipación
Confirmación de seguridad para evitar errores
Opción de reprogramar inmediatamente
Liberación automática del horario

Notificaciones

Recordatorio 24 horas antes
Recordatorio 2 horas antes
Avisos de cambios realizados por la institución


Tecnologías
Frontend (Móvil)

React Native 
Material Design Components
AsyncStorage para datos locales

Backend

Node.js con Express
PostgreSQL o MongoDB
JWT para autenticación
API REST

Herramientas

Git y GitHub
Jest para testing
Trello para gestión (Kanban)
Firebase Cloud Messaging

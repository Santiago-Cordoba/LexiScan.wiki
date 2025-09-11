# Historias de Usuario - Proyecto Lexiscan

## 1. Escaneo de contratos
**Como** usuario  
**quiero** poder escanear un contrato físico desde la cámara de mi dispositivo móvil  
**para** digitalizarlo y enviarlo a la aplicación para su análisis.  

### Criterios de aceptación
- El sistema debe permitir tomar una foto clara de cada página del contrato.  
- El sistema debe unir las páginas escaneadas en un solo documento.  
- El usuario debe visualizar una vista previa del contrato antes de enviarlo.  

---

## 2. Subida de archivos de contrato
**Como** usuario  
**quiero** poder subir un contrato en formato PDF desde mi dispositivo móvil  
**para** que la aplicación lo analice sin necesidad de escanearlo.  

### Criterios de aceptación
- Se deben aceptar al menos archivos en formato PDF y DOCX.  
- El sistema debe validar que el archivo no supere los 10 MB.  
- Si el archivo no es válido, el sistema debe mostrar un mensaje de error claro.  

---

## 3. Anonimato de datos sensibles
**Como** usuario  
**quiero** que mis datos personales y los de la empresa se eliminen del contrato antes de enviarlo a la IA  
**para** proteger mi privacidad y cumplir con las normas de seguridad.  

### Criterios de aceptación
- El sistema debe detectar y eliminar nombres, cédulas, direcciones, correos y NIT.  
- Los datos sensibles deben ser reemplazados por marcadores genéricos (ejemplo: `[NOMBRE]`).  

---

## 4. Interpretación del contrato con IA
**Como** usuario  
**quiero** que la aplicación interprete el contrato y lo explique en lenguaje común  
**para** poder entender fácilmente las condiciones y obligaciones.  

### Criterios de aceptación
- El sistema debe identificar cláusulas importantes (plazos, pagos, penalidades).  
- El resumen debe ser claro, breve y escrito en lenguaje sencillo.  

---

## 5. Seguridad en el procesamiento
**Como** usuario  
**quiero** que el procesamiento del contrato se haga en un entorno seguro  
**para** garantizar que mi información no sea expuesta ni utilizada indebidamente.  

### Criterios de aceptación
- El sistema no debe almacenar datos sensibles en servidores externos.  
- La comunicación entre la app y la IA debe estar cifrada (HTTPS/TLS).  
- El usuario debe ser informado sobre cómo se protege su información.  

---

## 6. Historial de contratos procesados
**Como** usuario  
**quiero** acceder a un historial de contratos previamente analizados  
**para** poder consultar resúmenes anteriores sin necesidad de volver a subirlos.  

### Criterios de aceptación
- El sistema debe mostrar una lista con fecha, nombre del archivo y estado del análisis.  
- El usuario debe poder eliminar contratos del historial cuando lo desee.  
- Los datos sensibles deben mantenerse protegidos incluso en el historial.  

# Laboratorio 4 - Implementación de Pipeline CI/CD en Jenkins con despliegue en Staging

## Descripción:
    En esta actividad deberás implementar un pipeline completo de integración y entrega continua (CI/CD) usando Jenkins para un proyecto Spring Boot.

1.     El pipeline debe realizar las siguientes acciones:
2.     Clonar el código fuente desde GitHub.
3.     Ejecutar pruebas unitarias y validarlas.
4.     Generar métricas de cobertura de código con JaCoCo.
5.     Validar el formato del código con Checkstyle.
6.     Construir el artefacto .jar del proyecto.
7.     Desplegar automáticamente el artefacto en un servidor Staging vía SSH.
8.     Validar que el servicio esté en línea mediante un health check usando curl.

## Tareas a realizar:
1. Descargar el proyecto base proporcionado (springboot-ci-staging.zip).
2. Configurar Jenkins y su archivo Jenkinsfile.
3. Asegurarse de que el pipeline pase todas las etapas correctamente.
4. Habilitar un servidor remoto (puede ser local usando otra VM o en la nube) y configurar SSH.
5. Ejecutar el pipeline y validar el despliegue.
6. Tomar capturas de pantalla de las siguientes partes:
    - Configuración del Job en Jenkins
    - Pipeline ejecutándose
    - Resultado final del Job (todas las etapas en verde)
    - Verificación del servicio funcionando (curl http://servidor:8080/health)
7. Preparar un documento (PDF o DOCX) con las capturas, comentarios sobre errores encontrados y cómo los solucionó.

## Entrega:
    Debes subir a esta tarea un archivo .zip o .rar que contenga:

    Documento con capturas y comentarios (.pdf o .docx)

    Jenkinsfile utilizado

    Captura del artefacto desplegado en el servidor

    Enlace al repositorio GitHub del proyecto (si fue modificado)
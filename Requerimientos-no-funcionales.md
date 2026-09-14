| ID | Atributo | Requerimiento No Funcional | Prioridad |
| :--- | :--- | :--- | :--- |
| **RNF01** | Seguridad | La comunicación entre cliente web y API debe cifrarse mediante HTTPS (TLS 1.2+). | Alta |
| **RNF02** | Seguridad | Las contraseñas de usuarios deben almacenarse cifradas mediante hashing seguro (bcrypt). | Alta |
| **RNF03** | Seguridad | Implementar control de acceso (RBAC) para limitar la vista a los documentos propios o asignados. | Alta |
| **RNF04** | Seguridad | La API debe autenticar y autorizar cada petición HTTP mediante tokens JWT. | Alta |
| **RNF05** | Disponibilidad | Despliegue en infraestructura Cloud garantizando un uptime mínimo del 99%. | Alta |
| **RNF06** | Rendimiento | Respuestas de la API en menos de 200 ms y renderizado de PDF en menos de 2 segundos. | Alta |
| **RNF07** | Escalabilidad | Arquitectura backend stateless para permitir escalado horizontal según la carga. | Media |
| **RNF08** | Compatibilidad | Interfaz web 100% funcional y responsive en Chrome, Firefox, Safari y Edge. | Media |
| **RNF09** | Integridad | Verificación de integridad del PDF firmado mediante hash criptográfico SHA-256. | Alta |
| **RNF10** | Auditoría | Registrar fecha/hora (UTC), dirección IP e ID de usuario para cada acción sobre un documento. | Alta |
| **RNF11** | Mantenibilidad | Backend organizado bajo una arquitectura modular y en capas. | Media |
| **RNF12** | Rendimiento PDF | Incrustación de firma y procesamiento de archivos de hasta 20 MB en menos de 5 segundos. | Alta |
| **RNF13** | Respaldo | Respaldos automáticos diarios de la base de datos con retención de 30 días. | Media |
| **RNF14** | Legitimidad / Legal | Estampado de firma en el archivo PDF generado con resolución mínima de 300 DPI. | Media |
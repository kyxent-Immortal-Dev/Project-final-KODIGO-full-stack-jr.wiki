Welcome to the Project-final-KODIGO-full-stack-jr wiki!

En este apartado estarán disponibles los diagramas ER, clases y casos de uso.
![image](https://github.com/user-attachments/assets/892c6e5a-28c2-42ae-b711-3e6cd62734f1)

![image](https://github.com/user-attachments/assets/12b848c0-80de-46d5-bee9-da393792c071)


Características clave de la integración:
1. **Entidades compartidas**: El usuario es central para ambos sistemas
2. **Sistema de autenticación unificado**: El token sirve para ambas APIs
3. **Relaciones cruzadas**:
   - Usuarios pueden crear productos
   - Usuarios pueden comentar y valorar productos
4. **Servicios compartidos**:
   - AuthService maneja la autenticación para ambas APIs
   - EstadisticasService cubre métricas de usuarios y productos

Los controladores REST quedarían organizados en:
- `/api/usuarios`
- `/api/productos`
- `/api/auth`
- `/api/estadisticas`
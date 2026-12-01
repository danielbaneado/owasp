# Docker Compose 

- URL del servicio interno y secreto de sesión expuestos en lugar de usar un .env -> A02
- Puertos hardcodeados

# Docs

- server.js - línea 3: La declaración "text/plain" supone un problema de seguridad en el caso de que se devuelvan credenciales como tokens, contraseñas u otros datos personales. Dado que no se usa HTTPS o se declara el nosniff, la app queda expuesta a ataques XSS -> A01/A06

...
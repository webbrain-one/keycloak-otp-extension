

# Extensión OTP para Keycloak

Este proyecto proporciona autenticadores personalizados para Keycloak para mejorar sus capacidades de OTP (Código de Uso Único). Incluye:

- **Autenticador solo por número de teléfono**: Permite la autenticación utilizando únicamente un número de teléfono.
- **Autenticador OTP**: Mejora el mecanismo de autenticación OTP predeterminado.

## Características

- Flujos de autenticación personalizables.
- Integración con servicios externos para la entrega del OTP.
- Soporte para diversos algoritmos y configuraciones de OTP.

## Prerrequisitos

- **Java Development Kit (JDK)**: Asegúrese de tener el JDK instalado.
- **Apache Maven**: Necesario para compilar el proyecto.
- **Docker**: Se utiliza para contenerizar la aplicación.

## Cómo funciona
Permite a los usuarios iniciar sesión/registrarse con su número de teléfono. Para este fin, es **necesario** agregar el [atributo de número de teléfono](#necessary-attribute-phonenumber-field) a los atributos del perfil de usuario del Realm. Debe crear un nuevo flujo de autenticación para poner en marcha este mecanismo de autenticación.
Esta extensión generará un código OTP ([la longitud puede configurarse a través de Keycloak](#available-configuration-on-otp-extension)) y enviará una solicitud HTTP POST a un backend ([puede configurarse a través de Keycloak](#available-configuration-on-otp-extension)) con la siguiente carga útil:
```json
{
  "phoneNumber": "+1(252) 261-5179",
  "otpCode": "31311"
}
```
Además, [el TTL del OTP es configurable](#available-configuration-on-otp-extension).

#### Atributo necesario (campo phoneNumber)
![assets/setting_attribute.png](assets/setting_attribute.png)
#### Flujo de autenticación de ejemplo
![assets/custom_authentication_flow.png](assets/custom_authentication_flow.png)
#### Configuración disponible en la extensión OTP
![assets/otp_configuration.png](assets/otp_configuration.png)
#### Configuración del flujo de autenticación en el cliente
![assets/setting_authentication_flow_in_client.png](assets/setting_authentication_flow_in_client.png)

## Instalación

1. **Clonar el Repositorio**:

   ```bash
   git clone https://github.com/Alireza-Kiani/keycloak-otp-extension.git
   cd keycloak-otp-extension
    ```
2. **Compilar el Proyecto**:
   ```bash
    mvn clean package -DskipTests
   ```
3. **Compilar el Proyecto**:
   ```bash
    docker build -t keycloak-otp-extension .
   ```
4. **Compilar el Proyecto**:
   ```bash
     docker run -p 8080:8080 keycloak-otp-extension
   ```

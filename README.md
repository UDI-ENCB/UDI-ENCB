# Sistema de administracion de la UDI ENCB


Este sistema tiene como proposito proporcionar una herramienta que permita al personal de la UDI manejar distintos procesos como:

- Administracion de los usuarios de la comunidad de la ENCB: Agregar, editar, eliminar y consultar a Alumnos, Docentes, PAAEs
- Crear y validar cuentas de usuarios para el acceso a las distintas aplicaciones del sistema (Profesores y Administradores)
- Solicitar el apartado de aulas de computo para impartir clases 
- 
    
**Pendientes**
- Cartas de no adeudo
- Impresion de credenciales
  

## Arquitectura General
![Arquitectura General](./Diagramas/ArquitecturaPrincipal.svg)

El sistema funciona en un esquema cliente servidor. Del lado del cliente se tiene una SPA en React con react-router. Del lado del servidor se tiene un equema basado en micro servicios administrador por un servidor Nginx.

Adicionalmente se tiene  una app de escritorio para el registro de los usuarios en aulas de computo que igualmente hace uso del servidor y de este esquema de microservicios. 

### Componentes principales y funcionamiento.

#### Frontend

&emsp;Tecnologias usadas:
+ React +  TypeScript
+ react-router
+ tailwind
+ sonner (Toast)
+ zod

Debido a que existen varias aplicaciones que funcionan de forma indepiente se opto por un sistema de "microfrontend". Se tiene un contenedor principal almacenado en el repositorio [UDI-FRONT](https://github.com/UDI-ENCB/UDI-FRONT). Cada app se desarrolla con las mismas tecnologias y se sirve como un componente, este componente es descargado por el contenedor principal y mostrado mediante react router. La ruta a esta app debe de ser unica y las sub-rutas deben de pertenecer a la misma aplicacion (dicha aplicacion debe de proporcionar su routerBrowser). Para agregar nuevas aplicaciones consulte  [UDI-FRONT](https://github.com/UDI-ENCB/UDI-FRONT)


#### Backend

&emsp;Tecnologias usadas:
+ Ngingx
+ Docker
+ PostgreSQL

Igualmente se maneja un sistema de microservicios en el backend. Con el fin de tener un mejor manejo de los distintos servicios sin la necesidad de afectar a otros.

A manera de API Getway se utiliza un servidor de Nginx. Las rutas para acceder a los servicios deben de comenzar con `/api` seguido de un nombre unico para el servicio por ejemplo: `/api/aulas`, el servidor de nginx se configura para que todo el trafico, que consulte la ruta o subruta de `/api/aulas`, se redirija a el servicios correspodiente. 

Los servicios pueden desarrollarse en la tecnologia mas conveniente (nodejs, python, php, java, etc). Todo servicio se montara en un contenedor de docker, por lo que es necesario que el proyecte cuente con su respectivo `Dockerfile` y `docker-compose.yml` (compose.yml). Ademas de utilizar un archivo de variables de entorno (.env) para su configuracion. Si se requiere comunicacion entre contenedores (incluyendo bases de datos) es necesario suscribir el contenedor a la network de docker `udi_encb_network`

Para la autenticacion de usuario se usa JWT y cada servicio, de ser necesario, debe de verificar el Token y el rol del usuario. Para mas informacion consulte el repositorio [API-AUTENTICACION](https://github.com/UDI-ENCB/API-AUTENTICACION)

### Aplicaciones

Cada aplicacion debe de contener su propio reposotorio tanto para el frontend como para el backend. Aqui se ofrece una breve descripcion de la lista de aplicaciones con enlaces a los repositorios. Para saber como se instala cada aplicacion, requerimientos y configuracion lea el README.md de cada uno

#### Contenedor principal
Este contenedor se encarga de sotener al resto de aplicaciones y autenticar al usuario. Ademas contiene los formularios para login y registro de nuevos usuarios

**Repos relacionados**
- [UDI-FRONT](https://github.com/UDI-ENCB/UDI-FRONT)
- [API-AUTENTICACION](https://github.com/UDI-ENCB/API-AUTENTICACION)

#### Comunidad encb
Para el sistema de registro, impresion de credencial y cobros, se tiene un CRUD de la comunidad de la ENCB. Aqui se almcenan los datos relevantes para nosotros como Nombre, CURP, Boleta/Numero empleado, Carrera/Departamento, etc. Ademas de contar con un "Monedero electronico". 

**Repos relacionados**
- [UDI-ADMIN-COMUNIDAD](https://github.com/UDI-ENCB/UDI-ADMIN-COMUNIDAD)
- [API-COMUNIDAD-ENCB](https://github.com/UDI-ENCB/API-COMUNIDAD-ENCB)

#### Cuentas
Para tener acceso a distintas aplicacion, se tiene un sistema de cuentas, que permite asignar roles y dar acceso y permisos sobre distitas aplicaciones.

- [ADMIN-CUENTAS-FRONT](https://github.com/UDI-ENCB/ADMIN-CUENTAS-FRONT)
- [API-AUTENTICACION](https://github.com/UDI-ENCB/API-AUTENTICACION)

#### Apartado de Aulas
La udi cuenta con aulas de computo que se prestan a los profesores. Esta app, a travez de una cuenta en el sistema, les permite reservar aulas, consultarlas y cancelarlas, ademas de permitir  visualizar en un calendario las reservas pendientes.

- [FRON-APARTADO-AULAS](https://github.com/UDI-ENCB/FRON-APARTADO-AULAS)
- [API-APARTADO-AULAS](https://github.com/UDI-ENCB/API-APARTADO-AULAS)


### Guia general de instalacion

Aqui se ofrece una pequeña guia de la secuencia y las consideraciones necesarias para su correcto funcionamiento. Sin embargo para consultar comandos o configuraciones especificas es necesario consultar el `README.md` de cada repositorio.

#### PREREQUISITOS
##### Docker
Tanto los servicios como la base de datos corren en contenedores docker. Por lo tanto es necesario tener instalado `Docker` y `Docker compose`.
Una vez instalado Docker es necesario configurar un network para que todos los servicios puedan conectarse con la Base de datos. 
```sh
docker network create --driver bridge udi_encb_network
```
En el docker compose de cada servicio debe de estar especificado esta network y configurada de la siguiente manera.

```yml
networks:
  udi_encb_network:
    external: true
```
Como `HOST` de base de datos se usa el nombre del contenedor.

##### Nginx
Como servidor web, se utiliza `nginx`. Este hace la funcion de reverse proxy y se usa para cifrar la conexion mediante SSL. Para ver su configuracion y como esta estructurado el servidor vea el [PASO 4](#paso-4-servidor)

#### PASO 1: Base de datos

El corazon de este sistema es la base de datos. Como gestor se usa PostgresSQL 16 y se monta sobre un contenedor de Docker. Se habilito el repositorio [UDI-ENCB-DB](https://github.com/UDI-ENCB/UDI-ENCB-DB) en el cual se encuentra el Dockerfile necesario para construir la imagen de postgres, este por defecto carga el esquema de bases de datos y ejecuta los scripts necesarios para registrar los catalogos. 

En el arivo `docker-compose.yml` se pueden configurar las variables de entorno necesarias para la autenticacion de la BD.
Se requiere modificar la seccion de networks del `docker-compose.yml`

```yml
networks:
  udi_encb_network:
    external: true
```

#### PASO 2: Autenticacion

Debido a que la mayoria de sistemas requiere de verificacion de roles y permisos, se desarrollo la [API-AUTENTICACION](https://github.com/UDI-ENCB/API-AUTENTICACION). Esta API se encarga de validad a usuarios, recibir solicitudes de cuentas nuevas y validarlas. Cuando se requiere iniciar secion en el sistema, esta api valida al usuario y genera un JWT. 
Todas las aplicaciones que requiera validar al usuario lo pueden hacer mediante el token de la solicitud. 

Para que este sistema funcion se tienen que haber completado el [PASO 1](#paso-1-base-de-datos). Antes de usar el resto de apps es necesario realizar un `seed` de la base de datos. Esta operacion se encuentra especificada en el repositorio, y se encarga de registrar un primer usuario con rol de superusuario.

#### PASO 3: Servicios.

Actualmente existen 3 servicios funcionales: Comunidad, Apartado Aulas, Cuentas. Estos 3 servicio son independientes y se pueden montar en el orden que se desee. El orden recomendado es

- [API-COMUNIDAD-ENCB](https://github.com/UDI-ENCB/API-COMUNIDAD-ENCB)
- [API-APARTADO-AULAS](https://github.com/UDI-ENCB/API-APARTADO-AULAS)

**Nota: Para la aplicacion de Cuentas se hace uso de la api de autenticacion**

Estos servicios, en terminos generales, se montan con docker compose. Sin embargo es necesario ver la guia de instalacion de cada uno en el `README.md`.

Ademas para conectarse a la base de datos cada contenedor debe de estar dentro de la network de docker `udi_encb_network`. Esto se hace verificando la seiguiente configuracion del archivo `docker-compose.yml`

```yml
#Verificar que la network este configurada de la siguiente forma.
networks:
  udi_encb_network:
    external: true
```

Tambien hay que resaltar, que de ser necesario, debe de incluirse un archivo `.env.example` donde se espeficiquen las variables de entorno necesarias para la configuracion del servicio. Unas de las variables de entorno que se usaran en practicamente todos los servicios son las siguientes.

```dotenv
SECRET_KEY="tu_secret_key_de_64_caracteres_minimo_para_HS256_seguro"
SECRET_KEY_REFRESH="tu_refresh_key_de_64_caracteres_minimo_para_HS256"
SECRET_KEY_SIGN="PRUEBA DE SECREET KEY SIGN 123456"
```

Estas variables tienen que tener una longitud de 64 caracteres y son usadas por [API-AUTENTICACION](https://github.com/UDI-ENCB/API-AUTENTICACION), para generar los token de autenticacion correspondiente y usadas por el resto de servicios para verificar la identidad y rol del usuario.

#### PASO 4: Servidor.

Para que el servidor pueda recibir solicitudes que apunten a diferentes servicios se usa `Nginx` este es un servidor HTTP que permite configuraciones en modo proxy de una manera muy sencilla: Esto quiere decir que podemos redirigir las solicitudes hacia distintos servicios o servidores dando la apariencia de que es un solo servidor. 

La configuracion actual se encuentra en el archivo [nginx.conf](./nginx.conf). Para agregar un nuevo servicio es necesario crear un `upstream` con el servidor y el puerto

```nginx
upstream api_apartado {
        server localhost:5003;
}
```

Posteriormente se tiene que agregar una regla para el servicio especifico. Esta regla corresponde al endpoint asignado.

```nginx
        #Todos los endpoints del servicio de Autenticacion deben de empezar con /api/auth
        #http://api_auth es el upstream creado
        location /api/auth {
                proxy_pass http://api_auth;
                proxy_http_version 1.1;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
        }
```
Este archivo debe configuracion debe de estar en : `/etc/nginx/sites-available/`. Ademas de crear un link simbolico a la ruta `/etc/nginx/sites-enable/`

```bash
    ln -s /etc/nginx/sites-available/udi-encb /etc/nginx/sites-enable/udi-encb
```

Cada que se agrega o modifica el archiv se debe de probar el archivo y recargar el servicio.

```bash
# Probar configuracion
nginx -t

# Recargar Nginx
nginx -s reload
```


#### PASO 5: FRONTEND

Es recomendable que antes de instalar una app en el frontend se levante su servicio correspondiene.

Toda la aplicacion esta desarrollada en `Vite` con `React + TypeScript` y  cada aplicacione se desarrolla como un componente de react independiente. Este componente se instala a tra vez de github y npm. Por lo que el deben de estar correctamente configurados los archivos `package*.json` `*.tsconfgi` y `vite.config.ts`.

Ademas, estos paquetes se encuentran en repositorios privados. Por lo tanto es necesario configurar un par de claves ssh para que npm pueda descargar los componentes desde los repositorios. Se siguen los pasos de los docs de [GitHub](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
Las opciones solicitadas podemos dejarlas por defecto.

Se crearan dos archivos en el directorio `~/.ssh`. Por defecto tendran los nombres `id_ed25519` e `id_ed25519.pub`. Tenemos que añadir el primer archivo al `ssh-agent` y el contenido del segundo se agregara a GitHub.

```bash
# Añadir clave privada a ssh
ssh-add ~/.ssh/id_ed25519

# Copiar contenido de clave publica
cat ~/.ssh/id_ed25519.pub
```

Una vez configurado ssh y el resto de componentes se construye la aplicacion y se copia al directorio `html` del sistema.

```bash
# Estos comandos se pueden ejecutar desde el directorio del proyecto
# Limpiamos directorios si existen
rm -rf dist node_modules 
rm -rf /var/www/html/*

# Instalamos dependencias en limpio 
npm install --prefer-online

# Contruimos app
npm run build

# Copiamos archivos
cp ./dist/* /var/www/html/
```

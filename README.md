# Trama · Cómo levantar el proyecto con Docker

Esta es mi mejora individual para el recuperatorio del TPO (opción 3: Docker).

La idea es que no haga falta instalar Java, Node ni MySQL para probar el proyecto: con Docker Desktop y un solo comando se levantan la base de datos, el back y el front.

## Antes de empezar

Solo se necesita tener **Docker Desktop** instalado y abierto, y **Git** para clonar los repos.

## Pasos

### 1. Clonar los dos repos en la misma carpeta

El back y el front están en repos separados, y el `docker-compose.yml` (que está en este repo) busca el front en la carpeta de al lado. Por eso hay que clonarlos uno junto al otro:

```bash
git clone https://github.com/julietadefino/back-ecommerce.git
git clone https://github.com/valsalama/front-ecommerce.git
```

Tiene que quedar así:

```
alguna-carpeta/
├── back-ecommerce/
└── front-ecommerce/
```

### 2. Crear el `.env`

Las contraseñas no están en el repo: van en un archivo `.env` que no se sube a GitHub. Hay un `.env.example` de molde, así que alcanza con copiarlo y completar los valores:

```bash
cd back-ecommerce
cp .env.example .env
```

(En PowerShell es `copy .env.example .env`.)

Adentro hay que poner una contraseña para MySQL (`DB_PASSWORD`) y una clave para firmar los JWT (`JWT_SECRET`). La clave tiene que estar en Base64 y tener al menos 32 bytes; se puede generar con `openssl rand -base64 32`.

### 3. Levantar todo

```bash
docker compose up --build
```

La primera vez tarda unos minutos porque descarga las imágenes y compila el back y el front. Las siguientes es mucho más rápido.

### 4. Abrir la app

Entrar a **http://localhost:3000** y listo.

## Cómo está armado

Son tres contenedores:

- **mysql**: la base de datos, con la imagen oficial de MySQL 8. Los datos se guardan en un volumen, así que no se pierden al apagar los contenedores.
- **backend**: el back en Spring Boot. Tiene un Dockerfile multi-stage: en la primera etapa Maven compila el `.jar`, y la imagen final solo lleva Java 17 (JRE) y ese `.jar`.
- **frontend**: el front en React. También es multi-stage: Node y Vite generan el build, y la imagen final es un Nginx que sirve esos archivos.

```
navegador → localhost:3000 → Nginx (front)
                               ├─ páginas de React
                               └─ /api/... → back (Spring Boot) → MySQL
```

Algunas decisiones que tomé:

- **Solo se expone el puerto del front (3000).** Al back y a la base no se puede entrar desde afuera; solo se ven entre ellos dentro de la red de Docker.
- **Nginx hace de proxy para `/api`**, igual que hacía el proxy de Vite en desarrollo. Como todo sale del mismo origen, no hay problemas de CORS y las cookies del login funcionan sin tocar nada.
- **El back espera a que MySQL esté listo** antes de arrancar (con un healthcheck), así no falla la conexión en el primer arranque.
- **No modifiqué código de la aplicación.** El back ya leía su configuración de variables de entorno, así que solo agregué lo necesario para Docker.

## Comandos que me sirvieron

```bash
docker compose up --build -d     # levantar en segundo plano
docker compose ps                # ver qué está corriendo
docker compose logs -f backend   # ver el log del back
docker compose down              # apagar (los datos quedan guardados)
docker compose down -v           # apagar y borrar la base
```

## Para probar como administrador

Cuando alguien se registra, queda como usuario común. Para tener un admin hay que cambiarle el rol en la base, desde adentro del contenedor:

```bash
docker compose exec mysql mysql -uroot -p ecommerce_db -e "UPDATE usuarios SET rol='ADMIN' WHERE nombre_usuario='tu-mail@ejemplo.com';"
```

Pide la contraseña del `.env`. Después hay que cerrar sesión y volver a entrar, porque el rol viaja dentro del token.

## Más info del proyecto

La documentación original del back (endpoints, colección de Postman, etc.) está en [`back-ecommerce/README.md`](back-ecommerce/README.md).
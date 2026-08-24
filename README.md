# Consultorio — Frontend

Interfaz web del sistema de gestión de consultorio médico: agenda multi-médico,
historia clínica, recetas y órdenes de examen.

El servidor vive en un repositorio aparte:
[backend_consultorio](https://github.com/systemjfp-dot/backend_consultorio).

## Qué hay aquí

```
apps/web           La aplicación React
packages/shared    Permisos, roles y contratos de datos
```

`packages/shared` es **código compartido con el backend**: los 40 permisos, la
matriz de roles y los esquemas Zod con los que se validan los formularios son
exactamente los mismos que aplica el servidor. Vive duplicado en los dos
repositorios, así que **al cambiarlo aquí hay que llevar el mismo cambio al
backend**. Si se desincroniza, el formulario aceptará datos que la API rechaza,
o el menú ofrecerá opciones que responden 403.

## Requisitos

- Node.js ≥ 22
- pnpm 10
- El backend corriendo (por defecto en `http://localhost:3000`)

## Puesta en marcha

```bash
pnpm install
pnpm dev            # http://localhost:5173
```

Las llamadas a `/api` se redirigen al backend mediante el proxy de Vite, así que
la aplicación usa rutas relativas y no necesita saber el puerto del servidor.

### Varios consultorios

El sistema puede atender a varios consultorios independientes desde un mismo
despliegue, y el que corresponde se decide por el **dominio**. En desarrollo se
entra por subdominios de `localhost`, que el navegador resuelve solo:

```
http://sanrafael.localhost:5173
http://sansantiago.localhost:5173
```

El proxy de Vite está configurado con `changeOrigin: false` a propósito:
reescribir la cabecera `Host` borraría justo el dato con el que el backend
decide a qué consultorio pertenece la petición.

## Comandos

```bash
pnpm dev          # servidor de desarrollo
pnpm build        # compila a dist/
pnpm test         # pruebas (Vitest + Testing Library)
pnpm typecheck    # comprueba los tipos
pnpm lint         # ESLint
```

## Notas de diseño

- **El token de acceso se guarda en memoria**, nunca en `localStorage`: lo que
  vive ahí lo lee cualquier script inyectado en la página. La sesión se
  restaura al recargar con una cookie `httpOnly` de refresco.
- **Mobile-first**: la recepción trabaja de pie y con el teléfono en la mano.
  Los objetivos táctiles no bajan de 44 px.
- El menú se filtra con la misma matriz de permisos que aplica el servidor.
  Eso es presentación, no seguridad: quien conozca una URL puede escribirla, y
  ahí lo que decide es la API.

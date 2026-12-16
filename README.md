# Sitio web de pruebas para Render

Sitio mínimo en **Node.js + Express**, listo para compilar y desplegar en [Render](https://render.com).

## Estructura

```
sitio-pruebas-render/
├── package.json      # Dependencias y script de arranque (start)
├── server.js         # Servidor Express (usa el puerto de Render: process.env.PORT)
├── public/
│   └── index.html    # Página principal
├── render.yaml       # Blueprint: configuración automática en Render
├── .gitignore
└── README.md
```

## Probarlo en tu computadora (opcional)

```bash
npm install
npm start
```

Abrí en el navegador: http://localhost:10000
Y probá el endpoint de salud: http://localhost:10000/health

## Desplegar en Render

### Opción A — Manual (desde el panel de Render)

1. Subí esta carpeta a un repositorio en GitHub (o GitLab/Bitbucket).
2. En Render: **New + → Web Service**.
3. Conectá tu repositorio.
4. Configurá:
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
5. Creá el servicio y esperá el primer despliegue.
6. Render te dará una URL, por ejemplo: `https://sitio-pruebas-render.onrender.com`

> Nota: Render asigna el puerto automáticamente por la variable de entorno `PORT`.
> El código ya la usa, no tenés que cambiar nada.

### Opción B — Con Blueprint (automática)

1. Subí esta carpeta a GitHub, incluyendo el archivo `render.yaml`.
2. En Render: **New + → Blueprint**.
3. Seleccioná tu repositorio. Render leerá `render.yaml` y creará el servicio
   con el build/start command y el health check ya configurados.

## Endpoints

| Ruta       | Descripción                                  |
|------------|----------------------------------------------|
| `GET /`    | Página principal (prueba visual)             |
| `GET /health` | Estado del servidor en JSON               |

## Notas

- Plan gratuito: el servicio puede "dormirse" tras inactividad y tardar
  unos segundos en despertar en la primera visita.
- Para agregar otras librerías: `npm install <paquete>` y revisá que
  `package.json` se actualice.

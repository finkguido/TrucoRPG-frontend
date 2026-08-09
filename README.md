# Truco y Maña — Frontend

Cliente web de **Truco y Maña** (Angular 20 + Phaser 3).

Proyecto final de carrera **Desarrollador Web** (equipo).  
Backend: [TrucoRPG-backend](https://github.com/finkguido/TrucoRPG-backend) · Hub: [TrucoRPG](https://github.com/finkguido/TrucoRPG)

## Demo

[Ver demo en YouTube](https://youtu.be/fgc4qisL1Fs)

## Stack

- Angular 20 (standalone)
- Phaser 3 (mapas / exploración)
- SignalR (multijugador)
- Proxy local a la API en `:5001`

## Mi aporte en el front

Solo lo necesario para el combate del modo historia: integración con la API de historia, UI de pelea, animaciones/carteles de habilidades y NPCs de rivales.  
Mapas Phaser y UI general: compañeras del equipo. Multijugador/bots/truco clásico: compañeros.

## Requisitos

- Node.js 20+ (o compatible)
- Backend corriendo en `http://localhost:5001`

## Cómo correr

```bash
npm install
npm start
```

Abre `http://localhost:4200`.  
`npm start` usa `proxy.conf.json` (`/api` y `/gamehub` → `localhost:5001`).

## Scripts útiles

| Comando | Descripción |
|---------|-------------|
| `npm start` | Dev server + proxy |
| `npm run build` | Build de producción |

## Autor

Guido Fink — [finkguido](https://github.com/finkguido)

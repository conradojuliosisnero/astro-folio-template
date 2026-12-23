---
title: "Minuto 90"
summary: "Project"
date: "Nov 07 2026"
draft: false
tags:
- Next.js
- React
- Javascript
- Tailwind CSS
- shadcn/ui
- Firebase
- PWA
- Web Push

cover: ./cover.webp
demoUrl: https://minutonoventa.vercel.app/
repoUrl: https://github.com/conradojuliosisnero/futbolapp
---

Minuto 90 es una PWA de fútbol con partidos en vivo, tablas de posiciones, equipos, jugadores y noticias en español.
Cubre la Liga BetPlay, ligas europeas, la Libertadores y otras ligas de América.

- Los datos vienen de tres fuentes (football-data.org, ESPN y API-Football) y se consultan desde el servidor con la caché de Next.js, así la API key nunca llega al navegador.
- Login con correo o Google usando Firebase Authentication, y datos de usuario en Firestore.
- Notificaciones push y diseño responsive para móvil, tablet y escritorio.

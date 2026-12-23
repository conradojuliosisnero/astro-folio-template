---
title: "Aula"
summary: "Project"
date: "Nov 04 2026"
draft: false
tags:
- Next.js
- TypeScript
- Fastify
- Socket.IO
- Prisma
- BullMQ
- Tailwind CSS
- IA

repoUrl: https://github.com/conradojuliosisnero/clac
---

Una app para profesores de idiomas: la profe crea grupos y lecciones, genera tres estrategias de clase con IA, elige una, la usa en clase y deja su feedback.
La interfaz está en español, inglés y francés.

Es un monorepo con pnpm: la web en Next.js con TanStack Query y next-intl, la API en Fastify con Socket.IO, Prisma y Better Auth, y un worker con BullMQ para los trabajos en segundo plano.
El proyecto sigue en desarrollo.

# Las 4 C de la IA: deja de correr detrás y mejora mientras ella mejora

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Las 4 C de la IA](guia/assets/banner-es.jpg)](https://inematds.github.io/preparar-ia-2027/guia/es/)

## Qué es

Un kit gratis para quienes usan IA en el trabajo y sienten que siempre se están quedando atrás. En lugar de correr detrás de cada novedad, le das un papel a la IA: consultor, colega, contratista o coach. Cada papel viene con un pedido listo y la señal de cuándo pasar al siguiente. Solo necesitas un chat de IA; no hay nada que programar ni instalar.

## 📖 Guía de uso

**https://inematds.github.io/preparar-ia-2027/guia/es/**

🎬 Video (en portugués): [Deja de correr detrás de la IA: las cuatro C para usar en 2027 sin quedarte atrás](https://www.youtube.com/watch?v=TlU-WJdi8Zo)

## Pídeselo a tu IA

```
Quiero usar la IA con el método de las cuatro C, en el que ella tiene un papel: consultor (responde), colega (conoce mi trabajo), contratista (hace la tarea y se detiene en los puntos que yo marque) y coach (me entrena).
Hazme una pregunta a la vez para descubrir qué papel le sirve a mi tarea de esta semana. Después dame el pedido listo para ese papel y la señal de que puedo pasar al siguiente. No pidas datos de clientes, de salud ni de mis finanzas.
```

## Ficha de las 4 C

| | 1 · Consultor | 2 · Colega | 3 · Contratista | 4 · Coach |
|---|---|---|---|---|
| La IA | responde | piensa contigo | hace la tarea | te entrena |
| Tú | preguntas mejor | piensas mejor | marcas paradas y revisas | aprendes mejor |
| Sube cuando | incluso con AIMS, sale genérico porque ella no te conoce | el resultado suena como tú | la tarea repetida funciona durante semanas, las paradas funcionan y tú revisas | úsalo desde el primer día |

Versión para completar: [kit/es/FICHA.md](kit/es/FICHA.md).

## Cuánto cuesta

La guía y el kit son gratis y abiertos. Necesitas un chat de IA: muchos tienen un plan sin costo, con límite, y otros piden suscripción. El kit no llama a ningún servicio de pago por uso.

## Qué incluye el kit

Este kit sirve para que uses la IA con un papel claro y sigas aprendiendo. Para eso, recibes:

- [1 · Consultor](kit/es/1-consultor.md): pedido en blanco con AIMS y el ejemplo del contrato.
- [2 · Colega](kit/es/2-colega.md): presentación, entrevista y tu idea primero.
- [3 · Contratista](kit/es/3-contratado.md): ficha de puntos de parada y qué revisar.
- [4 · Coach](kit/es/4-coach.md): ensayo de una conversación difícil y los dos baldes (información × transformación).
- [Ficha de las 4 C](kit/es/FICHA.md): los papeles lado a lado y tu próximo paso.
- [Playbook](PLAYBOOK.es.md): cuatro semanas para incorporarlo a tu rutina.

---

## Instalación técnica

No hay instalación: son archivos Markdown. La carpeta `guia/es/` es una página estática publicada con GitHub Pages.

## El proceso, de principio a fin

1. 🧠 Abres la [ficha](kit/es/FICHA.md) y marcas tu papel de hoy.
2. 🧠 Pegas el pedido del papel en el chat de IA y haces una tarea real.
3. 🧠 Revisas el resultado y anotas la señal para subir.
4. 🧠 Quien mantiene la guía: edita el cuerpo de la página, la arma y la revisa con `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .`
5. ⚙️ `git push` publica mediante GitHub Actions (`.github/workflows/pages.yml`).

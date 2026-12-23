# 🎓 Aprende con Catalog / Learn with Catalog

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Catalog** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo guardar un cambio y avisar a otros sin que se pierda ninguna de las dos cosas?

## Paso 1: Escribir el evento junto al dato

El evento se guarda en la misma transacción que el producto. Un proceso aparte lo envía después.

> **Aprendizaje clave:** no intentes guardar en dos sistemas a la vez: guarda en uno y propaga.

## Paso 2: Tratar el dinero como entero

Un precio es una cantidad entera más una moneda. Sumar pesos con dólares es un error, no un resultado.

> **Aprendizaje clave:** los tipos pueden impedir errores que un comentario solo advierte.

## Paso 3: Exigir los datos cuando nacen

La probabilidad de caída era opcional y su ausencia bloqueó las batallas semanas después, en otro servicio.

> **Aprendizaje clave:** un dato que alguien necesitará debe pedirse al crearlo.

## 🧪 Ejercicios

1. Crea un arma sin probabilidad de caída desde `/api/docs` y lee la respuesta.
2. Dibuja los estados de un producto y qué acción lleva de uno a otro.
3. Compara filtrar antes y después de paginar con 20 productos y páginas de 16.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Catalog** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you save a change and tell others about it without losing either one?

## Step 1: Store the event with the data

The event is saved in the same transaction as the product. A separate process sends it later.

> **Key takeaway:** do not write to two systems at once: write to one and propagate.

## Step 2: Treat money as an integer

A price is a whole amount plus a currency. Adding pesos to dollars is an error, not a result.

> **Key takeaway:** types can prevent mistakes that a comment only warns about.

## Step 3: Ask for data at creation

Drop chance was optional, and its absence blocked battles weeks later, in another service.

> **Key takeaway:** data someone will need must be required when it is created.

## 🧪 Exercises

1. Create a weapon without a drop chance from `/api/docs` and read the response.
2. Draw the product states and which action moves between them.
3. Compare filtering before and after pagination with 20 products and pages of 16.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

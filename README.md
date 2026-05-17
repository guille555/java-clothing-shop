# Prototipo de E-Commerce Fullstack basado en contenedores Docker

Este proyecto contiene el desarrollo de un prototipo funcional de un E-Commerce enfocado en la modularidad, la separación de responsabilidades y orquestación de servicios en entornos aislados. El objetivo principal es integrar un backend en Java con un proyecto frontend basado en Deno.

# Arquitectura del proyecto

Base de datos: Incluye las tablas y funciones que permiten gestionar operaciones de carga masiva y búsquedas filtradas. La tecnología utilizada es PostgreSQL.

Backend (API Rest): Desarrollo en Java y Spring Boot. Utilizada para la lógica de negocio y la exposición del servicio para comunicarse con el frontend.

Frontend: Incluye Deno como runtime de JavaScript para un desarrollo que incluye SolidStart para que el usuario final pueda comunicarse con el frontend.

Infraestructura: Todo el ecosistema está gestionado mediante contenedores de Docker.

# Tecnologías utilizadas

* PostgreSQL
* Java (Spring Boot)
* Deno (SolidStart)
* Docker

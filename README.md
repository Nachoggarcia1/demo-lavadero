# Espuma: web para un lavadero de autos

En la portada hay un auto sucio con "LAVAME" escrito en la luneta, y lo lavás vos.

**[Probala online](https://nachoggarcia1.github.io/demo-lavadero/)**

![Captura de la página](captura.png)

## Qué tiene

- Lavado interactivo: pasás espuma, agua y paño con el mouse o el dedo. Si enjuagás sin espuma, la tierra no sale del todo.
- Color del auto a elección, y la patente que escribís aparece en el auto.
- Tabla de lavados con precio según el vehículo.
- Pronóstico real de viento y lluvia para elegir el día (Open-Meteo, gratis solo para uso no comercial).
- Reserva por box y horario, con seña simulada.

## Cómo verla

Entrá a [nachoggarcia1.github.io/demo-lavadero/](https://nachoggarcia1.github.io/demo-lavadero/), o descargá el repositorio y abrí `index.html` en el navegador. No hay que instalar nada.

## Reservas

Es una demo: el negocio, los precios y los horarios son inventados, y las reservas se simulan. La página está preparada para conectarse a una API de turnos: se completan `slug` y `api` en el objeto `CLUB`, al principio del script.

## Tecnología

HTML, CSS y JavaScript sin frameworks, en un solo archivo.

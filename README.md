# Rutas en el Metro de CDMX con A*

Aplicación de escritorio que calcula la mejor ruta entre dos estaciones de una parte del Metro de la Ciudad de México y la dibuja sobre el mapa.

Es una práctica de *Inteligencia Artificial* (3.º de Ingeniería Informática, UPM). La hicimos en un grupo de cuatro.

## Herramientas

Java, JavaFX y JUnit 5.

## Cómo funciona

Cada estación está guardada por línea, así que los transbordos son conexiones con su propio coste. El algoritmo A* usa como coste los minutos de trayecto y como heurística la distancia en línea recta dividida por la velocidad máxima, que nunca sobreestima y por eso siempre da la ruta óptima. Se puede pedir que penalice los transbordos o las estaciones sin ascensor.

## Requisitos

- JDK 21
- JavaFX SDK 21

## Resultados

Para todos los pares de estaciones, A* da el mismo tiempo mínimo que Dijkstra.

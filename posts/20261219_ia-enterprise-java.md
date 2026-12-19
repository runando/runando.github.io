---
title: "La IA entra en el Java de siempre (y por qué eso me alegra)"
date: 2026-12-19
tags: [IA, Java, Arquitectura]
excerpt: "Spring AI ya es estable y llega Spring AI Agent. La inteligencia artificial deja el cuaderno de experimentos y entra en el stack enterprise donde de verdad corren los sistemas. Esto va de arquitectura, no de prompts."
---
## La noticia que no era un chatbot

Esta semana, mientras los titulares iban de modelos nuevos a cada hora, ha pasado algo más silencioso y, para quien mantiene sistemas de verdad, más importante: **Spring AI ha llegado a versión estable** y ha aparecido **Spring AI Agent**, un proyecto para construir agentes dentro de aplicaciones Spring Boot.

Suena a nota al pie técnica. No lo es.

Significa que la inteligencia artificial ha salido del cuaderno de Python donde vivían los experimentos y ha entrado en el **Java corporativo, aburrido y fiable**, donde corre buena parte de los sistemas de una administración o una gran empresa.

Y esto lo escribo con más de veinte años de Java a la espalda, así que lo digo con conocimiento de causa, no de moda.

## Un expediente no vive en una demo

Es fácil enseñar una demo de IA. Abres un cuaderno, llamas a una API, sale un texto bonito, aplausos.

Un expediente administrativo no vive ahí. Vive en un servidor de aplicaciones, con sus transacciones, su control de acceso, su trazabilidad y su log que alguien revisa a las tres de la mañana cuando algo falla.

Meter IA en ese mundo no es pegar una llamada a un modelo. Es integrarla **sin romper lo que ya funciona**. Y ese es un problema de arquitectura, no de prompts.

Lo interesante de cómo lo están resolviendo es que no han inventado nada raro. Han usado los patrones de siempre:

- La llamada al modelo entra como **un componente más** en la cadena de la aplicación.
- Hay un **punto de confirmación humana** antes de que un agente ejecute una acción con consecuencias.
- Todo se apoya en **inyección de dependencias** y **separación de responsabilidades**, lo que llevamos décadas haciendo.

> La IA se está convirtiendo en infraestructura, no en espectáculo. Y la infraestructura la sostiene quien entiende de arquitectura.

## El problema real: te van a cambiar el modelo debajo de los pies

Aquí está la parte práctica, y donde la experiencia pesa más que el entusiasmo.

Solo en este mes de diciembre han salido media docena de modelos nuevos de primera línea. La pregunta útil, si tienes IA en producción, no es *"¿cuál es el mejor?"*. Es:

**¿Cuánto me cuesta cambiar cuando el mejor sea otro?**

Si tu código llama directo al SDK de un proveedor concreto, repartido por veinte sitios, cada cambio de modelo es una cirugía. La solución no es el framework de moda. Es un patrón que tiene más de treinta años: **Adapter**, hermano de **Strategy**.

La idea: tu aplicación no conoce a ningún proveedor. Conoce **una interfaz tuya**.

```python
from typing import Protocol

class ModeloLLM(Protocol):
    def responder(self, prompt: str) -> str:
        ...
```

Tu lógica de negocio habla siempre con `ModeloLLM`, nunca con un SDK concreto. Cada proveedor es un adaptador detrás de esa interfaz:

```python
class ClienteOpenAI:
    def responder(self, prompt: str) -> str:
        ...  # llamada a su SDK, devuelve texto

class ClienteClaude:
    def responder(self, prompt: str) -> str:
        ...  # otro SDK, devuelve texto

# En un único punto decides con cuál trabajas:
modelo: ModeloLLM = ClienteClaude()
```

Cambiar de modelo pasa a ser cambiar la línea donde eliges el adaptador. El resto del sistema no se entera de nada.

En el mundo Spring esto no hay ni que montarlo a mano: es precisamente lo que ofrece Spring AI, una capa que abstrae el proveedor y te deja la cañería (reintentos, trazas, herramientas) resuelta como un componente más de Spring Boot.

## Qué ganas con algo tan simple

1. **Comparar modelos** sobre el mismo código, sin reescribir nada.
2. **Tener plan B**: si un proveedor cae o sube el precio, enchufas otro.
3. **No quedar preso** de un SDK que mañana cambia su API sin avisar.

No es nostalgia de los patrones clásicos. Es que un problema nuevo —la avalancha de modelos— se resuelve bien con una idea vieja y probada: **aislar lo que cambia detrás de una interfaz estable**.

El acoplamiento directo al SDK de turno siempre se acaba pagando. Y siempre tarde y caro.

## Lo que me llevo de esta semana

Que la IA se vuelva ciudadana de primera en el stack enterprise es una buena noticia, y no solo técnica. Es un recordatorio de que lo que sostiene un sistema en producción no es el último truco de prompt, sino la arquitectura: dónde pones las costuras, qué aíslas, quién confirma antes de ejecutar, cómo dejas traza de todo.

Buena noticia, en fin, para los que llevamos años en esto.

Si tus sistemas núcleo siguen en Java y le estás dando vueltas a cómo meter IA dentro —o si prefieres tenerla por fuera como un servicio aparte—, me encuentras en [X](https://x.com/runando). Es justo el tipo de conversación que me interesa.

---

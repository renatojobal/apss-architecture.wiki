## 📐 Definición 
Un patrón arquitectónico es una solución general reutilizable para un problema que ocurre comúnmente en la arquitectura de software dentro de un contexto dado. Los patrones arquitectónicos a menudo se documentan como patrones de diseño de software.

Siguiendo la arquitectura de construcción tradicional, un 'estilo arquitectónico de software' es un método específico de construcción, caracterizado por las características que lo hacen notable ”(estilo arquitectónico).

Un estilo arquitectónico define: una familia de sistemas en términos de un patrón de organización estructural; un vocabulario de componentes y conectores, con restricciones sobre cómo se pueden combinar.

Los estilos arquitectónicos son 'paquetes' reutilizables de decisiones de diseño y restricciones que se aplican a una arquitectura para inducir las cualidades deseables elegidas.

## 📏 Tipos
En realidad existen muchos estilos documentados, sin embargo aquí vamos a habalr de 3 muy comunes: basado en componentes, orientado a servicios y arquitectura de microservicios
### Basado en componentes
La ingeniería de software basada en componentes (CBSE), también llamada desarrollo basado en componentes (CBD), es una rama de la ingeniería de software que enfatiza la separación de preocupaciones con respecto a la amplia funcionalidad disponible en un sistema de software dado. Es un enfoque basado en la reutilización para definir, implementar y componer componentes independientes débilmente acoplados en sistemas. Esta práctica tiene como objetivo generar un grado igualmente amplio de beneficios, tanto a corto como a largo plazo, para el software en sí y para las organizaciones que patrocinan dicho software.

#### ¿Qué son los componentes?
Los profesionales de la ingeniería de software consideran los componentes como parte de la plataforma inicial para la orientación al servicio. Los componentes desempeñan este papel, por ejemplo, en los servicios web y, más recientemente, en las arquitecturas orientadas a servicios (SOA), mediante las cuales el servicio web convierte un componente en un servicio y posteriormente hereda características adicionales más allá de las de un componente ordinario. 

### Orientado a servicios
En ingeniería de software, la arquitectura orientada a servicios (SOA) es un estilo arquitectónico que admite la orientación a servicios. [1] En consecuencia, también se aplica en el campo del diseño de software, donde los servicios se prestan a los otros componentes por los componentes de la aplicación, a través de un protocolo de comunicación a través de una red. Un servicio es una unidad discreta de funcionalidad a la que se puede acceder de forma remota y se puede actuar y actualizar de forma independiente, como recuperar un extracto de tarjeta de crédito en línea. SOA también pretende ser independiente de proveedores, productos y tecnologías.

La orientación al servicio es una forma de pensar en términos de servicios y desarrollo basado en servicios y los resultados de los servicios.

Un servicio tiene cuatro propiedades según una de las muchas definiciones de SOA:

Lógicamente, representa una actividad comercial repetible con un resultado específico.
Es autónomo.
Es una caja negra para sus consumidores, lo que significa que el consumidor no tiene que ser consciente del funcionamiento interno del servicio.
Puede estar compuesto por otros servicios.
Se pueden utilizar diferentes servicios en conjunto como una malla de servicios para proporcionar la funcionalidad de una gran aplicación de software, un principio que SOA comparte con la programación modular. La arquitectura orientada a servicios integra componentes de software distribuidos, mantenidos e implementados por separado. Está habilitado por tecnologías y estándares que facilitan la comunicación y cooperación de los componentes a través de una red, especialmente a través de una red IP.

SOA está relacionada con la idea de una interfaz de programación de aplicaciones (API), una interfaz o protocolo de comunicación entre diferentes partes de un programa informático destinado a simplificar la implementación y el mantenimiento del software. Una API se puede considerar como el servicio y la SOA como la arquitectura que permite que el servicio funcione.

### Arqutectura de microservicios
Una arquitectura de microservicio, una variante del estilo estructural de la arquitectura orientada a servicios (SOA), organiza una aplicación como una colección de servicios acoplados libremente. En una arquitectura de microservicios, los servicios son detallados y los protocolos son livianos. El objetivo es que los equipos puedan dar vida a sus servicios independientemente de los demás. El acoplamiento flexible reduce todo tipo de dependencias y las complejidades que las rodean, ya que los desarrolladores de servicios no necesitan preocuparse por los usuarios del servicio, no imponen sus cambios a los usuarios del servicio. Por lo tanto, permite a las organizaciones que desarrollan software crecer rápidamente y crecer, así como utilizar los servicios estándar más fácilmente. Los requisitos de comunicación son menores. Pero mantener el desacoplamiento tiene un costo. Las interfaces deben diseñarse cuidadosamente y tratarse como una API pública. Técnicas como tener múltiples interfaces en el mismo servicio, o múltiples versiones del mismo servicio, para no romper el código de los usuarios existentes.

## 🔍 Fuentes de consulta:
Perry, D. E.; Wolf, A. L. (1992). "Foundations for the study of software architecture". ACM SIGSOFT Software Engineering Notes. Consultado el 2021-11-04
Garlan & Shaw (1994). "An Introduction to Software Architecture" (PDF). Consultado el 2021-11-07.

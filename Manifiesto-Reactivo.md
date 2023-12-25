Los sistemas construidos como Sistemas Reactivos son más flexibles, con bajo acoplamiento y escalables. Esto hace que sean más fáciles de desarrollar y abiertos al cambio. Son significativamente más tolerantes a fallos y cuando fallan responden con elegancia y no con un desastre. Los Sistemas Reactivos son altamente responsivos, dando a los usuarios un feedback efectivo e interactivo.

Los sistemas reactivos se basan en cuatro ejes principales:

### Responsivos

El sistema responde lo más rápido posible dentro de lo razonable. La capacidad de respuesta es fundamental para la usabilidad y utilidad, pero más que eso, significa que los problemas pueden detectarse y resolverse con rapidez. Los sistemas responsivos se enfocan en tiempos de respuesta veloces y consistentes, estableciendo límites confiables para proveer una calidad de servicio uniforme. Este comportamiento coherente también simplifica el manejo de errores, da seguridad al usuario y fomenta mayor interacción.

### Resilientes

El sistema se mantiene responsivo frente a fallas. Esto aplica no solo para sistemas de alta disponibilidad o críticos, sino que cualquier sistema que no sea resiliente dejará de ser responsivo después de un fallo. La resiliencia se logra con replicación, contención, aislamiento y delegación. Las fallas se manejan dentro de cada componente, aislándolos entre sí, permitiendo que cualquier parte pueda fallar y recuperarse sin comprometer el sistema completo. La recuperación de cada componente se delega a otro (externo) y la alta disponibilidad se asegura con replicación cuando sea necesario. El cliente de un componente no tiene que lidiar con sus fallas.

### Elásticos

El sistema se mantiene responsivo bajo variaciones en la carga de trabajo. Los Sistemas Reactivos pueden reaccionar a cambios en la frecuencia de solicitudes aumentando o reduciendo los recursos para atenderlas. Esto implica diseños sin puntos de contención o cuellos de botella centralizados, permitiendo dividir o replicar componentes y distribuir las solicitudes entre ellos. Los Sistemas Reactivos soportan algoritmos de escalado predictivo al proveer mediciones de rendimiento en tiempo real. La elasticidad se logra de manera rentable usando plataformas de hardware y software genéricos.

### Orientados a Mensajes

Los Sistemas Reactivos confían en el intercambio asíncrono de mensajes para establecer fronteras entre componentes, asegurando bajo acoplamiento, aislamiento y transparencia de ubicación. Estas fronteras también posibilitan delegar fallas como mensajes. El uso explícito de mensajería permite gestionar la carga, elasticidad y control de flujo, mediante el modelado y monitoreo de las colas de mensajes en el sistema, y la aplicación de contrapresión cuando sea necesario. La mensajería transparente a la ubicación como medio de comunicación permite que el manejo de fallas use las mismas construcciones y semánticas a través de un clúster o dentro de un solo nodo. La comunicación no bloqueante permite a los receptores consumir recursos solo cuando están activos, reduciendo la sobrecarga del sistema.

<br>
<br>
<br>

**Obtenido de:**

[the-reactive-manifesto-2.0-es.pdf](https://github.com/ljmor/trabajo-consulta-bim02-PFR/files/13767099/the-reactive-manifesto-2.0-es.pdf)

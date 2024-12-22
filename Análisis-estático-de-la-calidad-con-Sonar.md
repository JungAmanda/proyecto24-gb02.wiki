SonarQube desarrolló la herramientas open-source de SonarCloud para poder realizar análisis estáticos de desarrollos software. En esta página se explicarán el proceso seguido para resolver la actividad, las incidencias resueltas y los motivos por los que se han elegido y las conclusiones extraídas de la actividad realizada.

# Preparación
Sin intención de redundar en las explicaciones ofrecidas por los propios profesores, solo se explicará brevemente el proceso seguido para poner todo en marcha.

1. Se realizó un _fork_ del proyecto en mi cuenta personal
2. Se vinculó el nuevo _fork_ del proyecto al proyecto de Jira conjunto
3. Se vinculó la cuenta de GitHub con SonarCloud siguiendo las diapositivas del temario en el campus virtual
4. Se creó una nueva _secret_ como se indicaba en la web de Sonar y se crearon los archivos indicados parala integración continua
5. Se realizó un _commit_ del proyecto con los cambios para que se realizase el análisis en Sonar

# Incidencias encontradas y resueltas

En mi caso, trabajaré con el componente de *contenidos* y, filtrando por el directorio vinculado a este, se habrían notificado 130 _issues_ de diferentes grados, como se muestra en la siguiente imagen:

![image](https://github.com/user-attachments/assets/03c84559-3d41-4ebe-8e52-c6a12f8d7572)

Como se puede observar, la inmensa mayoría se vinculan a incidencias de grado menor, es decir, con pocas probabilidades de impacto en la productividad. No hay incidencias bloqueantes, que serían especialmente graves, de grado medio, ni simplemente informativas. Por otro lado, tenemos 6 incidencias de gran importancia, vinculadas a la mantenibilidad del código, que han sido las elegidas para trabajar debido a su impacto.

En mi caso, me centraré, por tanto, en las incidencias de severidad alta vinculadas a la mantenibilidad del componente de *contenidos*, que son concretamente:

![image](https://github.com/user-attachments/assets/a3ed9ae6-232b-447f-bbaf-564b57a69edd)

![image](https://github.com/user-attachments/assets/08d69574-1768-4469-a627-03db0cc7f6e1)

![image](https://github.com/user-attachments/assets/3505b574-2b86-4878-b7de-a7d9e461cbee)

Una vez seleccionadas las incidencias a resolver, que se encontraban en estado _abierto_, es decir, marcadas por Sonar tras el análisis, se ha creado un nuevo Sprint en Jira específico para la actividad y se han listado las incidencias a resolver. El sprint ha quedado de la siguiente forma:

![image](https://github.com/user-attachments/assets/d60397bb-14c0-4926-909e-797306ac17e6)

Tras definir la iteración, se han pasado al estado de _confirmadas_ en Sonar para indicar que son válidas y centrar en ellas mi atención. En la web se indica que el concepto "confirmada" está en desuso, pero igualmente la he marcado como confirmada para seguir los conceptos de las diapositivas. Así, las incidencias ahora tienen la siguiente forma:

![image](https://github.com/user-attachments/assets/52630fce-b53b-4536-85e9-1d6773bdf5d0)

Una vez hecho esto, se ha pasado a su resolución en el código siguiendo el flujo de trabajo de Git usado hasta ahora, creadno un filtro en la extensión de Atlassian para VSCode para solo visualizar mis incidencias vinculadas a Sonar. Se ha creado la rama _develop_ y una rama para cada tarea con el identificador generado automáticamente por Jira, se ha resuelto la incidencia, se ha realizado un commit al repositorio usando este identificador como mensaje y se ha pasado a la siguiente. Una vez corregidas y habiendo incorporado los cambios a main, se han marcado como cerradas en Sonar para indicar que, tras el siguiente análisis, estas incidencias deberían estar resueltas. De nuevo, es un concepto marcado como en desuso, ya que indica que el análisis directamente reabrirá la incidencia si no se ha resuelto.

# Análisis del nuevo código

Tras resolver y marcar como cerradas las 6 incidencias seleccionadas, se realizó un _commit_ para ejecutar el análisis del proyecto. Esta confirmación no presenta tests que cubran el nuevo código, dando lugar a un gran empeoramiento debido a que interpreta que no hay una cobertura adecuada del nuevo código. Sin embargo, obviando este detalle, se puede observar una ligera mejora al haber resuelto las incidencias seleccionadas:

![image](https://github.com/user-attachments/assets/b2151806-dd3c-4641-b225-bb57841210ec)

Además, las incidencia ya no aparecen en la identificación de _issues_ y, de hecho, al no haber ya incidencias de grado mayor en el componente de contenidos, si intento filtrar por este directorio en ese grado de severidad, no aparece el microservicio entre las opciones.

![image](https://github.com/user-attachments/assets/e03ad312-2f24-4326-9ac7-7c766e6beaca)

![image](https://github.com/user-attachments/assets/ac76bd9c-270c-42ce-8651-6c99299b375a)

# Conclusiones

Se puede concluir que se ha logrado utilizar la herramienta de Sonar adecuadamente y de manera efectiva, solucionando incidencias identificadas por el análisis estático y pudiendo observar cambios en el resumen del análisis, habiendo una ligera mejora, ya que el reducido número no tiene un efecto sustancial en el análisis.
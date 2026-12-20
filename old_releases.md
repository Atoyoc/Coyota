![](assets/images/toyota_logo_200px.png) ![](assets/images/coyota_200px.png)

---

## Histórico de Versiones de Coyota

![Version](https://img.shields.io/badge/Versión%20Actual-1.9.0-cc5a5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada la posibilidad de indicar los kms a los que se ha realizado un repostaje. La aplicación es capaz de inferir el valor, si indicamos la fecha, hoyra y la ubicación de la gasolinera adecuadamente con los datos GPS. No es necesario indicar los datos exactos de GPS, pues la aplicación tratará de encontrar su posicionamiento cercano, y contabilizar los kms realizados. Si el dato no es correcto o la aplicación no fuera capaz de inferirlo, el usuario podrá indicar manualmente ese valor.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Dentro de la sección Estadísticas, se ha agregado una nueva gráfica llamada Kilometraje del vehículo, que permite mostrar la fecha, los kms entre repostajes, y los km totales realizados en ese punto.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada en Estadísticas una nueva gráfica Kilometraje mensual, para estudiar el kilometraje realizado al mes, para estudua.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada en Estadísticas una nueva gráfica Kilometraje del vehículo, para estudiar el kilometraje realizado en los repostajes, que nos permita analizar consumos.
- ![](https://img.shields.io/badge/Mejora-29568a) **Información** - Dentro de la sección Personalización, en el detalle del Seguro, se ha cambiado Evento especial por Recordatorio para evitar confusiones.
- ![](https://img.shields.io/badge/Mejora-29568a) **Mantenimientos** - Ahora no sólo se muestra el número de avisos que el coche da, sino que si tiene alguno, al hacer clic en el número de avisos, se abre una ventana emergente indicando el detalle de los mismos.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - Mejoradas las graficas que ya existían en Estadísticas para mostrar más datos al acercar el puntero del ratón sobre un valor determinado que aparece en la gráfica.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Mis Vehículos** - Cuando se cumple el mantenimiento del coche, Mantenimientos mostraba la información del próximo mantenimiento correctamente, pero la pantalla principal Mis Vehículos no. Había que cerrar la aplicación y volverla a abrir para que Mis Vehículos mostrara correctamente esa información. Se ha solventado el problema de refresco de la información para que no sea necesario cerrar y abrir la aplicación.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Sincronizar** - LA API de Toyota ha vuelto a cambiar. Internamente usa ahora la versión 2.26.1, y requiere un nuevo valor de cabecera. Sin estos valores cambiados, la aplicación devolvía desde el 16 de diciembre, un error 403 no autorizando la petición. Se ha subsanado y probado par alinear con los requisitos de la API de Toyota.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Sincronizar** - Cuando se intentaba sincronizar el último día de mes, aparecía un error, porque intentaba sincronizar con el primer día del mes siguiente, y la API de Toyota impide que el mes del que se pide los datos, sea el siguiente del actual. Ahora, cada vez que se pide sincronizar y el día es el último del mes, no pide el primer día del mes siguiente para evitar ese error de la API de Toyota.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Viajes** - Cuando teniendo un viaje seleccionado dentro de una selección de viajes, se hace clic sobre Similares para buscar viajes similares, se buscaban viajes similares dentro de la selección previa realizada, cuando lo ideal es que lo haga en toda la base de datos de viajes para encontrar esos viajes similares.

---

![Version](https://img.shields.io/badge/Versión-1.8.0-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) **Dashboard** - Se ha creado una sección nueva llamada **Análisis de mi conducción**, para analizar la conducción del conductor con un vehículo. La pantalla **Dashboard** no sufre alteración, pero la nueva sección profundiza sobre los datos del _Panel_ o _Dashboard_, para mostrar información más precisa, detallada, y fácilmente visible con el fin de ayudar a interpretar dónde se debe o puede mejorar
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Análisis de mi conducción** - Se ha creado una sección _Mapa de comportamientos de conducción_ para mostrar un mapa de calor de los comportamientos a mejorar, los comportamientos positivos, o ambos comportamientos
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Análisis de mi conducción** - Dentro de la sección _Mapa de comportamientos de conducción_, haciendo zoom en el mapa y seleccionando una zona concreta que tiene comportamientos de conducción, mostrará un listado de viajes relacionados con ese punto del mapa en los que hay datos que pueden ser analizados con el propósito de ser más metódico cuando se circule por esa zona. Cabe destacar que no aparecerán eventos de un viaje individual, sino eventos en diferentes viajes que se han repetido en una zona del mapa aproximada
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Análisis de mi conducción** - Se ha creado una sección _Consumo, distancia y EV por mes_ para analizar por año seleccionado, en una vista rápida de cuadro de mando, el consumo medio l/100km, el % de conducción en EV, y la cantidad de kms realizados
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Análisis de mi conducción** - Se ha creado una sección _Repostajes por mes_ para analizar por año seleccionado, en una vista rápida de cuadro de mando, el gasto en €, la cantidad de litros repostados por mes, y el precio medio de la gasolina dentro de ese mes
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Notas** - Se ha completado el desarrollo completo de la búsqueda de información dentro de los documentos que forman parte de _Notas_
- ![](https://img.shields.io/badge/Mejora-29568a) **Mapas** - El botón _Vista general_ que había en los mapas de _Repostajes_ y _Precios de carburantes_, y ahora el que aparece con la misma funcionalidad en <em>Análisis de mi conducción</em>, han sido renombrados de _Vista general_ a _Resituar mapa_
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Notas** - El buscador dentro de **Notas** no estaba funcionando porque la funcionalidad no estaba terminada aún. El mayor error estuvo en que con la urgencia de la publicación de la anterior versión de la aplicación, se dejó visible esa acción, que estaba pendiente de ser cerrada y probada, algo que ya ha podido ser completada en esta versión

---

![Version](https://img.shields.io/badge/Versión-1.7.1-ccaa5a)

- ![](https://img.shields.io/badge/Toyota-b14dca) En octubre 2026, Toyota ha cambiado la forma de obtener los datos GPS de un viaje. Se ha actualizado la forma en la que se obtenía esa información en la **API de Toyota**
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Información** - Dentro del apartado **Personalización** hay dos nuevos campos, uno para indicar la _Fecha de pago_, y otro para indicar la fecha de la _Recogida del concesionario_
- ![](https://img.shields.io/badge/Nuevo-22c55e) <strong>Notas</strong> - Agregada una nueva sección para agregar en formato **Markdown**, anotaciones, documentación o cualquier otra información que consideremos útil y que no queramos perder, y que en los campos de notas y observación de **Coyota** no tengan sentido.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - Dentro de **Precios de Carburantes**, se puede ordenar el listado tanto por _Precio_, como por _Nombre_. La ordenación por nombre se realiza por _Empresa_ y _Dirección_.
- ![](https://img.shields.io/badge/Mejora-29568a) **Viajes** - Se ha unificado el cálculo de medias e información general con **My Toyota**. En **My Toyota** se produce un redondeo a la cifra más cercana, y en **Coyota** se truncaba. Para evitar posibles malos entendidos entre lo que se muestra en la aplicación oficial y **Coyota**, se ha decidido unificar este criterio. No obstante, hay momentos en los que parece que la aplicación oficial, además de redondear, trunca algunos datos.
- ![](https://img.shields.io/badge/Mejora-29568a) **Viajes** - Cuando se intentan encontrar viajes _Similares_, por defecto, la opción _Incluir Viajes de Vuelta_ aparecerá activada.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Repostajes** - Si en **Precios de carburantes** el usuario había filtrado algún dato y luego pulsaba en _Actualizar precios_, los filtros después de actualizar se perdían. Ahora si los filtros no han cambiado, los mantiene.

---

![Version](https://img.shields.io/badge/Versión-v1.6.0-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) **Información** - Agregado en _Concesionario_ los campos para agregar el nombre del comercial que nos atendió y su email.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Información** - Agregado en _Personalización_ el campo para agregar el precio aproximado que pagamos por el vehículo.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Información** - Agregado en _Personalización_ el campo para agregar la marca, el tipo de neumático, la designación comercial del mismo, y su identificador, así como una caja de anotaciones para indicar otro tipo de neumático compatible, etc.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Mantenimientos** - Agregado un nuevo campo para añadir comentarios a realizar en la próxima revisión del vehículo, y que no queremos olvidar.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregado en _Estadísticas_ una nueva opción en la lista desplegable para consultar el Gasto mensual realizado en los repostajes, incluyendo el número de repostajes y los litros total repostados durante los meses.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Viajes** - Agregada la funcionalidad de poder ver los viajes _Similares_ a un viaje seleccionado, pudiendo incluir en ellos los que cambian el origen por el destino para meter viajes de ida y vuelta.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Viajes** - Dentro de la funcionalidad de poder ver los viajes _Similares_, es posible ampliar o reducir un rango de metros en origen y destino, que por defecto es de 400 metros (casi medio kilómetro).
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Viajes** - Cuando se buscan viajes _Similares_, es posible agregar, modificar o eliminar tags en bloque a todos los viajes seleccionados.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Viajes** - Se ha agregado una lista desplegable para filtrar los viajes según una etiqueta, de forma que pueden filtrar los viajes de alguna de las etiquetas indicadas (sobre todo si es más de una), los viajes que contienen las etiquetas indicadas mostrando también los viajes con más etiquetas de las indicadas, y los viajes que estrictamente tengan las etiquetas indicadas. De esta manera, se podrán filtrar los viajes con mayor granularidad.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Viajes** - Los filtros pueden ser ahora expandidos o contraídos si queremos, para ganar espacio en la visualización de la información mostrada para un viaje.
- ![](https://img.shields.io/badge/Mejora-29568a) **Información** - Se han renombrado los hitos principales dentro del Seguimiento de Fabricación para ser acordes a la información que envía Toyota al comprador y evitar malos entendidos.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - El botón _Gasolineras_ se llama ahora _Mis Gasolineras_, que indica de forma uniquívoca el significado real de la acción detrás de ese botón.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - El botón _Precios de carburantes_ ha sido rediseñado añadiendo un icono y cambiando su color de fondo y texto para hacerlo ligeramente destacable como funcionalidad especial de la aplicación.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - El botón _Actualizar precios_ ha sido rediseñado siguiendo la misma línea de diseño del botón Precios de carburantes para destacarlo dentro de la ventana en la que aparece.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - El botón _Ofertas_ ha sido rediseñado siguiendo la misma línea de diseño del botón _Actualizar precios_ y ha sido reemplazado después del botón _Vista general_.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - El botón _Volver a Repostajes_ ha sido rediseñado para destacarlo ligeramente sobre el resto de botones.
- ![](https://img.shields.io/badge/Mejora-29568a) **Viajes** - Cuando se cambia la selección de viajes según un filtro, la parte en la que se muestra el detalle del viaje queda en blanco para evitar confusiones.
- ![](https://img.shields.io/badge/Mejora-29568a) **Viajes** - Mejoras generales en la gestión de tags o etiquetas, y visualización de las mismas.
- ![](https://img.shields.io/badge/Mejora-29568a) **Viajes** - Al crear una etiqueta o tag, el usuario verá un mensaje de creación correcta, y en el caso de que ya exista, un mensaje informando de esa situación.

---

![Version](https://img.shields.io/badge/Versión-v1.5.0-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) **Viajes** - Agregada la funcionalidad de _Exportar_ tanto una _Ruta_ como una _Ruta con Detalle_. La exportación será en fichero .json, que podrá ser cargada con un visor que estará disponible en la página web de **Coyota**, para visualizar el contenido de forma local en un ordenador, tableta, etc. que soporte el formato HTML del visor (requiere conexión a Internet para una experiencia completa). [coyota-visor.html](https://github.com/Atoyoc/Coyota/releases/download/v1.5.0/coyota-visor.html)
- ![](https://img.shields.io/badge/Mejora-29568a) **Precios de carburantes** - La opción _Estadísticas_ que está dentro de **Repostajes**, también aparece ahora dentro de _Precios de carburantes_.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Viajes** - Al elegír el filtro _Entre fechas..._ y seleccionar un rango de fechas, el filtro no actuaba, y sólo lo hacía al salir de esa parte de la aplicación y volver a entrar refrescando la acción.

---

![Version](https://img.shields.io/badge/Versión-v1.4.0-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada la posibilidad de agregar un descuento en un repostaje. Cuando se paga un repostaje, a veces es posible que se aplique un vale o descuento que nos permita pagar una parte del gasto de repostar, e incluso el repostaje completo. Con esta opción añadida, es posible indicar la parte que ha quedado cubierta en € (euros). Esto sirve para contabilizar las cantidades cubiertas indirectamente en el resumen de _Estadísticas Globales_.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada una nueva opción llamada **Precios de carburantes**.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Precios de carburantes** - Agregada una nueva funcionalidad para buscar el precio actual de los diferentes combustibles en toda España. Los datos son actualizados por **datos.gob.es** promovida por el _Ministerio para la Transformación Digital y de la Función Pública_. **Coyota** permitirá conectarnos a esa fuente de datos para recoger y actualizar los datos para una consulta directa dentro de la aplicación. La actualización se realiza bajo demanda, así que el usuario debe pulsar el botón de actualización para actualizar este contenido.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Precios de carburantes** - El usuario podrá filtrar los datos de carburantes por _Empresa_, _Provincia_, _Municipio_, _Localidad_ o _búsqueda del combustible más barato_.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Precios de carburantes** - Al hacer clic en una gasolinera del mapa, aparecerá una ventana con detalles de esa gasolinera, incluyendo la _Empresa_, _Dirección_, _Precios de la gasolinera_, _Horario_ y _Fecha y hora de la última actualización de los datos_. Desde esta información emergente, se podrá _crear una gasolinera_ en la aplicación para mayor productividad.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Precios de carburantes** - Dentro de esta sección podremos acceder a las diferentes **Ofertas** que existen de acuerdo a la información obtenido en **datos.gob.es**. Esta información se puede actualizar bajo demanda pulsando el botón _Actualizar ofertas_, y filtrar las ofertas para encontrar la que mejor nos interese.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Ofertas** - En esta sección, se podrá filtrar y buscar las ofertas vigentes existentes de acuerdo a la información devuelta en **datos.gob.es**.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Configuración** - Por defecto, aparecerá habilitada una lista de carburantes (_Gasolina 95 y Gasolina 98_). El usuario podrá indicar en **Configuración** qué carburantes quiere que aparezcan a la hora de buscar los precios de carburantes en las gasolineras de toda España.

--- 

![Version](https://img.shields.io/badge/Versión-v1.3.0-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) Desde esta versión, cuando exista una versión actualizada de **Coyota**, la aplicación avisará de ello al usuario.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Configuración**, ahora es posible exportar e importar los datos de **Información** correspondientes a _Concesionario_, _Aseguradora_ y _Seguimiento de fabricación del vehículo_.
- ![](https://img.shields.io/badge/Mejora-29568a) Al exportar datos desde **Configuración**, el fichero a exportar por defecto incluye el VIN del vehículo para relacionarlo rápidamente con el vehículo correcto en el caso de tener más de un vehículo vinculado a una cuenta.
- ![](https://img.shields.io/badge/Mejora-29568a) Dentro de la aplicación se han realizado pequeñas mejoras en algunos botones dentro de **Configuración**.
- ![](https://img.shields.io/badge/Mejora-29568a) En la sección **Información** se dispone la información de mejor forma para prestar la mejor experiencia de usuario.

---

![Version](https://img.shields.io/badge/Versión-v1.2.0-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Configuración**, ahora es posible exportar e importar los repostajes de Coyota, pero también es posible importar los repostajes de la aplicación **Sprintmonitor**.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Información**, en el apartado **Personalización**, se puede ahora indicar el _Seguimiento de Fabricación_. Cada vez que un usuario adquiere un vehículo **Toyota**, entra dentro de un proceso que normalmente tarda varios meses, desde que se realiza el pedido, hasta que el vehículo llega al concesionario para ser entregado.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Información**, en el apartado **Personalización**, se puede indicar _Notas o comentarios adicionales sobre el vehículo_.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Información**, en el apartado **Personalización**, se pueden indicar los datos del **Seguro** o **Aseguradora**.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Información**, se ha creado un nuevo apartado llamado **Concesionario**, que se utiliza para agregar información adicional del concesionario en el que se adquirió el vehículo para tenerla a mano.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Repostajes**, _Precios ha cambiado a Estadísticas_.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Repostajes**, **Estadísticas**, ahora se puede sacar la gráfica de evolución de precios el litro como se hacía antes, pero también de litros repostados, y de gasto total en repostajes. Para ello, habrá una lista desplegable que nos facilite la estadística a seleccionar, siendo la de evolución de precios el litro la que aparece por defecto. También es posible seleccionar entre diferentes franjas de meses y años para filtrar los datos.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Viajes**, se ha agregado la posibilidad de filtras viajes por kilómetros realizados, ya sea superior o inferior a una distancia, o bien entre un rango de kilómetros. La aplicación de filtros es global, por lo que el filtrado de Viajes se puede hacer por _Últimos Viajes (o todos), Ditancia en Km, y/o Tags_.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Viajes**, **Estadísticas** ha cambiado a **Estadísticas Globales**, y se ha creado una nueva opción de **Estadísticas de Viajes Seleccionados** que a partir de los filtros aplicados, muestra estadísticas de uso para aprender sobre los hábitos en la conducción.
- ![](https://img.shields.io/badge/Mejora-29568a) Dentro de la ventana principal, en **Mis Vehículos**, los rangos de colores del próximo mantenimiento y reparación pendiente, han sido modificados para hacerlos más acordes a los tiempos reales y anticiparse aún más a cómo estaba configurado.
- ![](https://img.shields.io/badge/Mejora-29568a) Dentro de la sección **Información**, el _País de residencia y el Idioma_ aparecen ahora con la bandera que le corresponde si hay conexión a Internet.
- ![](https://img.shields.io/badge/Mejora-29568a) Dentro de la sección **Información**, en el apartado **Cuenta de Usuario**, se ha mejorado la disposición de los campos que aparecían ahí provenientes de **Toyota**.

---

![Version](https://img.shields.io/badge/Versión-v1.0.0.260725-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) Se han añadido a los viajes, los **Comportamientos a la Conducción** del conductor en un trayecto concreto. Dentro del detalle de un viaje, se indica si hay comportamientos a la conducción o no, y cuántos. Y dentro del mapa, se podrá visualizar estos comportamientos y saber cuándo ocurrieron.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Se han añadido a los viajes, la posibilidad de mostrar parte de la ruta en **EV** y en **Combustión** de acuerdo a los datos devueltos por Toyota en cada punto registrado de la ruta.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Al pulsar el botón **Cerrar sesión**, el usuario debe confirmar si realmente quiere cerrar la sesión, para evitar que se haga accidentalmente.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de la sección **Mantenimientos**, y concretamente en el apartado *Historial de Servicio*, aparece ahora una lista desplegable de *Categorías* para que el usuario filtre los datos por todas las categorías (valor por defecto) o por una categoría concreta.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Ahora, cuando el usuario sitúa el puntero del ratón sobre el *VIN* que aparece a la derecha de la ventana en la barra superior de opciones, aparece la imagen del coche y la matrícula para identificar el vehículo activo.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Los botones de *sincronización* de **Mis Vehiculos** y **Viajes** han sido sustituidos por el botón **Sincronizar** de la barra de opciones.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Cuando el usuario accede sobre la sección **Mantenimientos** por primera vez, y el usuario no ha creado aún ningún taller, todos los talleres diferentes que aparezcan en el *Historial de Servicio*, se generarán automáticamente de forma básica.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Cuando el usuario accede sobre la sección **Mantenimientos** por primera vez, la aplicación generará una serie de valores por defecto para *Tipos*, *Tareas* y *Acciones*.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Se ha creado una nueva sección llamada <srtong>Configuración</srtong>.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de **Configuración** se podrá indicar la ruta en la que queremos que esté la base de datosde la aplicación.
- ![](https://img.shields.io/badge/Nuevo-22c55e) Dentro de **Configuración** se podrá ejecutar una *Sincronización Completa* nuevamente, para que la aplicación actualice y descargue los viajes nuevamente.
- ![](https://img.shields.io/badge/Mejora-29568a) Las ventanas emergentes de la aplicación se pueden cerrar ahora no sólo con el botón *Cerrar*, sino también haciendo clic fuera de su área.
- ![](https://img.shields.io/badge/Mejora-29568a) Dentro de la sección **Mis Vehículos**, aparece el listado de vehículos asociados a la cuenta de usuario. Cuando un vehículo está seleccionado, el puntero del ratón es el estándar, y cuando uno de los vehículos del listado no está seleccionado, el puntero cambia para que el usuario sepa también que no está activo o seleccionado.
- ![](https://img.shields.io/badge/Mejora-29568a) En la sección **Información**, *Etiqueta* se muestra ahora como *Etiqueta Medioambiental*.
- ![](https://img.shields.io/badge/Mejora-29568a) Si los litros consumidos en una distancia eran 0 litros porque sólo se ha circulado en eléctrico, ese dato no aparecía. Ahora aparece aunque su valor sea 0 litros.
- ![](https://img.shields.io/badge/Mejora-29568a) Dentro de la sección **Mantenimientos**, todos los registros de *Talleres*, *Tipos*, *Tareas* y *Addiones*, aparecen ahora ordenados albabéticamente.
- ![](https://img.shields.io/badge/Mejora-29568a) Mejoras visuales en la selección de un viaje de su listado, y de un viaje seleccionado.
- ![](https://img.shields.io/badge/Mejora-29568a) Mejoras visuales en las pantallas de *Tipos*, *Tareas* y *Acciones*.
- ![](https://img.shields.io/badge/Mejora-29568a) La aplicación ahora, aparece maximizada por defecto.
- ![](https://img.shields.io/badge/Issue-fcd34d) A la hora de crear un **Nuevo repostaje** o editar uno existente, el *Tipo de Combustible* aparece ahora ordenado alfabéticamente.
- ![](https://img.shields.io/badge/Bug-cc5a5a) Arreglado un `bug` por el cuál cuando se editaba un repostaje existente, el título era erróneamente **Nuevo repostaje** en lugar de **Editar repostaje**.

---

![Version](https://img.shields.io/badge/Versión-v0.7.1%20Julio%202026-ccaa5a)

- ![](https://img.shields.io/badge/General-c8ccc4) *Publicada una versión de prueba para usuarios Linux para comprobar el correcto funcionamiento de la aplicación.*
- ![](https://img.shields.io/badge/Nuevo-22c55e) Añadido soporte para crear el paquete de instalación para **Linux (Ubuntu/Debian)**.

---

![Version](https://img.shields.io/badge/Versión-v0.7.0%20Julio%202026-ccaa5a)

- ![](https://img.shields.io/badge/General-c8ccc4) *Publicada una versión de prueba para usuarios acotados/testers para comprobar el correcto funcionamiento de la aplicación.*
- ![](https://img.shields.io/badge/Mejora-29568a) _Coyota Vehicle Manager_ se llama ahora **Coyota**.

---

![Version](https://img.shields.io/badge/Versión-v0.6.1%20Julio%202026-ccaa5a)

- ![](https://img.shields.io/badge/General-c8ccc4) Pruebas realizadas sobre **Windows 11**, **macOS Catalina Intel**, y **macOS Tahoe ARM (Apple Silicon) M2** para confirma el correcto funcionamiento de las funcionalidades, y la presentación
- ![](https://img.shields.io/badge/General-c8ccc4) En **macOS ARM (Apple Silicon)** requiere pequeños ajustes en _CSS_, en concreto en la imagen del vehículo en la sección **Mis Vehículos** que distorsionaba la imagen. Después del cambio, esta ventana se presenta correctamente en **Windows 11** y en **macOS ARM (Apple Silicon)**
- ![](https://img.shields.io/badge/General-c8ccc4) En **macOS Catalina**, **WKWebView** es muy antiguo y obsoleto, y afecta en la presentación _CSS_. El coste de implementar personalizaciones sobre _Intel_ requiere reescribir y personalizar gran parte de la aplicación. Por esta razón, se descarta la distribución de **Coyota** en **macOS Intel**

---

![Version](https://img.shields.io/badge/Versión-v0.6.0%20Julio%202026-ccaa5a)

- ![](https://img.shields.io/badge/General-c8ccc4) **`Finalización de la versión Beta tras comprobar su estabilización`**
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada en la sección **Dashboard**, la dirección de última ubicación
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada en la sección **Dashboard**, la posibilidad de comparar el rendimiento, aceleración y frenada en las agrupaciones mensuales
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada en la sección **Viajes**, la posibilidad de buscar _viajes en el último mes_
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada en la sección **Viajes**, la *Velocidad media* dentro de la lista de *viajes*
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregado en la sección **Viajes**, el origen y destino automático a partir la longitud y latitud de ellos, tanto en el listado de *viajes* como en el detalle de un viaje seleccionado
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregados tooltips en cada elemento del listado de **Viajes**
- ![](https://img.shields.io/badge/Nuevo-22c55e) Añadida alerta al usuario cuando el mantenimiento esté próximo
- ![](https://img.shields.io/badge/Mejora-29568a) Mejoras en el filtrado de datos del **Dashboard** para hacerlo más adecuado al diseño de la aplicación
- ![](https://img.shields.io/badge/Mejora-29568a) Siguiendo la coherencia del resto de funcionalidades dentro de la aplicación, **Estadísticas** está ahora en **Viajes** en lugar de en **Repostajes**

---

![Version](https://img.shields.io/badge/Versión-v0.5.0%20Julio%202026-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) Añadido el **apartado de luces** en las alertas del vehículo
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada la gestión de tags múltiples, búsqueda por tags y por texto dentro de los viajes
- ![](https://img.shields.io/badge/Mejora-29568a) Cambio y unificación de algunos iconos en todas las ventanas de la aplicación
- ![](https://img.shields.io/badge/Mejora-29568a) Mejoras de diseño en la sección **Información**, y concretamente en **Personalización**
- ![](https://img.shields.io/badge/Mejora-29568a) Rediseño de la sección **Mantenimientos** para unificar criterios
- ![](https://img.shields.io/badge/Mejora-29568a) Rediseño de la sección **Operaciones** de acuerdo a los cambios de la API de Toyota
- ![](https://img.shields.io/badge/Bug-cc5a5a) Actualización de algunas llamadas de la **API de Toyota**, que ha cambiado sin previo aviso e impactaba a la aplicación, dejándola de funcionar en algunas de sus secciones
- ![](https://img.shields.io/badge/Bug-cc5a5a) Resuelto un bug en **Repostajes**. Cuando se editaba un repostaje, la fecha y hora cambiaba a UTC

---

![Version](https://img.shields.io/badge/Versión-v0.4.0%20Junio%202026-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada la sección de **Mantenimiento** y gestión de operaciones en taller con el coche
- ![](https://img.shields.io/badge/Nuevo-22c55e) Creación de la sección **Información**
- ![](https://img.shields.io/badge/Mejora-29568a) Rediseño de la pantalla principal (**Mis Vehículos**)
- ![](https://img.shields.io/badge/Mejora-29568a) Recolocación del **Dashboard** en la aplicación
- ![](https://img.shields.io/badge/Bug-cc5a5a) Resolución de un bug que implicaba que la aplicación no refrescara automáticamente el token de usuario, cuando estando la aplicación abierta, el token caducaba

---

![Version](https://img.shields.io/badge/Versión-v0.3.0%20Mayo%202026-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregado en la sección **Repostajes** el apartado de **Estadísticas**
- ![](https://img.shields.io/badge/Mejora-29568a) Consolidación final de los bloques principales de la aplicación
- ![](https://img.shields.io/badge/Mejora-29568a) Dentro de la sección **Repostajes**, mejoras en la gráfica de **Precios de la gasolina**
- ![](https://img.shields.io/badge/Mejora-29568a) Estabilización y pequeños reajustes de iconos y de UX
- ![](https://img.shields.io/badge/Mejora-29568a) Mejoras en **Viajes**. Agregado color de fondo y de letra para las **Categorías** de los viajes
- ![](https://img.shields.io/badge/Mejora-29568a) Unificación de **Notificaciones** dentro del **Dashboard**

---

![Version](https://img.shields.io/badge/Versión-v0.2.0%20Abril%202026-ccaa5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada la posibilidad de categorizar los viajes
- ![](https://img.shields.io/badge/Nuevo-22c55e) Agregada **Velocidad Constante** en los **Viajes** y **Dashboard**
- ![](https://img.shields.io/badge/Nuevo-22c55e) Ahora se tendrá que crear una gasolinera antes de agregar un consumo, para que cuando el usuario quiera agregar un consumo, tenga que seleccionar una gasolinera existente obligatoriamente
- ![](https://img.shields.io/badge/Nuevo-22c55e) En la pantalla inicial, aparecen ahora además de los km del vehículo, los km y % de combustible restante también
- ![](https://img.shields.io/badge/Mejora-29568a) Mejoras para la estabilización de la aplicación
- ![](https://img.shields.io/badge/Mejora-29568a) Reaplicación de colores para valores por debajo del valor óptimo en **Aceleración**, **Frenada** y **Velocidad constante**

---

![Version](https://img.shields.io/badge/Versión-v0.1.0%20Marzo%202026-ccaa5a)

- ![](https://img.shields.io/badge/General-c8ccc4) Primera versión funcional Beta de **Coyota Vehicle Manager**
- ![](https://img.shields.io/badge/Nuevo-22c55e) Autenticación con cuenta **My Toyota** (_OAuth/ForgeRock de varios pasos_) [autenticación → autorización → obtención del token de usuario]
- ![](https://img.shields.io/badge/Nuevo-22c55e) Creada la sección **Dashboard** con estado del vehículo, ubicación y rendimiento mensual
- ![](https://img.shields.io/badge/Nuevo-22c55e) Gestión de repostajes con mapa de ubicaciones
- ![](https://img.shields.io/badge/Nuevo-22c55e) Información del vehículo: matrícula, etiqueta medioambiental, aseguradora
- ![](https://img.shields.io/badge/Nuevo-22c55e) Listado y sincronización de viajes con mapas de ruta
- ![](https://img.shields.io/badge/Nuevo-22c55e) _Splash screen_ con logo personalizado

---

![Version](https://img.shields.io/badge/Versión-v0.0.1%20Febrero%202026-ccaa5a)

- ![](https://img.shields.io/badge/General-c8ccc4) Primera versión _alpha_ de **Coyota Vehicle Manager**
- ![](https://img.shields.io/badge/Nuevo-22c55e) Creación de estructura general y secciones
- ![](https://img.shields.io/badge/Nuevo-22c55e) Conexiones a la **API de Toyota**
- ![](https://img.shields.io/badge/Nuevo-22c55e) Gestión de **Login y Token**

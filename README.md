[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1C721AABH)

![](assets/images/toyota_logo_200px.png) ![](assets/images/coyota_200px.png)

![Rust](https://img.shields.io/badge/Rust-backend-b7410e?logo=rust&amp;logoColor=white) ![Tauri v2](https://img.shields.io/badge/Tauri-v2-24C8B8?logo=tauri&amp;logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-local%20only-0f80cc?logo=sqlite&amp;logoColor=white)

![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-0071e3?logo=apple&amp;logoColor=white) ![Windows](https://img.shields.io/badge/Windows-64%20bits-2d8cff?logo=windows&amp;logoColor=white) ![Linux](https://img.shields.io/badge/Linux-64%20bits-fcc624?logo=linux&amp;logoColor=white)

---

[![Version](https://img.shields.io/badge/Descarga%20la%20versión%20Actual-1.9.0-cc5a5a)](https://github.com/Atoyoc/Coyota/releases/tag/v1.9.0) [![](https://img.shields.io/badge/Notas%20de%20la%20Versión-add16a)](#release_notes) [![](https://img.shields.io/badge/Manual%20de%20Usuario-6a80d1)](help/README.md)

> [!TIP]
> Cuando usas **Coyota**, lo habitual es que sincronices manualmente los **Viajes** dentro de dicha sección, pero si echas en falta alguno, puedes forzar dicha sincronización acudiendo a la **Configuración**, y allí, situarte en el  apartado **Sincronización** para dentro de este apartado, pulsar el botón **Sinzronización completa**.
>
> **Coyota** buscará los viajes no descargados o que estén incompletos, y forzará la actualización de la información correctamente.

![](assets/images/coyota_app_01.png)
---

> [!IMPORTANT]
> **Aviso importante**
> `Aviso legal y exención de reponsabilidad`:
> 
> **Coyota Vehicle Manager** (aka **Coyota**) es una aplicación no oficial e independiente, sin ninguna afiliación, patrocinio, ni respaldo de Toyota Motor Corporation ni de ninguna de sus filiales.
> 
> El uso de Coyota implica la aceptación de que el autor no se hace responsable de ningún daño directo o indirecto, pérdida de datos, mal funcionamiento del vehículo, ni de cualquier otra consecuencia derivada del uso o mal uso de la misma.
> 
> El desarrollador de Coyota, queda exento de cualquier problema directo o indirecto derivado de su uso. La ejecución y uso de la aplicación, se realiza bajo la entera comprensión de los riestos -si los hubiera-, y la asunción de los mismos por parte del usuario.
> 
> Los datos del vehículo mostrados en Coyota, se obtienen directamente desde los servidores de Toyota mediante las credenciales personales que el usuario introduce, las cuales se almacenan de forma segura en el Keychain del sistema operativo.
> 
> Los datos que el usuario introduce, credenciales y cualquier otro que Coyota pudiera usar o gestionar, nunca se transmiten a terceros ni se usan para fines estadísticos, publicitarios o de cualquier otra índole. Toda la información recogida, por la aplicación, permanece almacenada localmente en el ordenador del usuario, y éste (el usuario) es el responsable de salvaguardar y gestionar dicha información de forma segura.
> 
> Coyota utiliza una API de la propia Toyota (`Toyota EU MyToyota ctpa-oneapi API`), y ésta queda fuera del alcance del desarrollador, por lo que en el caso de que ésta cambiara o Toyota dejara de dar el servicio, podría hacer que Coyota dejara de funcionar.
> 
> Al usar Coyota, el usuario de la misma admite que el autor de la aplicación, no posee obligación de ningún tipo de mejorar, actualizar, modificar o mantener Coyota a lo largo del tiempo, y no se le puede exigir responsabilidad alguna por su uso, matenimiento, soporte, pérdida de datos o cualquier otra circunstancia que ocasionara un perjuicio para el usuario.


## ¿Qué es Coyota Vehicle Manager?
> [!TIP]
> Es una aplicación multiplataforma para `Windows`, `Linux` y `macOS` (procesadores Apple Silicon únicamente), `en español`, y que permite gestionar tus vehículos Toyota y Lexus, y **pensada inicialmente para el mercado Europeo de España**.
>
> Coyota no usa ningún paquete de terceros ni intermediarios de ningún tipo para conectarse a la _API de Toyota_ ni gestionar su conectividad. Todo en Coyota está desarrollado desde cero con conexiones directas con Toyota.

> [!NOTE]
> Inicialmente el proyecto nació para dar soporte para `macOS Intel` también, pero la incompatibilidad de algunas funcionalidades a la hora de presentarlas en pantalla, hacía inviable esta vía, por lo que en la v0.6.1 se decidió eliminar esa posibilidad y sólo está disponible para **Windows**, **Linux** y **macOS Apple Silicon**.

Accede al [![](https://img.shields.io/badge/Manual%20de%20Usuario-6a80d1)](help/README.md) para conocer más sobre la aplicación y las diferentes secciones que encontraremos.

## <a name="release_notes"></a>`Notas de Releases`
[![](https://img.shields.io/badge/Notas%20de%20versiones%20anteriores-799e59)](old_releases.md)

---

![Version](https://img.shields.io/badge/Versión%20Actual-1.9.0-cc5a5a)

- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada la posibilidad de indicar los kms a los que se ha realizado un repostaje. La aplicación es capaz de inferir el valor, si indicamos la fecha, hora y la ubicación de la gasolinera adecuadamente con los datos GPS. No es necesario indicar los datos exactos de GPS, pues la aplicación tratará de encontrar su posicionamiento cercano, y contabilizar los kms realizados. Si el dato no es correcto o la aplicación no fuera capaz de inferirlo, el usuario podrá indicar manualmente ese valor.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Dentro de la sección Estadísticas, se ha agregado una nueva gráfica llamada Kilometraje del vehículo, que permite mostrar la fecha, los kms entre repostajes, y los km totales realizados en ese punto.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada en Estadísticas una nueva gráfica Kilometraje mensual, para estudiar el kilometraje realizado al mes, para estudiar esa información.
- ![](https://img.shields.io/badge/Nuevo-22c55e) **Repostajes** - Agregada en Estadísticas una nueva gráfica Kilometraje del vehículo, para estudiar el kilometraje realizado en los repostajes, que nos permita analizar consumos.
- ![](https://img.shields.io/badge/Mejora-29568a) **Información** - Dentro de la sección Personalización, en el detalle del Seguro, se ha cambiado Evento especial por Recordatorio para evitar confusiones.
- ![](https://img.shields.io/badge/Mejora-29568a) **Mantenimientos** - Ahora no sólo se muestra el número de avisos que el coche da, sino que si tiene alguno, al hacer clic en el número de avisos, se abre una ventana emergente indicando el detalle de los mismos.
- ![](https://img.shields.io/badge/Mejora-29568a) **Repostajes** - Mejoradas las graficas que ya existían en Estadísticas para mostrar más datos al acercar el puntero del ratón sobre un valor determinado que aparece en la gráfica.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Mis Vehículos** - Cuando se cumple el mantenimiento del coche, Mantenimientos mostraba la información del próximo mantenimiento correctamente, pero la pantalla principal Mis Vehículos no. Había que cerrar la aplicación y volverla a abrir para que Mis Vehículos mostrara correctamente esa información. Se ha solventado el problema de refresco de la información para que no sea necesario cerrar y abrir la aplicación.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Sincronizar** - LA API de Toyota ha vuelto a cambiar. Internamente usa ahora la versión 2.26.1, y requiere un nuevo valor de cabecera. Sin estos valores cambiados, la aplicación devolvía desde el 16 de diciembre, un error 403 no autorizando la petición. Se ha subsanado y probado para alinear con los requisitos de la API de Toyota.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Sincronizar** - Cuando se intentaba sincronizar el último día de mes, aparecía un error, porque intentaba sincronizar con el primer día del mes siguiente, y la API de Toyota impide que el mes del que se pide los datos, sea el siguiente del actual. Ahora, cada vez que se pide sincronizar y el día es el último del mes, no pide el primer día del mes siguiente para evitar ese error de la API de Toyota.
- ![](https://img.shields.io/badge/Bug-cc5a5a) **Viajes** - Cuando teniendo un viaje seleccionado dentro de una selección de viajes, se hace clic sobre Similares para buscar viajes similares, se buscaban viajes similares dentro de la selección previa realizada, cuando lo ideal es que lo haga en toda la base de datos de viajes para encontrar esos viajes similares.


## Enlaces que pueden ser de interés

### Aplicaciones móviles oficiales Toyota
- [Toyota - MyToyota App para Android](https://play.google.com/store/apps/details?id=com.toyota.oneapp.eu)
- [Toyota - Mytoyota App para iOS](https://apps.apple.com/es/app/mytoyota/id1617623127)

### Aplicaciones móviles de terceros
- [Spritmonitor - para Android](https://play.google.com/store/apps/details?id=de.spritmonitor.smapp_mp&hl=es)
- [Spritmonitor - para iOS](https://apps.apple.com/es/app/spritmonitor-consume-costos/id616137163)

### Documentación de Toyota
- [Toyota - TME Customer REST API Documentation (Europa)](https://consumer-api.toyota-europe.com/docs/?json#tme-customer-rest-api)

### Librerías y aplicaciones de terceros (obsoletas)
- [Pypi.org - mytoyota - Python Client for Toyota Connected Services (sin actualizarse desde febrero del año 2025)](https://pypi.org/project/mytoyota/#history)
- [GitHub - tojota (sin actualizar desde hace más de 2 años)](https://github.com/calmjm/tojota)

### Aplicaciones de terceros que actualmente se mantienen
- [GitHub - ha_toyota (Toyota Europa - usa pytoyoda)](https://github.com/pytoyoda/ha_toyota/)
- [GitHub - ha_toyota_na (Toyota Norteamérica - usa pytoyoda)](https://github.com/widewing/ha-toyota-na)
- [GitHub - pytoyoda (Toyota Europa)](https://github.com/pytoyoda/pytoyoda)

### Precio de carburantes en las gasolineras españolas
- [datos.gob.es](https://datos.gob.es/es/catalogo/e05068001-precio-de-carburantes-en-las-gasolineras-espanolas)

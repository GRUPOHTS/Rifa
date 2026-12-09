# Rifa Grupo HTS

Página web para proyectar la rifa: rondas por tipo de producto, sorteo al azar con animación y lista de ganadores.
Todo está en un solo archivo, `index.html`. No necesita servidor, instalación ni internet una vez abierta.

## Seguridad y privacidad

**La página publicada no contiene ni recibe datos.** GitHub Pages solo entrega el archivo `index.html`; no tiene dónde guardar lo que se cargue en él. Las listas se leen en el navegador de quien las carga y se quedan ahí.

- Quien abra la dirección desde otra computadora o teléfono ve la herramienta vacía. No puede ver ni descargar las listas ni los ganadores.
- La página no carga nada de otros sitios y lleva una política (`Content-Security-Policy`) que le bloquea cualquier conexión de salida.
- **Con contraseña**, la rifa se guarda cifrada en el navegador (AES-GCM, con clave derivada de la contraseña). Al abrir o recargar la página pide la contraseña; sin ella los datos no se pueden leer, ni siquiera desde esa misma computadora.
- La contraseña no se guarda en ningún lado. **Si se olvida no hay recuperación**: solo queda borrar la rifa y crearla de nuevo.
- "Bloquear", en el inicio, cierra la rifa al momento. "Borrar datos de este equipo" elimina listas y ganadores del navegador.

Lo que sigue dependiendo de ustedes:

- **No suban las listas de empleados al repositorio**: con cuenta gratuita es público.
- Usen una computadora de confianza y, al terminar el evento, descarguen los ganadores y borren los datos.
- Si el navegador ofrece guardar la contraseña en un equipo compartido, digan que no.
- El archivo de ganadores que se descarga es un CSV normal, sin cifrar: guárdenlo donde corresponda.
- Para no exponer nada en internet, la página también funciona sin publicarse: basta abrir `index.html` con doble clic.

## Publicarla en GitHub Pages

1. Crea un repositorio **público** en GitHub, por ejemplo `rifa`. Con una cuenta gratuita, GitHub Pages solo funciona en repositorios públicos.
2. Sube `index.html` a la raíz del repositorio (en la web: **Add file → Upload files**, o con git).
3. Entra a **Settings → Pages**. En "Build and deployment", en "Source", elige **Deploy from a branch**; selecciona la rama `main`, la carpeta `/ (root)` y pulsa **Save**.
4. La página queda en `https://TU-USUARIO.github.io/rifa/`. Puede tardar hasta 10 minutos en aparecer.

Para actualizar una versión ya publicada, sube el nuevo `index.html` con el mismo nombre. Si en esa computadora había una rifa hecha con la versión anterior, se recupera sola al abrir la página.

## Inicio

Al abrir la página aparece el menú:

| Opción | Qué hace |
| --- | --- |
| Crear nueva rifa | Pide el nombre del evento y la contraseña |
| Iniciar o continuar rifa | Abre la proyección |
| Configurar la rifa | Empleados, premios, rondas (orden y antigüedad mínima), reglas y contraseña |
| Ver ganadores | Lista por ronda, para descargar o imprimir |
| Reiniciar el sorteo | Borra los ganadores y conserva las listas; útil después de un ensayo |
| Nueva rifa | Empieza de cero y reemplaza a la actual |
| Borrar datos de este equipo | Elimina todo lo guardado en el navegador |
| Bloquear | Cierra la rifa hasta que se escriba la contraseña |

"Ver una demostración" carga personas y premios inventados para conocer la herramienta.

## Configurar la rifa

Cuatro pasos, uno por pantalla:

1. **Empleados**: sube el Excel (`.xlsx`) o CSV, o copia las celdas en Excel y usa "Pegar lista". Basta una columna `Nombre`; `Número`, `Área` y `Fecha de ingreso` son opcionales. También se reconocen `Nombre(s)`, `Apellido paterno` y `Apellido materno` en columnas separadas. Las filas repetidas se omiten.
2. **Premios**: columnas `Categoría`, `Producto` y `Cantidad`. Cada categoría es una ronda. Una columna opcional `Ronda` con números fija el orden.
3. **Rondas**: el orden se cambia con las flechas. En cada ronda se puede pedir una antigüedad mínima (ver la sección siguiente).
4. **Reglas y seguridad**: nombre del evento, si una persona puede ganar más de una vez, animación, sonido, duración del giro y contraseña.

`plantilla_empleados.csv` y `plantilla_premios.csv` muestran el formato. La página también las descarga con "Descargar plantilla".

Antes del evento conviene un ensayo completo en la computadora que se va a usar, y después "Reiniciar el sorteo".

## Antigüedad mínima por ronda

Sirve para que en una ronda solo participe quien tenga cierta antigüedad; por ejemplo, un año o más para las pantallas. Es opcional y se decide ronda por ronda.

1. En la lista de empleados agrega la columna `Fecha de ingreso`. La página calcula sola la antigüedad de cada persona.
2. En **Configurar la rifa → Rondas**, marca "Pedir antigüedad mínima" en la ronda y escribe los años. Al marcarla propone 1; para seis meses se escribe `0.5`.
3. Debajo aparece a cuántas personas deja fuera. Eso solo se ve en la configuración; la proyección no muestra cuántas personas participan.

Cómo se aplica:

- Solo queda fuera quien tiene fecha de ingreso y **no llega** al mínimo. Con mínimo de 1 año, quien cumple el año el día del sorteo entra y quien lo cumple al día siguiente no.
- Quien tenga la fecha de ingreso **vacía sí participa**.
- La antigüedad se calcula al día en que se sortea, con la fecha de la computadora.
- El requisito vale solo para esa ronda: quien queda fuera sigue participando en las demás.
- Si quedan menos participantes que premios tiene la ronda, la página lo avisa. Los premios que sobren quedan sin sortear hasta que se baje o se quite el requisito.
- El requisito se puede poner, cambiar o quitar en cualquier momento; no altera los premios ya sorteados.
- El archivo de ganadores incluye la fecha de ingreso y la antigüedad de cada persona.

Cómo escribir la fecha:

- En Excel, como fecha normal. En CSV o al pegar, `15/03/2019` (día/mes/año). También se entienden `15-mar-2019`, `15 de marzo de 2019` y `2019-03-15`.
- En `05/03/2019` el día va primero. Si la columna trae fechas que solo pueden ser mes/día, como `03/15/2019`, toda la columna se lee así. En el paso Empleados se ve cada fecha con el mes en letra, para comprobarlo.
- Si una fecha no se puede leer, es futura o tiene más de 80 años, la página avisa en rojo al cargar la lista y esa persona cuenta como si no tuviera fecha: participa.
- También sirven los encabezados `Fecha de alta` y `Fecha de antigüedad`. En su lugar se puede usar una columna `Antigüedad (años)` con el número de años (`3`, `0.5`); si vienen las dos, manda la fecha.

Si la lista ya estaba cargada sin fechas, súbela de nuevo con la columna y elige "Reemplazar la lista" o "Agregar a la lista"; esta última actualiza la fecha de quien ya estaba.

## Durante la rifa

| Tecla | Qué hace |
| --- | --- |
| Espacio | Sortea el siguiente premio y avanza (ganadores de la ronda, ronda siguiente) |
| ← → | Cambia de ronda |
| R | La persona no está: anula su premio y repite el sorteo |
| F | Pantalla completa |
| M | Activa o silencia el sonido |

- Cada sorteo hace girar los nombres y se va frenando hasta detenerse en el ganador; luego el escenario se cubre de azul, el nombre sube a pantalla y cae confeti.
- La tecla AvPág hace lo mismo que Espacio; es la que envían muchos controles de presentación. Pruébalo antes con el tuyo.
- "Sortear los N de una vez" reparte de golpe lo que queda de la ronda, útil cuando hay muchos premios iguales.
- En la presentación de una ronda con varios productos, haz clic en uno para sortearlo primero.
- Para anular un premio ya entregado, pasa el ratón sobre el nombre en "Ganadores de la ronda" y pulsa la X.
- Los controles se ocultan solos cuando el ratón lleva unos segundos quieto.
- Si la página se recarga o se cierra por accidente, al abrirla y escribir la contraseña la rifa sigue donde iba.

Si la animación no se ve, revisa que "Animación del sorteo" esté activada en Reglas y seguridad. No depende de la configuración del sistema.

## Cómo funciona el sorteo

- Cada sorteo elige entre todas las personas que siguen participando, con la misma probabilidad para cada una. Usa el generador criptográfico del navegador. El ganador se decide antes del giro; la animación solo lo muestra.
- Con "Cada persona gana una sola vez" activado, quien gana sale de los sorteos siguientes.
- En una ronda con antigüedad mínima no entra al sorteo quien tiene menos; quien no trae fecha de ingreso sí entra.
- Quien fue anulado por no estar presente ya no participa en el resto de la rifa.

## Si el internet del lugar falla

Guarda una copia de `index.html` en la computadora y ábrela con doble clic: funciona igual. Carga las listas en la misma copia que vayas a usar el día del evento, porque los datos se guardan por dirección de la página.

## Créditos

Tipografía Montserrat, incluida en el archivo bajo la licencia SIL Open Font License 1.1.

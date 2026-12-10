# Rifa Grupo HTS

Página web para proyectar la rifa: rondas por tipo de producto, sorteo al azar con animación y lista de ganadores.

En el sitio viven dos archivos:

- `index.html`: la página. No contiene datos.
- `rifa-datos.json`: los datos de la rifa (personas, premios, rondas y reglas), **cifrados**. Lo crea la propia página y lo sube quien administra el sitio.

## Quién puede hacer qué

| Quién | Qué puede hacer |
| --- | --- |
| Quien administra el repositorio | Cargar las listas, publicarlas, reemplazarlas y borrarlas |
| Quien abre la página con la contraseña | Sortear con los datos publicados, consultar la configuración y descargar los ganadores |
| Cualquier otra persona | Ver la pantalla que pide la contraseña |

En la rifa publicada no hay forma de cargar ni cambiar listas, rondas o reglas: solo se ajustan la animación, el sonido y la duración del giro.

La página tiene también una **preparación**, donde se cargan las listas y se crea el archivo cifrado. Cualquiera puede entrar a ella, pero lo que se sortee ahí es un ensayo: la proyección lleva la marca "Ensayo: datos sin publicar" y el archivo de ganadores lo dice en cada fila.

La **huella** es un código de 16 caracteres que identifica el archivo publicado. Aparece al crearlo, en la pantalla de contraseña, en el inicio, en la lista de ganadores y en el archivo que se descarga. Si cambia un solo dato, cambia la huella: así se comprueba que la rifa se hizo con el archivo que tú subiste.

## Poner la página en GitHub Pages

1. Crea un repositorio **público** en GitHub, por ejemplo `rifa`. Con una cuenta gratuita, GitHub Pages solo funciona en repositorios públicos.
2. Sube `index.html` a la raíz del repositorio (en la web: **Add file → Upload files**).
3. Entra a **Settings → Pages**. En "Build and deployment", en "Source", elige **Deploy from a branch**; selecciona la rama `main`, la carpeta `/ (root)` y pulsa **Save**.
4. La página queda en `https://TU-USUARIO.github.io/rifa/`. Puede tardar hasta 10 minutos en aparecer.

Para actualizar la página, sube el nuevo `index.html` con el mismo nombre. No toca los datos publicados.

## Publicar los datos

1. Abre la página y elige **Crear nueva rifa**. Si ya hay datos publicados, entra por "Preparar datos" en la pantalla de contraseña, o agrega `#preparar` al final de la dirección.
2. Carga los empleados y los premios, y ajusta rondas y reglas (ver "Configurar la rifa").
3. En el paso **Publicar**, escribe la contraseña con la que se abrirá la rifa, de 12 caracteres o más, o usa "Generar una al azar". Pulsa **Crear archivo cifrado**: se descarga `rifa-datos.json` y aparece su huella.
4. En GitHub, entra al repositorio y elige **Add file → Upload files**. Sube `rifa-datos.json` a la misma carpeta que `index.html`, con ese mismo nombre, y confirma con **Commit changes**.
5. Espera unos minutos y abre la página: debe pedir la contraseña y mostrar la misma huella.
6. Con los datos ya publicados, vuelve a la preparación y usa "Borrar datos de este equipo" para no dejar las listas en tu navegador.

Para cambiar los datos, repite los pasos: el archivo nuevo reemplaza al anterior y la huella cambia. Un sorteo empezado con el archivo anterior no pasa al nuevo.

**Sube solo `rifa-datos.json`.** Nunca el Excel ni otra lista sin cifrar: el repositorio es público.

## El día de la rifa

1. Abre la dirección de la página en la computadora que proyecta y escribe la contraseña.
2. Comprueba que la huella es la del archivo que subiste.
3. "Iniciar rifa" abre la proyección.

- **Hace falta internet para abrir la página.** Una vez abierta y con la contraseña puesta, el sorteo sigue aunque se caiga la conexión, mientras no se recargue ni se cierre la pestaña. Ábrela antes de empezar y ten a mano el internet de un teléfono.
- Los ganadores se guardan cifrados en ese navegador. Si la página se recarga, pide la contraseña y la rifa sigue donde iba.
- Para ensayar con los datos publicados, sortea y después usa "Reiniciar el sorteo".
- Al terminar, descarga los ganadores y usa "Borrar el sorteo de este navegador".

## Borrar los datos

1. **Del sitio.** En el repositorio, abre `rifa-datos.json`, elige **Delete file** en el menú del archivo y confirma con **Commit changes**. En unos minutos la página deja de tener datos.
2. **Del navegador donde se hizo la rifa.** "Borrar el sorteo de este navegador". Si nadie lo hace, la página lo borra sola al abrirse ahí, una vez que el archivo ya no está en el sitio. Solo espera si hay ganadores sorteados en las últimas 12 horas, para que un borrado por error en plena rifa no los haga perder.
3. **De tu equipo.** En la preparación, "Borrar datos de este equipo".
4. **Del historial de GitHub.** Un archivo borrado sigue disponible en el historial del repositorio, y cada archivo reemplazado también. Siguen cifrados, pero ahí están. Para quitarlos de GitHub, borra el repositorio completo (**Settings → Delete this repository**) y crea otro para la siguiente rifa. Dos límites: si alguien hizo una copia (fork) del repositorio, esa copia no se borra; y GitHub permite restaurar algunos repositorios borrados durante 90 días.

## Seguridad

- **Cifrado.** `rifa-datos.json` va cifrado con AES-256-GCM. La clave sale de la contraseña con PBKDF2-SHA-256 y 1,200,000 vueltas. Sin la contraseña no se puede leer ni alterar sin que se note.
- **Lo que queda a la vista.** El archivo cifrado está en un repositorio público: cualquiera puede descargarlo e intentar adivinar la contraseña sin límite de intentos. **La contraseña es la única protección.** Usa la que genera la página o una frase larga, y no la reutilices.
- **La contraseña no se guarda en ningún lado.** Si se pierde, crea otro archivo con una contraseña nueva y súbelo.
- **Quien tiene la contraseña puede leer las listas.** Compártela solo con quien vaya a operar la rifa. Si el navegador ofrece guardarla en un equipo compartido, di que no.
- **Lo que guarda el navegador.** Los ganadores y una copia del archivo, cifrados con la misma clave. Nada en claro.
- **Conexiones.** La página no carga nada de otros sitios y lleva una política (`Content-Security-Policy`) que solo le permite leer archivos de su propio sitio.
- **El archivo de ganadores** que se descarga es un CSV normal, sin cifrar: guárdalo donde corresponda.
- **Datos personales.** Publica solo las columnas que hagan falta; el área y el número de empleado son opcionales.

Lo que la página no puede impedir: que alguien con conocimientos técnicos altere lo que ve en su propio navegador, o que monte una copia de la página en otra dirección con otros datos. Por eso la rifa oficial es la que se abre en la dirección de tu sitio, sin la marca de ensayo y con tu huella.

## Configurar la rifa

Se hace en la preparación, en cinco pasos:

1. **Empleados**: sube el Excel (`.xlsx`) o CSV, o copia las celdas en Excel y usa "Pegar lista". Basta una columna `Nombre`; `Número`, `Área` y `Fecha de ingreso` son opcionales. También se reconocen `Nombre(s)`, `Apellido paterno` y `Apellido materno` en columnas separadas. Las filas repetidas se omiten. "Ver las N" muestra la lista completa.
2. **Premios**: columnas `Categoría`, `Producto` y `Cantidad`. Cada categoría es una ronda. Una columna opcional `Ronda` con números fija el orden.
3. **Rondas**: el orden se cambia con las flechas. En cada ronda se puede pedir una antigüedad mínima (ver la sección siguiente).
4. **Reglas y seguridad**: nombre del evento, si una persona puede ganar más de una vez, animación, sonido, duración del giro y contraseña de la preparación.
5. **Publicar**: crea el archivo cifrado.

`plantilla_empleados.csv` y `plantilla_premios.csv` muestran el formato. La página también las descarga con "Descargar plantilla".

La contraseña de la preparación es aparte de la de la rifa publicada: protege las listas en tu navegador mientras las preparas. "Ver una demostración" carga personas y premios inventados para conocer la herramienta.

## Antigüedad mínima por ronda

Sirve para que en una ronda solo participe quien tenga cierta antigüedad; por ejemplo, un año o más para las pantallas. Es opcional y se decide ronda por ronda.

1. En la lista de empleados agrega la columna `Fecha de ingreso`. La página calcula sola la antigüedad de cada persona.
2. En el paso **Rondas**, marca "Pedir antigüedad mínima" en la ronda y escribe los años. Al marcarla propone 1; para seis meses se escribe `0.5`.
3. Debajo aparece a cuántas personas deja fuera. Eso solo se ve en la configuración; la proyección no muestra cuántas personas participan.

Cómo se aplica:

- Solo queda fuera quien tiene fecha de ingreso y **no llega** al mínimo. Con mínimo de 1 año, quien cumple el año el día del sorteo entra y quien lo cumple al día siguiente no.
- Quien tenga la fecha de ingreso **vacía sí participa**.
- La antigüedad se calcula al día en que se sortea, con la fecha de la computadora.
- El requisito vale solo para esa ronda: quien queda fuera sigue participando en las demás.
- Si quedan menos participantes que premios tiene la ronda, la página lo avisa.
- El archivo de ganadores incluye la fecha de ingreso y la antigüedad de cada persona.

Cómo escribir la fecha:

- En Excel, como fecha normal. En CSV o al pegar, `15/03/2019` (día/mes/año). También se entienden `15-mar-2019`, `15 de marzo de 2019` y `2019-03-15`.
- En `05/03/2019` el día va primero. Si la columna trae fechas que solo pueden ser mes/día, como `03/15/2019`, toda la columna se lee así. En el paso Empleados se ve cada fecha con el mes en letra, para comprobarlo.
- Si una fecha no se puede leer, es futura o tiene más de 80 años, la página avisa en rojo al cargar la lista y esa persona cuenta como si no tuviera fecha: participa.
- También sirven los encabezados `Fecha de alta` y `Fecha de antigüedad`. En su lugar se puede usar una columna `Antigüedad (años)` con el número de años (`3`, `0.5`); si vienen las dos, manda la fecha.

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
- Para anular un premio ya entregado, pasa el ratón sobre el nombre en "Ganadores de la ronda" y pulsa la X. Los premios anulados quedan anotados en el archivo de ganadores.
- Los controles se ocultan solos cuando el ratón lleva unos segundos quieto.

Si la animación no se ve, revisa que "Animación del sorteo" esté activada en "Ver la configuración", paso Reglas. No depende de la configuración del sistema.

## Cómo funciona el sorteo

- Cada sorteo elige entre todas las personas que siguen participando, con la misma probabilidad para cada una. Usa el generador criptográfico del navegador. El ganador se decide antes del giro; la animación solo lo muestra.
- Con "Cada persona gana una sola vez" activado, quien gana sale de los sorteos siguientes.
- En una ronda con antigüedad mínima no entra al sorteo quien tiene menos; quien no trae fecha de ingreso sí entra.
- Quien fue anulado por no estar presente ya no participa en el resto de la rifa.

## Si algo no sale

- **La página no pide contraseña después de subir el archivo.** Espera unos minutos y recarga. Revisa que el archivo se llame exactamente `rifa-datos.json` y esté en la misma carpeta que `index.html`.
- **La huella no es la tuya.** La página está usando otro archivo: vuelve a subir el tuyo y espera a que GitHub lo publique.
- **"Contraseña incorrecta" con la contraseña correcta.** El archivo publicado no es el que creaste con esa contraseña, o se dañó al subirlo. Compara la huella.
- **"Sin conexión con la página".** No se pudo descargar el archivo y se usa la copia cifrada de ese navegador; la huella dice de qué archivo es.

## Créditos

Tipografía Montserrat, incluida en el archivo bajo la licencia SIL Open Font License 1.1.

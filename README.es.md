# Tablero de traspaso

**Un tablero de traspaso de fin de día para equipos pequeños, local ante todo, sin cuenta, sin suscripción: resúmenes de la mañana escritos en español, inglés y francés, interfaz en 76 idiomas.**

**Herramienta en vivo:** https://oviainc.github.io/handover-board/

![Flujo: añadir los elementos abiertos del día, los elementos pasan al día siguiente, sale el resumen de la mañana](assets/workflow.svg)

![Vista previa de la herramienta: un tablero con filas de elementos abiertos y distintivos de edad](assets/preview.svg)

## Qué construimos

Construimos este tablero para el momento que todo equipo pequeño conoce: el día termina, parte del trabajo está hecho y otra parte aún necesita un lugar para mañana. Cuando los elementos abiertos viven en la memoria, en hilos de mensajes o en papel, los más discretos se pierden. Aquí cada elemento abierto está en un solo tablero, con un responsable y una edad, hasta que el trabajo se cierra con una nota.

Con esta herramienta, nosotros:

- Abrir con una **empresa ficticia de demostración**, Verano Studio, cuyo traspaso de fin de día lleva cinco elementos abiertos en inglés, francés y español con sus responsables, edades y marcas de vencimiento ya visibles, y dos elementos ya cerrados con sus notas, bajo un aviso claramente indicado, para que el resumen de la mañana ya tenga con qué trabajar; un clic borra la demostración para siempre y empieza vacío
- Añadimos un **elemento abierto** en segundos: el texto, el nombre del responsable, la fecha de alta y una fecha de vencimiento opcional
- Registramos un **próximo paso** para cada elemento abierto: definido al añadirlo, o definido, cambiado o borrado después desde la lista de elementos abiertos; el paso se muestra en el tablero, se cuenta en una vista Por próximo paso, viaja con la copia de seguridad JSON y se imprime en la línea del elemento en el resumen de la mañana, para que quien toma el relevo empiece desde una acción, no desde un tema
- Registramos una **confirmación de recepción** para cada elemento abierto: quien toma el relevo confirma con su nombre desde la lista de elementos abiertos, el tablero guarda el nombre y la fecha en el elemento, una vista Por confirmación cuenta los confirmados y los que aún no lo están, y el resumen de la mañana imprime la confirmación en la línea del elemento, para que una entrega solo esté completa cuando alguien la ha confirmado, no cuando se escribió
- Registramos una **prioridad** para cada elemento abierto: alta, normal o baja, definida al añadirlo o cambiada en el acto desde la lista de elementos abiertos; la prioridad se muestra en el tablero, se cuenta en una vista Por prioridad, viaja con la copia de seguridad JSON y se imprime en la línea del elemento en el resumen de la mañana, con el conteo de los elementos de prioridad alta, para que quien toma el relevo empiece por lo que no puede esperar en lugar de volver a ordenar toda la lista desde cero
- Dejamos que los elementos abiertos **pasen de un día al siguiente automáticamente**: el tablero muestra siempre cada elemento abierto, sin copiar nada a diario y sin empezar una lista nueva cada mañana
- Mostramos la **edad de cada elemento abierto en días**, agrupada por distintivo: los elementos recientes se leen con sencillez, los más antiguos destacan con distintivos más fuertes, y los más viejos no pueden esconderse
- Leemos los elementos abiertos **por responsable** en una vista Por responsable: cada responsable nombrado en el registro con su cuenta de elementos abiertos y su parte, la edad de su elemento abierto más antiguo, y sus cuentas de vencidos y de prioridad alta, ordenados por cuenta de abiertos y después por elemento más antiguo, con los elementos sin responsable mostrados aparte en su propia línea, para que el trabajo que un solo nombre carga durante demasiado tiempo, y el trabajo que ningún nombre carga, sean ambos números en la entrega
- Agrupamos los elementos abiertos **por edad** en una vista Por edad: frescos hasta dos días, arrastrados de tres a seis días, y estancados a partir de siete días, con el resumen de la mañana contando los estancados, para que un elemento arrastrado a través de muchas entregas se lea como el problema crónico que es, y no como una nota fresca
- Agrupar los elementos abiertos **por fecha de vencimiento** en una vista Por fecha de vencimiento: vencidos, vencen hoy, vencen en los próximos 7 días, vencen más tarde, y sin fecha de vencimiento definida, cada uno con su cuenta y su parte de los elementos abiertos, para que todo el tablero se lea de vuelta contra los plazos acordados para él, y un elemento sin fecha límite se mantenga en su propio grupo en vez de derivar sin ser visto
- Leer los elementos cerrados **por tiempo de cierre** en una vista Por tiempo de cierre: cada elemento cerrado agrupado según el tiempo que permaneció abierto, cerrado el mismo día, en uno o dos días, en tres a seis días, o después de siete días o más, cada grupo con su cuenta y su parte de los elementos cerrados, y el tiempo medio de cierre leído desde las fechas del registro, para que el tablero se mida por lo que se cierra y por la rapidez con que se cierra, no por lo que se escribió
- Leer los elementos cerrados **por responsable** en una vista Cerrados por responsable: cada elemento cerrado agrupado según el responsable nombrado en él, cada responsable con su cuenta de cerrados, su parte de los elementos cerrados, y su tiempo medio de cierre leído desde las fechas del registro, con los elementos sin responsable mostrados aparte, para que quién cerró realmente el trabajo, y con qué rapidez, sea un número en la entrega, no solo quién todavía lo lleva
- Leer cada elemento **por mes** en una vista Por mes: cada elemento agrupado según el mes en que se añadió, el mes más reciente primero, cada mes con sus elementos añadidos, cuántos siguen abiertos y cuántos se han cerrado, y su parte de todos los elementos, con los elementos sin fecha utilizable mostrados aparte, para que el volumen y el cierre en el tiempo sean números en la entrega, no un total único que los aplana
- Marcamos los elementos que **vencen hoy** y los elementos **vencidos**, leídos desde la fecha de vencimiento del registro, para que la urgencia venga del tablero y no de la memoria
- Cerramos un elemento solo con una **nota de cierre**: el tablero pide la nota, rechaza una nota vacía y guarda la nota y la fecha de cierre en el registro
- Mantenemos los **elementos cerrados visibles** en una lista de cerrados, con sus notas de cierre y sus fechas de cierre, para que el motivo por el que un elemento salió del tablero pueda leerse siempre
- Componemos un **resumen de la mañana** solo desde el registro: la cuenta de elementos abiertos, los elementos que vencen hoy, los elementos vencidos, el elemento abierto más antiguo con su edad, y la lista completa de elementos abiertos con sus responsables y sus próximos pasos, listo para copiar en un mensaje o leer en voz alta
- Trabajamos en el conjunto completo de idiomas de OVIA desde un solo **selector de 76 idiomas**, con el resumen de la mañana construido en español, inglés o francés, en el idioma elegido
- Exportamos e importamos una **copia de seguridad JSON** de todo, para que el registro pueda pasar a otro dispositivo o guardarse como una copia de un momento dado

## Para quién lo construimos

Equipos pequeños que traspasan el trabajo al final del día: equipos de servicio, estudios, comercios, equipos de campo, consultas, oficinas, y cualquier equipo donde una tarea empezada por una persona puede ser terminada por otra, y donde la mañana necesita una respuesta clara a una sola pregunta, qué sigue abierto.

## Los idiomas, como debe ser

La interfaz lleva el conjunto completo de idiomas de OVIA: un **selector de 76 idiomas**, el inglés como fuente, los textos en francés y español escritos a mano, y los otros 73 idiomas pasando por el mismo flujo de traducción que el sitio de OVIA. El resumen de la mañana sigue escrito en **español, inglés o francés**, en el idioma escrito a mano elegido para él. Cada etiqueta, cada marca, cada solicitud de cierre y el texto del resumen, en cada uno de esos tres idiomas, están escritos en ese idioma, sin pasar por una traducción automática palabra por palabra. El tablero cambia como un todo, para que un equipo pueda llevar el traspaso en el idioma en el que se trabaja el día.

## Cómo funciona la ventaja

- **Sus datos se acumulan aquí.** Cada elemento que añadimos, dejamos envejecer y cerramos con una nota hace el registro más valioso. Ese historial estructurado y creciente de lo que siguió abierto y por qué se cerró forma un costo de cambio que ninguna lista en blanco puede igualar.
- **La profundidad de idiomas es el nicho.** Las herramientas mundiales de tareas suelen añadir idiomas como una capa fina de traducción. Escribimos todo el flujo, las solicitudes de cierre y el resumen de la mañana, en español, inglés y francés desde el principio, y la interfaz lleva 76 idiomas.
- **El paso al día siguiente crea el hábito.** Un tablero que trae el día anterior por sí solo se instala en el ritmo diario: cerrar el día, empezar el día. Una herramienta que se instala en ese ritmo permanece.
- **La nota de cierre se acumula.** Cada elemento cerrado lleva su nota y su fecha, para que los patrones se vuelvan visibles con el tiempo: qué tipos de elementos se alargan, qué responsables cargan el trabajo más antiguo y qué fechas de vencimiento se deslizan una y otra vez.
- **La edad es honesta.** Un elemento no puede parecer nuevo por copiarse a una lista fresca. La edad del tablero se cuenta desde la fecha de alta, en el registro, cada día.
- **La prioridad es parte del registro.** Lo que no puede esperar se escribe en el propio elemento, en uno de tres niveles que todo el equipo lee del mismo modo, sin quedarse en la cabeza de quien se va. Los elementos de prioridad alta quedan visibles en la vista Por prioridad y en sus líneas del resumen, y un elemento sin prioridad definida se lee exactamente así, para que el equipo entrante nunca tenga que adivinar qué elemento importa más.
- **La confirmación cierra el círculo.** Un elemento escrito solo está enviado; se entrega cuando el equipo entrante lo confirma. El nombre de quien confirma y la fecha están en el mismo registro que el responsable y el próximo paso, y los elementos que nadie ha confirmado quedan visibles en la vista Por confirmación, para que nada dependa de una respuesta en un hilo de chat para probar que la entrega llegó.
- **El próximo paso es parte del registro.** Un elemento abierto que solo nombra un tema sigue dependiendo de la memoria para lo que sigue. Aquí la acción está en el mismo registro que el responsable y la fecha de vencimiento, y un elemento sin paso se ve como tal en la vista Por próximo paso, para que el tablero muestre no solo lo que sigue abierto, sino lo que está realmente listo para entregar.
- **Los plazos se leen de vuelta, no se recuerdan.** Una fecha de vencimiento escrita en un elemento es solo una marca hasta que el tablero las lee todas de vuelta: la vista Por fecha de vencimiento agrupa todo el tablero según las fechas del registro, para que cuánto ya está vencido, cuánto llega esta semana y cuánto no lleva ninguna fecha sean números en la entrega, y un elemento sin fecha límite se vea como exactamente eso en vez de envejecer en silencio.
- **La responsabilidad se lee de vuelta, no se supone.** El responsable escrito en un elemento es solo una etiqueta hasta que el tablero lo lee de vuelta: la vista Por responsable cuenta lo que cada nombre carga de verdad, la edad de su elemento más antiguo, y cuánto de ello ya está vencido o marcado como alto, y mantiene los elementos sin responsable en su propia línea, para que un responsable sobrecargado y un elemento sin dueño se vean ambos antes de que empiece el día, no después de que termine.
- **Los grupos de edad hacen visible lo crónico.** Una edad sola en una línea se pasa por alto con facilidad; la vista Por edad agrupa todo el tablero, para que el grupo de los estancados, los elementos abiertos desde hace siete días o más, sea un número que el equipo lee cada día, y que un tablero sin elementos estancados lo diga con claridad.
- **El cierre se mide, no se supone.** Un tablero puede parecer activo mientras nada termina. La vista Por tiempo de cierre lee cada elemento cerrado de vuelta contra las fechas de su propio registro, para que cuánto tiempo permaneció realmente abierto el trabajo, y si ese tiempo se está acortando, sean números en la entrega en vez de impresiones.
- **El rendimiento se lee de vuelta, no se supone.** La carga abierta muestra quién todavía lleva trabajo; nunca muestra quién lo terminó. La vista Cerrados por responsable lee cada elemento cerrado de vuelta según el responsable en él, con su tiempo medio de cierre, para que un nombre que lleva los elementos abiertos más antiguos y un nombre que cierra más rápido sean ambos visibles antes de asignar el día siguiente.
- **El tiempo se lee de vuelta, no se totaliza.** Un total único dice cuánto trabajo ha llevado el tablero en total; nunca dice cuándo llegó ni si se cerró. La vista Por mes lee cada elemento de vuelta según el mes en que se añadió, con sus cuentas de abiertos y cerrados, para que un mes ocupado, un mes tranquilo y un mes en que el cierre se deslizó se vean tal como son, mes contra mes.
- **El resumen viaja.** El resumen de la mañana es texto simple construido desde el registro, para que el tablero llegue a las personas por las herramientas de mensajes que un equipo ya usa, y para que los nuevos usuarios descubran el tablero por el propio resumen.

## Local ante todo y privado

No hay cuenta ni servidor. Todo se guarda solo en el almacenamiento local del navegador, en el dispositivo donde se usa la herramienta. Nada se envía a ninguna parte. Exporte una copia de seguridad con regularidad, e impórtela en otro dispositivo cuando lo necesite.

## Uso

Abra la herramienta, añada los elementos abiertos del día con sus responsables antes de que termine el día, y cree el resumen de la mañana al empezar el día siguiente. Cierre los elementos a medida que el trabajo llega, con una nota breve cada vez. Ningún paso de registro se interpone.

## La versión gestionada: Run It From One Desk

Creamos el Tablero de traspaso como la puerta de entrada gratuita de **Run It From One Desk**, el sistema de OVIA para llevar el día desde un solo lugar. El tablero sigue siendo gratuito en cualquier caso, y el registro sigue siendo suyo. Cuando el traspaso supera un solo tablero, el sistema gestionado toma el mismo ritmo: elementos abiertos, responsables, fechas de vencimiento, edades y notas de cierre guardados en un solo escritorio, el resumen de la mañana listo antes de que empiece el día, y el día más amplio, mensajes, documentos y seguimientos, llevado desde el mismo lugar. El sistema está simplemente ahí cuando el trabajo merece delegarse.

## Licencia

MIT, ver `LICENSE`.

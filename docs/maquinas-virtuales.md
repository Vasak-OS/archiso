# Probar la imagen en una máquina virtual

Lo que sigue está medido sobre la imagen del 2026-09-15 en QEMU/KVM con 4 GiB y
dos núcleos, sacando una foto de la pantalla cada quince segundos. No es una
recomendación de oído: cada número salió de un arranque.

## El adaptador de video

| adaptador | driver en el huésped | resultado |
|---|---|---|
| `-vga std` | `bochs-drm` | escritorio completo a los 90 s |
| `-vga virtio` | `virtio-gpu` | igual, sin diferencia medible |
| `-vga vmware` | `vmwgfx` | **no arranca**: se queda en «Triggering uevents…» del initramfs |
| `virtio-vga-gl` | `virtio-gpu` | **el puntero se dibuja invertido** — ver abajo |

Entre los dos que funcionan no hay diferencia, así que la recomendación no es
«usá éste» sino **no uses el de VMware** y **no uses el de virgl**.

Sobre VirtualBox hay que decir algo con cuidado: su adaptador **VMSVGA** usa ese
mismo driver `vmwgfx` en el huésped, que es el que acá no arranca. Lo medido es
QEMU, no VirtualBox, así que antes de recomendar VMSVGA en ningún lado conviene
volver a probarlo ahí. Ver [Vasak-OS/archiso#3](https://github.com/Vasak-OS/archiso/issues/3).

## El puntero invertido con el adaptador de virgl

Con `virtio-vga-gl` —la variante 3D, que es la que eligen por defecto
**GNOME Boxes** y **virt-manager**— el puntero se dibuja invertido respecto del
punto en el que el clic se procesa, y se nota **desde el cargador de arranque**,
antes de que cargue el kernel. El escritorio tampoco lo corrige.

Medido el 2026-09-29 sobre la imagen del 2026-09-29, con QEMU 11.1.1:

| adaptador | `-display …,gl=on` | puntero |
|---|---|---|
| `-vga std` | no | correcto |
| `-vga virtio` | **sí** | correcto |
| `virtio-vga-gl` | **sí** | **invertido** |

El `gl=on` del display queda descartado: el segundo caso lo tiene y funciona. Lo
que falla es la variante `-gl` del adaptador. No es un problema del raíz de la
imagen ni de la sesión: se reproduce con `qemu-system-x86_64` pelado, sin
libvirt, sin Boxes y sin virt-manager.

Ojo con un detalle al probarlo: `virtio-vga-gl` **exige** `-display …,gl=on`, o
QEMU aborta con *«the display backend does not have OpenGL support enabled»*. Por
eso la comparación útil es la segunda contra la tercera, que mantienen el display
idéntico.

**Rodeo:** usar `-vga virtio` o `-vga std`. En GNOME Boxes y virt-manager,
elegir un modelo de video que no sea el virtio con 3D.

Sin resolver. La única hipótesis que uno tiene es el plano de cursor por
hardware, que mete la variante `-gl` en un camino que la simple no usa, pero
`-vga virtio` **también** expone plano de cursor y se comporta bien, así que
eso solo no alcanza para explicarlo. Queda abierto.

## Va a ir lento, y está bien

Esto vale para los tres adaptadores emulados de la tabla: ninguno expone un
nodo de render, sólo `/dev/dri/card0`. Sin nodo de render no hay GPU para
wlroots, así que el compositor cae solo al renderizador por software: wayfire lo
deja escrito en su registro —«Running with Vulkan/Pixman renderers»— y desactiva
`blur` y `switcher`, que necesitan GLES2.

**No hace falta forzar `WLR_RENDERER=pixman`**: ya pasa por su cuenta.

**Y esto no aplica a `virtio-vga-gl`**, que sí expone nodo de render: ahí el
compositor usa virgl, que es justo para lo que esta imagen instala
`virglrenderer`. Con ese adaptador el escritorio no va por software y `blur` y
`switcher` no quedan desactivados. O sea que la columna «va a ir lento» de más
abajo es de los otros tres, no de todos.

## Cuánto tarda en aparecer el escritorio

Alrededor de noventa segundos desde que arranca. La mayor parte es dibujar por
software; no es que algo haya fallado. Con `virtio-vga-gl` no hay ese tiempo de
dibujo por software, y el número de acá no aplica.

Hasta el 2026-09-16 eran ciento cincuenta, porque `reflector.service` colgaba de
`multi-user.target` y el sistema no llegaba a `graphical.target` mientras
calificaba mirrors — y `uwsm` espera a ese destino sesenta segundos antes de
levantar el compositor. Ahora reflector corre desde un temporizador y no
bloquea a nadie.

Si la pantalla se queda negra **más** que eso:

1. `Ctrl+Alt+F1` da una consola de root sin contraseña.
2. `vasak-informe` deja en `/root/vasak-informe.txt` todo lo que hay que
   adjuntar al issue.
3. La sección **Destinos y trabajos pendientes** es la primera que hay que
   mirar: un trabajo encolado que no termina no falla ni registra nada, y es
   justo lo que deja la pantalla negra con todo lo demás sano.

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

Entre los dos que funcionan no hay diferencia, así que la recomendación no es
«usá éste» sino **no uses el de VMware**.

Sobre VirtualBox hay que decir algo con cuidado: su adaptador **VMSVGA** usa ese
mismo driver `vmwgfx` en el huésped, que es el que acá no arranca. Lo medido es
QEMU, no VirtualBox, así que antes de recomendar VMSVGA en ningún lado conviene
volver a probarlo ahí. Ver [Vasak-OS/archiso#3](https://github.com/Vasak-OS/archiso/issues/3).

## Va a ir lento, y está bien

Ninguno de los adaptadores emulados expone un nodo de render, sólo
`/dev/dri/card0`. Sin nodo de render no hay GPU para wlroots, así que el
compositor cae solo al renderizador por software: wayfire lo deja escrito en su
registro —«Running with Vulkan/Pixman renderers»— y desactiva `blur` y
`switcher`, que necesitan GLES2.

**No hace falta forzar `WLR_RENDERER=pixman`**: ya pasa por su cuenta.

## Cuánto tarda en aparecer el escritorio

Alrededor de noventa segundos desde que arranca. La mayor parte es dibujar por
software; no es que algo haya fallado.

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

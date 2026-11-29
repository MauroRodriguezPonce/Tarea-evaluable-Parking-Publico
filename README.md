# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: **Mauro Rodríguez Ponce**

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ✅ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ✅ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ✅ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ✅ |

**Qué he hecho en cada nivel**

- **Nivel 2:** `entrar()`, `salir()` y los tres getters son `synchronized`. No he quitado ningún `Util.dormir()`.
- **Nivel 3:** `plazas = new Semaphore(PLAZAS, true)` (justo); los pacientes usan `acquire()` y el impaciente
  `tryAcquire(400, TimeUnit.MILLISECONDS)`. El `try` empieza justo después de conseguir la plaza y `plazas.release()`
  está en el `finally`. El cajero es `new Semaphore(1)` con `release()` en su propio `finally`. `Caja` tiene
  `cobrar()`, `getRecaudado()` y `getPagos()` `synchronized`.
- **Nivel 4:** todos los métodos de `Parking` son `synchronized`; `while (libres == 0) { log; wait(); }` en `entrar()`
  y `notifyAll()` en `salir()`. Sin semáforos.

**Comprobación:** ejecuté los niveles 2, 3 y 4 varias veces seguidas y las tres líneas de comprobación salieron
`OK` siempre. El nivel 1 sale en `ERROR` (es lo esperado): en mi ejecución entraron los 8 coches a la vez en un parking
de 3 plazas, el panel llegó a marcar `Libres: -5` y la caja recaudó 10 € cuando debían ser 16 €.

Lo que vi en cada nivel:

- **Nivel 2:** aparcaron 3 coches (1, 5 y 8) y los otros 5 se fueron al encontrar el parking lleno: `synchronized`
  protege los datos, pero no hace esperar a nadie.
- **Nivel 3:** los coches 4 a 7 llegaron con `Plazas libres: 0`, esperaron y entraron en el mismo orden en que
  llegaron; el Coche-8 (impaciente) se fue a los 400 ms. Aparcaron 7 de 8 y se recaudaron 14 €.
- **Nivel 4:** aparcaron los 8 coches (16 €) con el máximo en 3/3, sin semáforos.

## Capturas

Salida final («CIERRE DEL NIVEL») de cada nivel, con todas las comprobaciones en OK.

**Nivel 2 · synchronized**

![Nivel 2 en OK](capturas/nivel2_ok.png)

**Nivel 3 · Semáforos**

![Nivel 3 en OK](capturas/nivel3_ok.png)

**Nivel 4 · Monitor**

![Nivel 4 en OK](capturas/nivel4_ok.png)

## Respuestas a «Para pensar»

Los cambios de las preguntas los probé en copias del proyecto y no están en el código entregado.

### Nivel 1

**1. Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?**

No falla siempre, pero **no es correcto**. Sin el `dormir(5)` la comprobación de plazas salió OK en mis diez
ejecuciones, pero la caja no cuadró en varias (en `salir()` sigue el `dormir(10)` entre leer y escribir `recaudado`,
y dos coches se pisan el pago). El `dormir(5)` no crea el error: solo **ensancha la ventana** entre
`if (libres > 0)` y `libres--`. Sin él la ventana es de nanosegundos, así que el fallo es raro, pero sigue
existiendo. Que no falle en diez ejecuciones no demuestra que esté bien; la caja, que sí falló, prueba que la
carrera sigue ahí. (Con el `dormir(5)` puesto, mi ejecución del nivel 1 metió a los 8 coches en 3 plazas.)

**2. Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?**

No se arregla nada: sigue saliendo `ERROR` en las plazas y en la caja. `libres--` ya es leer, restar y escribir (tres
pasos, no atómico), y `libres = libres - 1` es lo mismo escrito de otra manera. Además el fallo no está en la resta,
sino **antes**: entre comprobar `libres > 0` y actuar, dos coches han visto «queda 1» y los dos entran. En mi
ejecución del nivel 1 el panel llegó a marcar `Libres: -5` y la caja recaudó 10 € en vez de 16 €. Solo se arregla
haciendo que comprobar y actuar sean una sola sección crítica.

### Nivel 2

**3. `entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?**

Que el valor ya no sea el de «cuando yo entré», porque entre que `entrar()` termina y el coche llama a `getLibres()`
otros coches entran o salen. Cada llamada es segura por separado (los getters son `synchronized`), pero la pareja
«entrar + leer» no es atómica. Al probarlo con una copia, a veces un coche recibía `2` de `entrar()` y al leer
después con `getLibres()` veía `0`. El dato debe calcularse dentro de la misma sección crítica que la acción.

**4. Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?**

Falla **«La caja cuadra»**. `salir()` hace leer `recaudado`, dormir y escribir, y sin cerrojo dos coches que salen a la
vez pueden leer el mismo total y uno de los pagos se pierde. No falla en todas las ejecuciones, solo en algunas.
También corren riesgo `dentro--` y `libres++`, que tampoco son atómicos. La lección es que la exclusión mutua solo
funciona si **todos** los accesos al estado compartido usan el mismo cerrojo: que `entrar()` esté protegido no sirve
de nada si `salir()` lo ignora.

### Nivel 3

**5. Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?**

En mis ejecuciones los coches que esperaban (4, 5, 6 y 7) siguieron entrando en orden. Lo que variaba era el orden
de los tres primeros, pero eso también ocurre con el semáforo justo: son coches que consiguen permiso casi a la vez y
el orden de las líneas del log no es el orden real. Así que **no vi diferencia**, pero sin `true` no hay garantía: un
coche que llega justo cuando se libera una plaza puede «colarse» delante de los que llevan esperando. Con muchos
coches llegando continuamente, alguno podría esperar indefinidamente (**inanición**). El semáforo justo evita eso a
cambio de algo de rendimiento.

**6. Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?**

Cuando ocurre una excepción (o una interrupción) entre `acquire()` y `release()`: el `release()` no se ejecuta y la
plaza se pierde para siempre. Con el código actual funciona porque en el camino normal no falla nada. Lo probé
forzando un fallo en un coche mientras estaba aparcado: con el `release()` fuera del `finally`, al cerrar salió
`ERROR  Al cerrar, el semáforo tiene sus 3 permisos` (quedaban 2: el parking «encoge»); con el `release()` en el
`finally`, los 3 permisos se recuperaron. Si fallan suficientes coches, el parking se queda sin plazas y los demás
esperan para siempre.

**7. ¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?**

- **`Semaphore(2)`:** dejaría pagar a dos conductores a la vez, así que el cajero ya no es de uso exclusivo. Medí el
  máximo de conductores en el cajero a la vez: con `Semaphore(1)` siempre fue 1; con `Semaphore(2)` llegó a 2. La
  caja seguiría cuadrando, porque `Caja` es `synchronized`, pero ya no se cumple «un único cajero».
- **`Semaphore(0)`:** no hay ningún permiso y nadie los crea (el `release()` está después del `acquire()`), así que el
  primer coche que llega al cajero se bloquea para siempre. Los coches 1, 2 y 3 se quedan dentro sin devolver su
  plaza, los coches 4 a 7 esperan plaza eternamente y el coche 8 se va a los 400 ms. El programa nunca llega a
  imprimir el cierre: es un **bloqueo permanente**.

### Nivel 4

**8. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?**

El que espera plaza está en **WAIT** (`WAITING`) y el aparcado en **TWAIT** (`TIMED_WAITING`). En una línea de mi
ejecución: `LIBRES 0 | C1=TWAIT C2=TWAIT C3=TWAIT C4=WAIT C5=WAIT C6=WAIT C7=WAIT C8=WAIT`: tres coches aparcados
(TWAIT) y cinco esperando (WAIT). No son iguales porque el motivo de la espera es distinto: el aparcado está en
`Util.dormir(...)` (`Thread.sleep`), una espera **con tiempo** que termina sola; el que espera plaza ha llamado a
`wait()` **sin tiempo** y solo despierta cuando otro hilo cambie la condición y avise con `notifyAll()`.

**9. Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?**

En programas donde en el mismo monitor esperan hilos por **condiciones distintas**, como el productor-consumidor con
un buffer limitado: los productores esperan «hay sitio» y los consumidores «hay elemento». `notify()` despierta a un
solo hilo cualquiera; si despierta a uno que no puede avanzar (por ejemplo, un productor cuando el buffer sigue
lleno), ese hilo vuelve a dormirse, el aviso se pierde y puede que todos queden dormidos y el programa se cuelgue. En
el parking funciona porque todos los que esperan quieren lo mismo (una plaza).

**10. Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.**

Falla **«Nunca hubo más coches que plazas»** (el máximo supera 3/3, y el panel muestra `Libres` negativos).
Secuencia típica:

1. Entran tres coches (por ejemplo Coche-3, Coche-2 y Coche-1): `libres = 0`. Los coches 4, 5, 6, 7 y 8 llegan, ven
   `libres == 0` y hacen `wait()`.
2. Coche-2 sale: `libres = 1` y `notifyAll()` despierta a **los cinco**.
3. Coche-5 consigue el cerrojo primero, sale del `wait()` y entra: `libres = 0`.
4. Coche-6 consigue el cerrojo después. Con `if`, la condición solo se comprobó **antes** de dormir, así que no
   vuelve a mirar y hace `libres--`: `libres = -1`. Lo mismo hacen Coche-7, Coche-8 y Coche-4.
5. Resultado: más coches «dentro» que plazas.

Con `while`, Coche-6 volvería a comprobar `libres == 0`, vería que ya no hay plaza y se dormiría otra vez. Despertar
no significa que la condición se cumpla: hay que volver a comprobarla.

## Uso de IA
He consultado alguna que otra cosa en el notebook.
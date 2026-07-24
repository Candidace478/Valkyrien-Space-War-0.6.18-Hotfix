====================================================
Valkyrien Space War 0.6.18 - Unofficial Hotfix
====================================================

Parche comunitario no oficial.

Autor original del mod:
Shao

Este parche no es una versión oficial ni una continuación
del proyecto original.

----------------------------------------------------
Problema corregido
----------------------------------------------------

Al utilizar asientos del mod podía ocurrir un crash:

java.lang.ArrayIndexOutOfBoundsException:
Index 3600 out of bounds for length 3600

El error ocurría dentro de:

net.shao.valkyrien_space_war.function.util.ModMathUtil

en la función:

fastTan()

El problema era causado porque las tablas trigonométricas
del mod tienen 3600 posiciones, pero en ciertos casos
el código intentaba acceder a la posición 3600,
la cual no existe.

----------------------------------------------------
Cambios realizados
----------------------------------------------------

Se añadieron comprobaciones de límite en:

- fastSin()
- fastCos()
- fastTan()

Ahora los índices fuera del rango son corregidos para
evitar el cierre inesperado del juego.

----------------------------------------------------
Compatibilidad
----------------------------------------------------

Minecraft:
1.20.1

Loader:
Forge

Versión del mod:
Valkyrien Space War 0.6.18

----------------------------------------------------
Créditos
----------------------------------------------------

Créditos al creador original:
Shao

Parche realizado por:
Acolite

Asistencia técnica para análisis del crash:
ChatGPT (OpenAI)

----------------------------------------------------
Aviso
----------------------------------------------------

Este archivo se distribuye gratuitamente para ayudar a
la comunidad a seguir disfrutando Valkyrien Space War.

Si el autor original desea contactar sobre este parche,
se respetará su decisión sobre el proyecto.

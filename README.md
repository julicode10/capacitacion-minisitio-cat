# Capacitación CMS CAT

Presentación interactiva para capacitar al equipo que administra el sitio de la Red Colegios Amigos del Turismo (CAT): cómo crear, revisar, publicar y administrar contenido en el CMS.

Son 44 diapositivas en 13 módulos, con una duración prevista de 115 minutos.

## Cómo abrirla

Abra `Presentacion_Capacitacion_CMS_CAT_v1.2.html` en un navegador actualizado. No requiere instalación ni internet: estilos, código e imágenes van dentro del archivo.

Las demostraciones en vivo sí requieren acceso al CMS.

## Controles

| Acción | Control |
| --- | --- |
| Avanzar | `→` `↓` `Av Pág` `Espacio`, o deslizar a la izquierda |
| Retroceder | `←` `↑` `Re Pág` `Mayús + Espacio`, o deslizar a la derecha |
| Primera / última diapositiva | `Inicio` / `Fin` |
| Pantalla completa | `F` |
| Ir a un tema | Botón «Índice» |
| Ampliar una captura | Clic en la imagen |

Para enlazar una diapositiva, agregue su número al final de la dirección: `…v1.2.html#12`.

Para obtener un PDF, use Imprimir › Guardar como PDF en el navegador.

## Módulos

| N.º | Módulo | Duración |
| --- | --- | --- |
| 1 | Apertura | 4 min |
| 2 | Recorrido por el sitio público | 9 min |
| 3 | Ingreso, panel y Ayuda | 7 min |
| 4 | Usuarios y roles | 9 min |
| 5 | Medios | 5 min |
| 6 | Noticia de principio a fin | 19 min |
| 7 | Eventos y demás contenido editorial | 8 min |
| 8 | Páginas por bloques | 11 min |
| 9 | Catálogos: Caja de herramientas, Estrategias y Red CAT | 10 min |
| 10 | Configuración del sitio | 6 min |
| 11 | Página de mantenimiento | 7 min |
| 12 | Asistentes de IA con MCP | 12 min |
| 13 | Limpieza, repaso y cierre | 8 min |

Incluye un simulador del flujo de revisión, un cuestionario de repaso, un ejercicio guiado para hacer en pareja y una lista de problemas frecuentes. El avance en ellos no se guarda: se pierde al recargar la página.

## Antes de la sesión

- Tenga a mano cuentas de prueba con los roles Editor, Revisor y Administrador.
- Para el módulo 12, tenga listos una llave MCP y un asistente compatible.
- Escriba «PRUEBA» en todo lo que cree en vivo y bórrelo al final.
- Al terminar el módulo 11, desactive el modo mantenimiento: el sitio no se reabre solo.

## Cómo editarla

Todo está en el archivo HTML:

- **Diapositivas:** cada una es un `<section class="s">`. `data-t` es su título en el índice; en las portadas de módulo, `data-m` es la duración.
- **Imágenes:** están en el objeto `IMGS`, como WebP en base64, y se usan con `data-i="clave"`.
- **Contenido interactivo:** está en el script, al final: `G` (pestañas con captura), `R` (roles), `ST` y `T` (simulador), `L` (ejercicio) y `Q` (cuestionario).

La numeración de las diapositivas y el índice se generan solos. El número de cada módulo se escribe a mano en su portada.

## Documento relacionado

Manual de Usuario del Panel Administrativo (CAT-CMS-MU-001). No está en este repositorio.

# LotM - Beyonder Pathways

<!-- langbar -->
[한국어](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Español (Latinoamérica)** · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md)
<!-- /langbar -->

**Nexus Mods**: https://www.nexusmods.com/baldursgate3/mods/27466 · **Issues**: [BG3ModProject_LOTM-Beyonder-Pathways/issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) · **Discussions**: [BG3ModProject_LOTM-Beyonder-Pathways/discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)

> **Mod no oficial creado por fans.** Sin relación con los titulares de derechos de 诡秘之主 (*Lord of the Mysteries*, autor 爱潜水的乌贼, China Literature). Se distribuye gratis y sin fines comerciales (es una descripción de cómo se comparte, no una condición de licencia).

Añade a Baldur's Gate 3 los 22 caminos Beyonder de *Lord of the Mysteries*. Cualquier clase puede preparar y beber una poción para convertirse en Beyonder y subir de la secuencia 9 a la 3.

- Pociones: fórmula + ingrediente principal (o Característica de Beyonder) + ingrediente auxiliar → prepárala en la pantalla de alquimia → bébela
- Ascenso: digiere la poción actual (descansos largos, usar habilidades del camino) y luego bebe la poción de la siguiente secuencia
- Espiritualidad (recurso de habilidades), cordura y locura, cambios corporales de cada camino, libros por todo el mundo (las reglas se explican dentro del mundo)
- Beyonders entre los enemigos originales: 15 jefes son Beyonders fijos. En los grupos de facción, el líder (el de mayor nivel) siempre es Beyonder y el 10 % del resto también (fijo por enemigo). Los líderes de nivel 17+ llegan hasta la secuencia 4
- Seis tiendas de ingredientes: el comerciante de la entrada de la Arboleda Esmeralda y el alquimista de la colonia de miconidos (secuencias 9–8), la intendente arpista de la Posada La Última Luz y Araj en las Torres de Alzaluna (7–6), el Hacha Danzante de Danthelon y Artículos de Hechicería (5–3) venden ingredientes principales y auxiliares (las fórmulas no se venden)
- Los Beyonders derrotados dejan su Característica de Beyonder; lanza Hablar con los muertos sobre el cadáver para aprender la fórmula de esa secuencia
- Crecimiento de habilidades: todas las habilidades de camino mejoran un poco por nivel (daño +1 cada 2 niveles) y mucho con cada nueva secuencia (daño extra, +1 turno de duración, +1 a la CD). Una «↑» en la descripción indica que el valor sube desde el inicial
- Taller místico: los Artesanos del camino del Sabio (secuencia 6) reciben una Caja del taller místico (la intendente arpista del acto 2 también la vende). Pon ingredientes y un objeto base y usa Activar taller para fabricar una receta que coincida (amuleto, material ritual, equipo del camino o artefacto sellado); los materiales sobrantes se quedan
- **Wiki**: [Español (Latinoamérica)](wiki/es-419/Home.md) y otros 9 idiomas — caminos, secuencias, ingredientes y tiendas, habilidades, enemigos Beyonder, ubicación de artefactos sellados y documentos (**spoilers**)

## Aviso de spoilers
Los nombres de caminos y secuencias, los ingredientes, los artefactos sellados y los textos de los libros vienen directamente de la novela. Si aún la estás leyendo, los nombres de las secuencias altas (5–3) y las páginas de `wiki/` contienen trama avanzada. Algunos jefes originales llevan Características de Beyonder, así que también se revelan partes de la historia de Baldur's Gate 3.

## Requisitos
- **Para un jugador.** El multijugador no se ha probado.

| Tipo | Nombre | Motivo |
|---|---|---|
| Obligatorio | [BG3 Script Extender](https://github.com/Norbyte/bg3se) v20+ | Reglas básicas: efectos de las pociones (otorgar habilidades), locura, pagar habilidades con PG o cordura |
| Obligatorio | [ImprovedUI](https://www.nexusmods.com/baldursgate3/mods/366) (para el parche 8, una versión compatible o un fork) | Iconos del mod, como los de trasfondo en la creación de personaje. Sin él aparecen en blanco |
| Compatible (opcional) | UnlockLevelCurve - Level 13-20 | Permite alcanzar los niveles recomendados (14/17/20) de las secuencias altas (5/4/3) |

- UnlockLevelCurve no es una dependencia. Sin él puedes beber cualquier secuencia, pero hacerlo por debajo del nivel recomendado aumenta el riesgo de perder el control. Orden de carga juntos: UnlockLevelCurve → este mod.

### Sin Script Extender
El juego arranca, pero casi todo el mod deja de funcionar.
- Beber una poción no otorga habilidades (no te conviertes en Beyonder)
- No aparecen los menús de elección dentro del trasfondo (Profesión de fe, Despertar, Unirse a una reunión, etc.)
- No se puede pagar con PG o cordura cuando falta Espiritualidad: el coste solo se muestra y se descuenta, y sin suficiente no puedes lanzar
- Las invocaciones no reservan Espiritualidad
- La Caja del taller místico no funciona (no hay fabricación)
- La locura a largo plazo solo añade una etapa en orden fijo; no empeora ni hay locura permanente
- Los libros no aparecen en el mundo (solo comerciantes)
- Los enemigos originales no se vuelven Beyonder y Hablar con los muertos no revela fórmulas

## Instalación
- **Gestor de mods (recomendado)**: descárgalo desde el gestor de mods del juego (mod.io) o BG3 Mod Manager y actívalo.
- **Manual**: coloca `LotM_BeyonderPathways.pak` en `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods` y actívalo en un gestor de mods.
- Se recomienda empezar una partida nueva.

## Desinstalación · compatibilidad de partidas
- Quitar el mod a mitad de partida puede romper partidas guardadas que aún contengan sus habilidades, estados u objetos, o hacer que se queden colgadas al cargar. Quítalo solo para partidas nuevas.
- Si cambia el nombre de la carpeta del mod (`MOD_FOLDER`), cambia el UUID del mod y **las partidas anteriores dejan de funcionar.** En esta versión cambió de `SeerPathway` a `LotM_BeyonderPathways`, así que no se pueden usar partidas de versiones de prueba antiguas.
- Cierra el juego con Salir del juego en el menú. Forzar el cierre puede bloquear el menú principal o desactivar mods en el siguiente arranque.

## Idiomas
- Texto del juego: coreano (original), inglés, chino simplificado, chino tradicional, ruso, español, español latinoamericano, portugués de Brasil, alemán, francés. Las traducciones se hicieron con IA y se cotejaron con la terminología oficial de BG3, pero no las han revisado hablantes nativos.
- Los demás idiomas de BG3 (italiano, polaco, japonés, turco, ucraniano) muestran inglés. Una línea sin traducir se muestra en este orden: ese idioma → idioma cercano (español latinoamericano → español, tradicional → simplificado) → inglés → coreano.
- Las notificaciones de Script Extender usan los mismos archivos de texto, así que siguen las traducciones nuevas.

## Sustitución de interfaz · conflictos con otros mods
Para añadir la categoría «Pociones Beyonder» a la pantalla de alquimia, el mod sustituye por completo 2 archivos de interfaz originales:
- `Public/Game/GUI/Library/CharacterSheetTemplates_k.xaml`
- `Mods/MainUI/GUI/Pages/AlchemyPanel_c.xaml`

Con mods de interfaz que cambien los mismos archivos (rediseños de la hoja de personaje o de la alquimia), solo se aplica el archivo del mod que vaya después en el orden de carga. Si este mod va después, desaparecen los cambios del otro en esas pantallas; si va antes, no se ve la categoría «Pociones Beyonder» (las pociones se pueden seguir preparando desde la lista «Pociones»). Los archivos de interfaz se generan a partir de la versión del juego extraída al compilar, así que una actualización que cambie esas pantallas puede obligar a extraer y compilar de nuevo.

## Problemas conocidos
- Varias notificaciones simultáneas aparecen de una en una, cada 4,5 segundos (evita que se congele la ventana de notificaciones del juego).
- Sin Script Extender no se pueden conseguir los materiales de artefactos sellados (Características de secuencia 5). Se añadirán más fuentes de curiosidades y artefactos sellados.
- No hay introducción dentro del juego (objetos iniciales o tutorial). Este README y los libros del mundo hacen de guía.
- Si el juego se cierra de golpe, adjunta al informe de error `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Script Extender\LotM_trace_prev.txt` (el registro del mod justo antes del cierre, creado en el siguiente arranque). Solo existe con Script Extender.

## Comentarios · reportar errores
- Errores, sugerencias, correcciones de traducción: [GitHub Issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) — elige un formulario y te pedirá lo necesario
- Preguntas y opiniones libres: [GitHub Discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)
- Si el juego se cerró de golpe, adjunta `LotM_trace_prev.txt` (ver Problemas conocidos).
- También puedes dejar un comentario en la página de Nexus.

Puedes escribir en cualquier idioma. Todo se lee al preparar la siguiente versión, y la decisión y el resultado quedan anotados en el issue.

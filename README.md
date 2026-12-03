# WildTrace

WildTrace es un addon para **World of Warcraft: Wrath of the Lich King 3.3.5a**. Integra un catálogo de criaturas raras de mundo abierto, un registro de caza por personaje, marcadores en el mapa del mundo y un visor de modelos 3D. El cliente ejecuta el addon en Lua mediante la interfaz `30300`. El manifiesto define el orden de carga y es la fuente del número de versión que muestra el addon. [WildTrace.toc](WildTrace/WildTrace.toc)

## Alcance y fuente del catálogo

El catálogo incluye criaturas raras y élites raras de mundo abierto. La fuente de referencia para revisar sus datos y ubicaciones es Wowhead WotLK en español.

| Continente | Criaturas únicas | Zonas |
| --- | ---: | ---: |
| Reinos del Este | 173 | 23 |
| Kalimdor | 165 | 18 |
| Terrallende | 21 | 7 |
| Rasganorte | 27 | 8 |
| **Total** | **386** | **56** |

Las planillas de trabajo permiten revisar los datos por continente. El addon carga el catálogo distribuido en archivos Lua por zona. Cada archivo identifica la zona con una clave interna, su continente, el identificador de área del mapa y el nombre del mapa del cliente. Las zonas se incorporan a través de `WT.RegisterZone` y cada archivo nuevo se añade al manifiesto. [Datos por zona](WildTrace/Data)

## Decisiones del catálogo

- **Identidad por ID.** Cada criatura usa la clave `NPC-<ID>`, basada en su ID de criatura. Si aparece en más de una zona, cada zona incluye su ficha y sus propios puntos. Todas sus fichas comparten ID, retrato y estado de caza. Narillasanz (`NPC-2447`) aparece en Alterac y Trabalomas. El Hilador de terror (`NPC-32475`) aparece en Zul’Drak y Las Cumbres Tormentosas.
- **Coordenadas por zona.** El campo `locations` contiene pares X/Y en la escala del mapa de 0 a 100. Los puntos se interpretan en el mapa de su zona. Al pasar el cursor sobre un marcador se muestra la ubicación de ese punto y el total de posiciones registradas.
- **Ficha y descripción.** La ficha guarda `name`, `englishName`, `level`, `kind`, `creatureType` y `creatureSubtype`. La domesticación se expresa con `tameable` y, cuando corresponde, `petFamily` y `exotic`. El campo `notes` contiene una entrada de bestiario que presenta a la criatura, su entorno y su comportamiento, con historia cuando existe respaldo. Las bestias con condiciones especiales de domesticación llevan un párrafo adicional con el requisito concreto.
- **Localización.** El addon usa el nombre español de la criatura en clientes `esES` y `esMX`, y el alias inglés en los demás. Para continentes y zonas toma el nombre del cliente cuando está disponible y usa el nombre definido en el catálogo como respaldo. La búsqueda admite ambos nombres de criatura.

## Estructura del addon

| Ruta | Responsabilidad |
| --- | --- |
| [`WildTrace.toc`](WildTrace/WildTrace.toc) | Compatibilidad, versión, variables guardadas y orden de carga. |
| [`Core/`](WildTrace/Core) | Inicialización, registro de zonas, localización, persistencia, marcas de caza y comprobación de modelos en caché. |
| [`Data/`](WildTrace/Data) | Definiciones de continentes y zonas, fichas de criaturas, coordenadas e índice de retratos. |
| [`UI/`](WildTrace/UI) | Registro, fichas, búsqueda, filtros, mapa, minimapa, tooltips y visor 3D. |
| [`Textures/`](WildTrace/Textures) | Recursos gráficos del registro, el mapa, el visor 3D y los retratos. |

## Retratos y modelos 3D

Los retratos se guardan como **TGA de 256 × 256, RGBA de 32 bits y sin compresión**. Se nombran `NPC-<ID>.tga` y se organizan en `Textures/Portraits/<Continente>/<Zona>/`. Por ejemplo, Antilos usa `Textures/Portraits/Kalimdor/Azshara/NPC-6648.tga`. El índice asocia cada ID a la carpeta física de su retrato, de modo que la lista y la ficha puedan cargar la misma imagen. Al incorporar o mover un retrato, actualiza su ubicación en el índice. [Índice de retratos](WildTrace/Data/Portraits.lua)

El visor usa un `PlayerModel` del cliente. El modelo se muestra cuando la criatura está marcada como cazada y su apariencia está disponible en la caché de WoW. WildTrace comprueba esa disponibilidad al entrar al mundo y durante la exploración. [Visor 3D](WildTrace/UI/ModelPreview.lua) · [Comprobación de modelos](WildTrace/Core/ModelScanner.lua)

El cliente de WoW 3.3.5a se encarga de renderizar los modelos y sus texturas. Algunos modelos 3D pueden verse en blanco debido a una limitación de visualización del cliente.

## Mapa y persistencia

- El mapa muestra las ubicaciones registradas de la zona abierta. Sus filtros controlan la visibilidad de los iconos, las criaturas pendientes y las cazadas. Los marcadores sirven para orientar la búsqueda según el catálogo. [Mapa](WildTrace/UI/Map.lua)
- Marcar o quitar una caza es una acción manual. `WildTraceCharacterDB` guarda las marcas por personaje y por ID. `WildTraceDB` guarda las opciones de visualización del mapa a nivel de cuenta. [Variables guardadas](WildTrace/Core/SavedVariables.lua) · [Registro de caza](WildTrace/Core/Tracker.lua)

## Instalación y revisión local

1. Copia la carpeta `WildTrace/` a `Interface/AddOns/` de un cliente WoW 3.3.5a. La ruta final debe ser `Interface/AddOns/WildTrace/WildTrace.toc`. Respeta las mayúsculas y minúsculas de los nombres.
2. Habilita WildTrace en la lista de addons y abre el registro con `/wt` o con el botón del minimapa. Usa `/wt zona` para consultar la zona detectada por el registro.
3. Al revisar cambios, comprueba en juego la carga del registro, las zonas de los cuatro continentes, los retratos en lista y ficha, los marcadores de cada mapa y la persistencia de las marcas tras recargar la interfaz.

El historial de versiones y los cambios pendientes de publicación se registran en el [changelog](CHANGELOG.md).

## Créditos y licencias

El código original se distribuye bajo **0BSD**. Los aportes gráficos originales se comparten bajo **CC0 1.0** en el alcance de los derechos que el proyecto puede conceder. Los personajes, nombres, diseños y recursos de Warcraft pertenecen a sus titulares. La procedencia de los retratos y de las texturas de terceros se documenta en los créditos. [Licencia del código](LICENSE) · [Licencia de recursos gráficos](LICENSE-ASSETS.md) · [Créditos](CREDITS.md)

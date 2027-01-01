# StudioLive 64 Plugin en español

**PreSonus StudioLive 64S** · [English](../README.md) · [Beta comunitaria 0.2.0](https://github.com/solracnyc/studiolive-64s-plugin/releases/tag/v0.2.0)

**¿Se mueven los medidores pero no se oye nada?** Pregunta cómo ajustar micrófonos y monitores, mejorar las voces y el audio de la transmisión, grabar ensayos o guardar tu mezcla. Respuestas en español o inglés, con fuentes.

## Cómo empezar

**Toca el icono de copiar y pega el mensaje en el chat de tu asistente de IA.**

```text
Ayúdame a instalar
este plugin de IA.
Pregúntame qué app y
qué dispositivo uso.
Usa la guía y dame
un paso a la vez.

https://github.com/solracnyc/studiolive-64s-plugin
```

<details>
<summary><strong>Instalar por tu cuenta o actualizar</strong></summary>

Las guías con capturas están en inglés. Para actualizar una copia que subiste a ChatGPT o Claude, busca **Upload new version** en la guía de tu aplicación.

En ChatGPT, los planes Free y Go permiten buscar complementos, pero no ejecutar esta habilidad.

- **ChatGPT** · [Comprueba el acceso de tu cuenta](https://help.openai.com/en/articles/20001497-troubleshooting-plugins-and-apps-in-chatgpt). En una computadora, [descarga el ZIP de ChatGPT](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.2.0/StudioLive-64-Plugin-ChatGPT.zip) y déjalo comprimido. En [Plugins](https://chatgpt.com/plugins), elige **Add → Upload plugin archive**, selecciona el ZIP y pulsa **Add plugin → Connect**. [Ver las capturas](ChatGPT.md#web-setup) · [Usar el teléfono después](ChatGPT.md#phone).
- **Claude** · En la [aplicación de escritorio](Claude-app.md#desktop-app), abre **Explore → Plugins → Add → Upload plugin**. Elige el [ZIP de Claude](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.2.0/StudioLive-64-Plugin-Claude-Code.zip) sin descomprimir y pulsa **Upload**. [Usar la versión web](Claude-app.md#claude-on-the-web).
- **Codex** · [Escritorio](Codex.md#desktop) o [Terminal](Codex.md#terminal).
- **Claude Code** · [Pestaña Code](Claude-app.md#desktop-app) o [Terminal](Other%20apps.md#claude-code).

[Otras aplicaciones compatibles](Other%20apps.md#another-app-that-accepts-agent-skills) · [Ayuda](../CONTRIBUTING.md#en-español) · [Qué probamos en la versión 0.2.0](Testing.md)

**¿Ayudas a alguien con la instalación?** Confirma qué aplicación y dispositivo usa. Utiliza solo la descarga y los pasos de la guía correspondiente. Deja que la persona apruebe los cambios en su cuenta. Ayúdala a seleccionar el complemento y comprobar la versión **0.2.0**. Abrir esta página por sí solo no lo instala.

</details>

## ¿Es tu consola?

[![Diagrama de la 64S. El modelo está a la derecha de la pantalla táctil. Los faders de canal están abajo. Abre la foto de PreSonus.](images/64s-controls-es.png)](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_frt_1_nr.png?v=1744353088&width=1445)

Busca **StudioLive 64S** a la derecha de la pantalla. Toca el dibujo del panel frontal o trasero para ver la foto de PreSonus.

**¿Dudas sobre un control?** Si tu chat acepta fotos, selecciona el complemento, adjunta una foto de cerca y pregunta «¿Para qué sirve?».

## Panel trasero

[![Diagrama del panel trasero de la 64S. Dos filas de entradas arriba y salidas Mix debajo. Abre la foto de PreSonus.](images/64s-rear-es.png)](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_bck_1_nr.png?v=1768296677&width=1445)

En la [64S](https://www.presonus.com/products/studiolive-64s-digital-console-mixer), la entrada **1** está arriba a la derecha. Las dos primeras filas tienen **32 entradas de micrófono o línea**. Debajo hay **16 salidas Mix**.

## Antes del próximo ensayo

Selecciona el complemento y pregunta **«¿Cómo preparo un micrófono para el ensayo?»** Toca el diagrama para ver la [prueba de sonido paso a paso](Iglesia.md#primera-prueba-de-sonido).

[![Una voz, tres mezclas. En este ejemplo, la voz llega a la sala por Main L/R, al monitor del cantante por una mezcla Aux y a la transmisión por USB. Abre la guía de la prueba de sonido.](images/64s-church-es.png)](Iglesia.md#primera-prueba-de-sonido)

**Subí el volumen de la voz en la sala. ¿Por qué sigue tan baja en mis audífonos?**

[Descarga el video de 26 segundos](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.2.0/StudioLive-64S-Monitors-ES.mp4) · MP4 sin audio, con texto en español · Menos de 1 MB

[Guía de monitores](Monitors.md#en-español) · [Voces más claras](Iglesia.md#voces-más-claras) · [Prueba de sonido virtual](Iglesia.md#prueba-de-sonido-virtual)

## Preguntas para probar

Indica dónde oyes el problema. El complemento no puede escuchar ni controlar tu consola. [El manual de la Serie III SE incluye la 64S](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=5).

<details>
<summary><strong>¿Pueden dos cantantes usar la misma reverberación y escucharla a distintos niveles?</strong></summary>

Sí. Si cada cantante tiene su propia mezcla de monitores, cada mezcla tiene su propio **retorno de efectos (FX Return)**. Así, uno puede escuchar más reverberación que el otro aunque compartan el mismo efecto.

[PreSonus Consolas StudioLive Serie III SE — Manual del propietario](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=39) · Sección 5.5.1, punto 5 · Página 39 del PDF, página impresa 35.

</details>

<details>
<summary><strong>Primera instalación · ¿La 64S tiene 64 entradas para conectar micrófonos?</strong></summary>

La 64S tiene **32 entradas físicas de micrófono o línea** y puede mezclar **64 canales de entrada** a la vez. Cuenta por separado las señales que llegan por red o USB y las que necesitan un conector en la consola.

[Manual de PreSonus, panel trasero de la 64S, §3.1.5, pág. 16 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=16) · [PreSonus sobre los canales de entrada (en inglés)](https://support.presonus.com/hc/en-us/articles/360062440371-StudioLive-Series-III-Can-my-StudioLive-utilize-all-64-USB-AVB-channels)

</details>

<details>
<summary><strong>Voces más claras · ¿Por qué la voz sigue sonando turbia en mis audífonos después de ecualizar el canal?</strong></summary>

En **Pre 1**, la mezcla de monitores recibe la voz antes de que pase por el ecualizador del canal. En **Pre 2** sí incluye esa ecualización. La mezcla de monitores también tiene su propio procesamiento y nivel de reverberación. Una buena pregunta para seguir es «¿Solo lo oye un cantante o la voz también suena turbia en la sala?».

[Manual de PreSonus, envíos auxiliares y monitores, §§5.2.1–5.2.2, pág. 33 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=33) · [Retornos de efectos, §5.5.1, pág. 39 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=39)

</details>

<details>
<summary><strong>Monitores · ¿Puedo oír la guitarra a la izquierda y dejarla al centro en la sala?</strong></summary>

Sí, si recibes ambos lados de una mezcla estéreo en los audífonos. Basta una entrada mono de guitarra. **Stereo Aux Pan** permite ubicarla en esa mezcla de forma independiente del **Pan** de la sala. El paneo mueve una señal mono a la izquierda o a la derecha. No puede recuperar los dos lados de una grabación estéreo.

[Manual de PreSonus, panorámica auxiliar estéreo, §6.7, punto 3, pág. 53 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=53) · [Panorámica del canal, §6.3, pág. 47 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=47) · [Manual de Universal Control de PreSonus, enlace estéreo, §6.4.1, pág. 22 del PDF](https://www.fmicassets.com/Damroot/Original/10134/UM_Universal-Control-for-StudioLive-Mixers_ES.pdf#page=22)

</details>

<details>
<summary><strong>Transmisión · ¿Por qué se oye la voz en la sala y no en la transmisión?</strong></summary>

La transmisión puede usar su propia mezcla. Pregunta qué mezcla recibe el micrófono, por qué salida se envía y qué entrada recibe la aplicación. El número del conector físico, el del canal y el de la entrada de la aplicación pueden ser distintos.

[Manual de PreSonus, enrutamiento, §12.3, pág. 112 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=112) · [Envíos USB, §12.3.4, pág. 115 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=115)

</details>

<details>
<summary><strong>Configuración · Veo mi proyecto en la computadora. ¿También está en la consola?</strong></summary>

Universal Control muestra una lista por ubicación. **Internal** en la ilustración del manual corresponde al dispositivo local. **Mixer** muestra los proyectos y las escenas de la consola conectada. Ver el nombre en la computadora no confirma que haya una copia en la consola. El **proyecto** guarda el enrutamiento y los modos de FlexMix. La **escena** guarda los ajustes de mezcla dentro del proyecto.

[Manual de Universal Control de PreSonus, ubicaciones, §11.1.1, pág. 36 del PDF](https://www.fmicassets.com/Damroot/Original/10134/UM_Universal-Control-for-StudioLive-Mixers_ES.pdf#page=36) · [Manual de PreSonus, proyectos y escenas, §9.6, pág. 88 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=88)

</details>

<details>
<summary><strong>Grabación · ¿Guardar una escena graba el audio? ¿Puedo grabar las 64 entradas en la tarjeta SD?</strong></summary>

Una escena guarda ajustes de mezcla. Para capturar el audio hace falta una sesión de grabación. La grabadora SD integrada admite **hasta 34 pistas**. La velocidad de la tarjeta puede limitar la cantidad de pistas que se pueden grabar de forma confiable.

[Manual de PreSonus, grabación y escenas, §§2.2.6–2.2.8, pág. 14 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=14) · [Grabación SD, §8.1, pág. 75 del PDF](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=75)

</details>

## Mantén tu guía al día

El complemento, el firmware y Universal Control se actualizan por separado. [Versiones y manuales](Updates.md#en-español) · [Descargas](https://github.com/solracnyc/studiolive-64s-plugin/releases) · [Actualizar el complemento](#cómo-empezar)

## Ayúdanos a mejorar la guía

[Informa de un problema o sugiere una pregunta](https://github.com/solracnyc/studiolive-64s-plugin/issues/new?template=feedback.yml) en español o inglés. Los comentarios son públicos. Evita compartir datos personales o archivos de la consola.

La IA puede equivocarse. Deja los ajustes en vivo en manos del responsable de sonido. En una emergencia, busca ayuda de inmediato.

Iglesias, voluntarios, escuelas y profesionales de audio pueden usar la guía gratis y adaptarla para capacitación interna. Incluye la licencia con las copias del equipo. Para la reventa o redistribución pública, consulta la [licencia en inglés](../LICENSE). Puedes compartir el enlace al proyecto.

Proyecto independiente de la comunidad. PreSonus y StudioLive son marcas de PreSonus Audio Electronics, Inc.

En inglés · [Modelos y resultados](Testing.md) · [Seguridad, privacidad y revisiones con IA](../SECURITY.md#security-reviews) · [Licencia de uso comunitario](../LICENSE)

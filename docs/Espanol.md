# StudioLive 64 Plugin en español

[Inicio en inglés](../README.md) · [Beta comunitaria v0.1.12](https://github.com/solracnyc/studiolive-64s-plugin/releases/tag/v0.1.12)

Esta guía es para quienes usan la **PreSonus StudioLive 64S**. Puedes preguntar en español, comparar funciones de la consola o pedir un cuestionario. El complemento le da a tu aplicación notas sobre la 64S y le pide que incluya un enlace a la fuente de PreSonus.

> **¿Pueden dos cantantes usar la misma reverberación y escucharla a distintos niveles?**
>
> Sí. Si cada cantante tiene su propia mezcla de monitores, cada mezcla tiene su propio **retorno de efectos (FX Return)**. Así, uno puede escuchar más reverberación que el otro aunque compartan el mismo efecto.
>
> [PreSonus Consolas StudioLive Serie III SE — Manual del propietario](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=39) · Sección 5.5.1, punto 5 · Página 39 del PDF, página impresa 35.

[El manual también incluye la 64S en la sección 1.2](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=5).

## Cómo empezar

Elige tu aplicación. Las guías de instalación, los botones y las capturas de pantalla están en inglés.

**Si usas ChatGPT**, [comprueba el acceso de tu cuenta](https://help.openai.com/en/articles/20001497-troubleshooting-plugins-and-apps-in-chatgpt) antes de descargar el archivo. Los planes Free y Go permiten buscar complementos, pero no ejecutar esta habilidad.

- **ChatGPT** · En una computadora, [descarga el ZIP de ChatGPT](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.12/StudioLive-64-Plugin-ChatGPT.zip) y déjalo comprimido. En [Plugins](https://chatgpt.com/plugins) selecciona **Add → Upload plugin archive**, elige el ZIP y pulsa **Add plugin → Connect**. [Ver las capturas](ChatGPT.md#web-setup) · [Usar el teléfono después](ChatGPT.md#phone).
- **Codex** · [Aplicación de escritorio](Codex.md#desktop) · [Terminal](Codex.md#terminal).
- **Claude** · En la [aplicación de escritorio](Claude-app.md#desktop-app), abre **Explore → Plugins → Add → Upload plugin**. Elige el [ZIP de Claude](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.12/StudioLive-64-Plugin-Claude-Code.zip) sin descomprimir y pulsa **Upload**. [Usar la versión web](Claude-app.md#claude-on-the-web).
- **Claude Code** · [Pestaña Code](Claude-app.md#desktop-app) · [Terminal](Other%20apps.md#claude-code).

En un chat nuevo, selecciona el complemento antes de cada pregunta. En ChatGPT escribe `@` y busca **StudioLive 64 Plugin**. En Claude escribe `/` y elige **ask** de **Studiolive 64**. En Codex y Claude Code sigue las instrucciones de tu guía.

Primero pregunta **«Lee primero el archivo de la habilidad seleccionada. ¿Qué versión del complemento estoy usando?»**. Si ves **0.1.12**, prueba con **«¿Se puede usar FlexMix 13 como matriz en la 64S?»**.

La respuesta es **no**. En la 64S, solo los FlexMix del 17 al 32 permiten el modo Matrix. [Consulta la sección 5.4 del manual de PreSonus](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_ES.pdf#page=38) en la página 38 del PDF, página impresa 34.

## Ayúdanos a mejorar la guía

Si la versión no coincide, falta una fuente o algo no queda claro, [abre un ticket en GitHub](https://github.com/solracnyc/studiolive-64s-plugin/issues/new?template=feedback.yml) en español. Los comentarios son públicos. Evita compartir datos personales o archivos de la consola.

El complemento no tiene acceso a la consola y la IA puede equivocarse. Deja los ajustes en vivo en manos del responsable de sonido. En una emergencia, busca ayuda de inmediato.

Proyecto independiente de la comunidad. [Seguridad y privacidad](../SECURITY.md) · [Condiciones de la beta](../LICENSE)

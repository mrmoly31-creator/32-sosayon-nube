# 32 Sosayon · Nube
App web instalable (PWA) para Windows, Linux y Android desde un navegador compatible. No es APK
nativa, no es ChatGPT ni integra las llamadas de Dot. Usa Qwen 3 alojado por Cloudflare, no copia
ni sustituye los pesos de 32 Sosayon local.
Incluye chat con memoria de sesión, seis asistentes de texto, comparación manual de dos modelos,
dictado solo donde el navegador ofrece reconocimiento local y lectura con una voz local disponible.
Cachar la interfaz no significa que responda sin internet. No genera imágenes o video; solo prepara
prompts y guiones.

## Desplegar en un Worker separado
El proyecto no incluye llaves. Con una sesión autorizada de Wrangler:
1. Usa tu cuenta y conserva el plan gratuito si no quieres consumo facturable.
2. Configura SOSYME_ACCESS_CODE como secreto, con 32 caracteres o más. Por ejemplo:
   `npx wrangler secret put SOSYME_ACCESS_CODE` (puede crear el Worker si no existe).
3. Desde la carpeta del proyecto, `npx wrangler deploy`.
4. Verifica `/health` y una consulta autorizada. No reutilices una clave de otro servicio.
No pegues la clave en HTML, un commit ni esta conversación. La clave se mantiene solo en memoria
de la pestaña. El Worker retorna error de cuota; nunca salta a otro proveedor. El límite por minuto
es una protección ligera por proceso, no una garantía global de consumo; conserva acceso privado.

## Pruebas
`node --test worker.test.mjs`. La prueba local usa un simulador de Workers AI y no gasta cuota.

El Worker es autónomo: HTML, JavaScript, CSS e íconos vienen incluidos en el archivo desplegable.
El ZIP contiene esos archivos web por separado para editar.

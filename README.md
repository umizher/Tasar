# ⚖️ Tasador

Web app para **tasar coleccionables por foto** desde el móvil: tarjetas deportivas, TCG (Pokémon, Magic, Yu-Gi-Oh…), stickers Panini y más.

Haces una foto → la app identifica el artículo (nombre, año, set, número, variante, condición visual) → busca precios de venta recientes en la web (eBay vendidos, 130point) → te muestra una tarjeta tipo *slab* con el **rango de valor estimado** y una recomendación: vender individual, vender en lote, mandar a gradear o guardar.

## Cómo funciona

- Es un **único archivo estático** (`index.html`), sin servidor ni base de datos. No se guarda nada fuera de tu navegador.
- Usa la **API de Anthropic (Claude)** directamente desde tu navegador, en dos pasos:
  1. **Identificación**: se envía la foto al modelo con visión y devuelve un JSON con los datos del coleccionable.
  2. **Tasación**: una segunda llamada con la herramienta de búsqueda web (`web_search`) consulta ventas recientes y devuelve el rango de valor y la recomendación.
- **Modelos**: por defecto usa el modo económico (Haiku). En ajustes puedes elegir Sonnet u Opus, y en cualquier resultado puedes pulsar *"Volver a tasar con modelo premium"* para repetir la tasación con Opus sin volver a fotografiar.
- **Extras**: foto del reverso opcional (mejora la identificación), enlaces para verificar los precios con tus propios ojos en eBay y 130point, e historial local de tasaciones con el total de tu colección.

## ¿Y sin API key?

La app también funciona **sin clave**: en la sección **"🔎 Buscar comparables"** escribes la descripción del artículo (jugador o personaje, año, set y número — mejor en inglés) y la app te abre las búsquedas de **ventas reales** en eBay (vendidos), 130point y Cardmarket para que compares precios tú mismo. Lo que sí requiere API key es la tasación automática por foto con IA.

## 🔑 La API key

1. Crea una cuenta en [console.anthropic.com](https://console.anthropic.com) y añade algo de saldo (cada tasación cuesta céntimos).
2. En **API Keys**, crea una clave (`sk-ant-...`).
3. Pégala en la pantalla de configuración de la app.

**Seguridad:**

- La clave se guarda **solo en el `localStorage` de tu navegador** y únicamente se envía a `api.anthropic.com`. Nunca está en el código ni en este repositorio.
- No introduzcas tu clave en ordenadores compartidos o públicos. Puedes cambiarla o borrarla en cualquier momento desde ⚙️ Ajustes.
- Si crees que tu clave se ha filtrado, revócala en la consola de Anthropic y crea una nueva.

## 🚀 Publicar en GitHub Pages

1. Asegúrate de que `index.html` está en la rama `main` (mergea esta rama si hace falta).
2. En GitHub, entra en el repositorio → **Settings** → **Pages** (menú lateral izquierdo).
3. En **Build and deployment** → **Source**, elige **"Deploy from a branch"**.
4. En **Branch**, selecciona `main` y la carpeta **`/ (root)`**. Pulsa **Save**.
5. Espera 1–2 minutos. Tu app quedará publicada en:

   ```
   https://<tu-usuario>.github.io/Tasar/
   ```

6. Abre esa URL en el iPhone y usa **Compartir → Añadir a pantalla de inicio**: gracias al manifest y al icono incluidos, se instala como una app de verdad (icono dorado propio y a pantalla completa, sin barra de Safari).

## Consejos para una buena tasación

- Foto con buena luz, enfocada y con el artículo ocupando casi todo el encuadre.
- Añade la foto del reverso cuando el número o el set estén detrás.
- La condición es una **estimación visual por foto**: para vender piezas valiosas, verifica los comparables con los enlaces de eBay/130point que aparecen en cada resultado.

## Aviso

Las tasaciones son estimaciones generadas por IA a partir de datos públicos de ventas y pueden contener errores. No constituyen asesoramiento financiero ni una tasación profesional.

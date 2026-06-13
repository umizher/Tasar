# 🔬 Pre-Grader

Web app de **pre-tasación de gradeo de tarjetas coleccionables** (deportivas y TCG) desde el móvil.

Haces una foto del frente (y opcionalmente del reverso) → la IA actúa como **tasador profesional** aplicando los mismos **4 criterios que usan PSA y Beckett** → te devuelve **subgrados**, un **grado estimado** y un **veredicto** de si vale la pena pagar por mandarla a gradear.

## Los 4 criterios

1. **Centrado** — proporción de los bordes. PSA 10 = 55/45 frente y 75/25 reverso; PSA 9 = 60/40; PSA 8 = 65/35.
2. **Esquinas** — nitidez, blanqueado, redondeo y desgaste.
3. **Bordes** — astillado, blanqueado y mellas (chips).
4. **Superficie** — rayones, líneas de impresión, manchas y pérdida de brillo.

> **Regla del eslabón débil:** el grado final NO es el promedio de los subgrados; lo limita el **peor** criterio.

## Cómo funciona

- Es un **único archivo estático** (`index.html`), sin servidor ni base de datos.
- Dos zonas de carga: **Frente** (obligatorio) y **Reverso** (opcional). En móvil permite tomar la foto con la cámara.
- Antes de enviar, la imagen se **redimensiona a máx. 1200 px** en el lado largo con un canvas, para no mandar archivos pesados.
- Llama a la **API de Anthropic** (`claude-sonnet-4-6`) enviando la imagen como bloque base64 + un prompt en español que pide **solo un JSON** con los subgrados, el grado estimado, los defectos clave y el veredicto.

## El resultado (estilo etiqueta de slab)

- **Grado grande** estampado + etiqueta (Gem Mint, NM-MT, etc.).
- Los **4 subgrados** en fila (se resalta en rojo el peor: el eslabón débil).
- **Gauge visual del centrado**: barras izquierda/derecha y arriba/abajo con marca al 50 %.
- **Lista de defectos clave**.
- **Banner de veredicto** verde (vale la pena) o rojo (no compensa) con el razonamiento, que considera tanto el grado como el valor de mercado.

## Lineamientos editables

Los **criterios de gradeo** que se envían a la IA son **editables** desde ⚙️ Ajustes y se guardan en el `localStorage` de tu navegador. Puedes ajustarlos a tu gusto o restaurar los de fábrica en cualquier momento.

## 🔑 La API key

1. Crea una cuenta en [console.anthropic.com](https://console.anthropic.com) y añade saldo.
2. En **API Keys**, crea una clave (`sk-ant-...`).
3. Pégala en la pantalla de configuración de la app.

La clave se guarda **solo en el `localStorage` de tu navegador** y únicamente se envía a `api.anthropic.com`.

## 🚀 Publicar en GitHub Pages

1. Asegúrate de que `index.html` está en la rama `main`.
2. GitHub → repositorio → **Settings** → **Pages**.
3. **Source**: "Deploy from a branch", rama `main`, carpeta `/ (root)`. **Save**.
4. Tu app quedará en `https://<tu-usuario>.github.io/Tasar/`.

## ⚠️ Aviso

**Estimación por foto. NO sustituye la tasación oficial bajo lupa y magnificación.** Úsalo como filtro para decidir qué cartas vale la pena enviar a gradear. Los subgrados y el grado son una orientación generada por IA y pueden contener errores.

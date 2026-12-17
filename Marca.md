# Paquete de marca · Sensorial Restaurante

Todo lo que define la identidad visual de **Sensorial Restaurante** y de su app **Sensorial Cuentas**. Fuente de verdad en código: `src/styles/tokens.css`, `src/app/globals.css`, `src/app/layout.tsx` y `src/app/manifest.ts`.

---

## 1. Identidad

| Campo | Valor |
|---|---|
| Marca | Sensorial Restaurante |
| Producto | Sensorial Cuentas (nombre corto: **Cuentas**) |
| Descripción | "Las cuentas de Sensorial Restaurante, claras para los socios." |
| Idioma / región | Español de Colombia (`es-CO`), zona horaria `America/Bogota` |
| Personalidad | Elegante, cálida, de alta cocina: vino tinto y oro |

## 2. Logo

Archivo original: `public/brand/logo-sensorial.jpeg`. **Se usa tal cual, sin redibujarlo.**

Composición:

- **Monograma "S"** caligráfico dorado, en forma de cinta, dentro de un **círculo dorado fino** abierto.
- **Wordmark "SENSORIAL"** en serif romana dorada. La **O** lleva una **estrella de cuatro puntas** en el centro.
- **"RESTAURANTE"** en mayúsculas espaciadas, entre **dos líneas doradas** horizontales.
- Fondo **vino tinto** liso.

Dónde va completo: inicio de sesión, barra lateral, encabezado del empleado y PDFs.

### Íconos de la app (`public/icons/`)

| Archivo | Tamaño | Uso |
|---|---|---|
| `icon-192.png` | 192×192 | favicon, PWA |
| `icon-512.png` | 512×512 | PWA |
| `icon-maskable-512.png` | 512×512 | PWA (Android, recorte adaptable) |
| `apple-touch-icon.png` | — | pantalla de inicio de iOS |

## 3. Colores

### 3.1 Vino (color principal de marca)

| Token | HEX | Uso |
|---|---|---|
| `--vino-900` | `#3D0606` | tono más oscuro, sombras |
| `--vino-800` | `#5C0A0A` | barra lateral, login, tarjeta de caja, **theme color** de la app |
| `--vino-700` | `#6E0E0E` | botones primarios, títulos de marca |
| `--vino-600` | `#8A1C1C` | hover de botones |
| `--vino-100` | `#F6E7E4` | fila seleccionada / hover en tablas |

### 3.2 Oro (acento)

| Token | HEX | Uso |
|---|---|---|
| `--oro-300` | `#F2CF7E` | texto dorado **sobre vino** |
| `--oro-500` | `#D4A24C` | acentos, bordes, estrella |
| `--oro-700` | `#A8742A` | dorado intermedio |
| `--oro-800` | `#7A5418` | texto dorado **sobre fondo claro** |

### 3.3 Neutros

| Token | HEX | Uso |
|---|---|---|
| `--marfil-50` | `#FBF7F0` | fondo de la app |
| `--marfil-100` | `#F3ECE0` | cabeceras de tabla |
| `--borde` | `#E4D9C8` | bordes y divisores |
| `--texto` | `#2A1A17` | texto principal |
| `--texto-suave` | `#6B5A55` | texto secundario |

### 3.4 Estados

| Token | HEX | Uso |
|---|---|---|
| `--positivo` | `#2F6B3F` | ingresos, aportes |
| `--negativo` | `#B3261E` | gastos, retiros |
| `--alerta-texto` | `#7A4E0E` | texto de avisos |
| `--alerta-fondo` | `#FFF1D6` | fondo de avisos |
| `--info` | `#2C5D7C` | información |

> Nunca usar el ámbar claro (`--alerta-fondo`) como color de texto.

### 3.5 Chips

| Chip | Fondo | Texto |
|---|---|---|
| Ingreso / aporte | `#E6F0E8` | `#2F6B3F` |
| Gasto / retiro | `#F8E3E1` | `#8F1F18` |
| Aviso | `#FFF1D6` | `#7A4E0E` |

### 3.6 Principio de uso

La marca vive en el **marco**: barra lateral vino, encabezados, botones principales, login y PDFs. Las **zonas de datos** van sobre marfil y blanco, con texto oscuro y cifras alineadas, para leer números cómodamente.

## 4. Tipografía (Google Fonts)

| Familia | Peso / estilo | Uso | Variable CSS | Clase Tailwind |
|---|---|---|---|---|
| **Cinzel** | 600 | títulos de página y nombres de socio (evoca el wordmark) | `--font-cinzel` | `font-titulo` |
| **Cormorant Garamond** | 500 cursiva | frases de bienvenida y estados vacíos | `--font-cormorant` | `font-frase` |
| **Montserrat** | 400 / 500 / 600 / 700 | todo lo demás (texto base) | `--font-montserrat` | `font-sans` |

Reglas tipográficas:

- **Etiquetas** (`.etiqueta`): MAYÚSCULAS, 11 px (`0.6875rem`), peso 600, `letter-spacing: 0.22em`.
- **Cifras** (`.cifra`): `font-variant-numeric: tabular-nums`, alineadas a la derecha en tablas.

## 5. Formas

| Token | Valor | Uso |
|---|---|---|
| `--radio-boton` | `8px` | botones, inputs (`rounded-boton`) |
| `--radio-tarjeta` | `12px` | tarjetas (`rounded-tarjeta`) |

## 6. Motivos gráficos (tomados del logo)

- **Estrella de cuatro puntas** dorada junto al ítem activo del menú.
- **Línea dorada con texto al centro** (`—— CUENTAS ——`) bajo el logo en la barra lateral y en encabezados de reportes.
- **Círculo dorado fino** alrededor de los avatares de los socios, con iniciales en Cinzel sobre vino.

## 7. Formatos de datos

- **Moneda:** `$ 1.234.567` con `Intl.NumberFormat('es-CO')`, sin decimales. Negativos con `−`.
- **Fechas:** `31 oct` en tablas, `viernes 31 de octubre` en títulos.

## 8. Voz y tono

- Cálido y concreto, tratando de **"tú"**.
- Ejemplo: "Cierre aprobado. Se crearon 13 movimientos."
- Saludo de la app: "Bienvenido. Entra para ver las cuentas."

## 9. Accesibilidad

- Contraste **AA** en todo texto.
- Áreas táctiles de al menos **44 px**.
- Elementos reales: `<button>`, `<a>`, `<label>` + `<input>`.
- En celular, la barra lateral pasa a menú inferior o desplegable; las tablas anchas se desplazan dentro de su caja.

## 10. App instalable (PWA)

| Campo | Valor |
|---|---|
| `name` | Sensorial Cuentas |
| `short_name` | Cuentas |
| `theme_color` / `background_color` | `#5C0A0A` |
| `display` | `standalone`, orientación vertical |
| Barra de estado iOS | `black-translucent` |

## 11. Tokens listos para copiar

```css
:root {
  --vino-900: #3D0606;
  --vino-800: #5C0A0A;
  --vino-700: #6E0E0E;
  --vino-600: #8A1C1C;
  --vino-100: #F6E7E4;
  --oro-300: #F2CF7E;
  --oro-500: #D4A24C;
  --oro-700: #A8742A;
  --oro-800: #7A5418;
  --marfil-50: #FBF7F0;
  --marfil-100: #F3ECE0;
  --borde: #E4D9C8;
  --texto: #2A1A17;
  --texto-suave: #6B5A55;
  --positivo: #2F6B3F;
  --negativo: #B3261E;
  --alerta-texto: #7A4E0E;
  --alerta-fondo: #FFF1D6;
  --info: #2C5D7C;
  --chip-ingreso-fondo: #E6F0E8;
  --chip-gasto-fondo: #F8E3E1;
  --chip-gasto-texto: #8F1F18;
  --radio-boton: 8px;
  --radio-tarjeta: 12px;
}
```

```html
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600&family=Cormorant+Garamond:ital,wght@1,500&family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
```

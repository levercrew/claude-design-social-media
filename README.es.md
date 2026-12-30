# De Claude Design a redes sociales: crea carruseles con Claude y prográmalos con el MCP de PostNext

Usa Claude en todo el camino de una publicación: planifica, diseña las láminas en Claude Design, guarda borradores en PostNext y prográmalos cuando los apruebes. Aquí tienes una skill de Claude, cinco prompts, los límites de cada red y un plan semanal de ejemplo.

Funciona con Instagram, LinkedIn, X, Threads y TikTok. Nada se publica hasta que dices que sí.

[Ver la skill](skills/design-to-postnext/SKILL.md) | [Leer la guía completa](https://www.levercrew.com/es/blog/automatizar-redes-sociales-con-claude/) | [Plan semanal de ejemplo](examples/week-plan.csv) | [English](README.md)

## Cómo funciona

| Paso | Quién | Herramienta | Resultado |
|---|---|---|---|
| 1. Planificar | Tú | Tu briefing y un archivo con los datos | Una idea por publicación |
| 2. Escribir | Claude | Chat | El texto de las láminas, para corregirlo antes de diseñar |
| 3. Diseñar | Claude | Claude Design | Una mesa de trabajo por lámina |
| 4. Exportar | Tú o Claude | Share y después Export | Archivos PNG en orden |
| 5. Guardar | Claude | MCP de PostNext | Un borrador por red |
| 6. Aprobar | Tú | Chat | Un sí para el texto y la hora |
| 7. Publicar | PostNext | Su calendario | La publicación y un informe de estado |

## Preparación en 5 minutos

Necesitas una cuenta de Claude y otra de PostNext. El servidor MCP de PostNext funciona en todos los planes. El plan gratuito tiene 1 cuenta social y 10 publicaciones al mes, y los borradores no cuentan.

**1. Conecta PostNext.** En Claude, abre la [ficha de PostNext en el directorio de Claude](https://claude.ai/directory/postnext) y conéctala. En Claude Code, ejecuta este comando, escribe `/mcp` e inicia sesión:

```bash
claude mcp add --transport http --scope user postnext https://mcp.postnext.io/api
```

**2. Añade la skill.** En Claude Code:

```bash
npx skills add levercrew/claude-design-social-media
```

En la app de Claude, descarga la carpeta `skills/design-to-postnext`, crea un ZIP y súbelo donde tu cuenta muestra las skills. La skill está en inglés, pero Claude te contesta en tu idioma.

**3. Ajusta los permisos.** En los ajustes del conector, pon en **Always ask** las herramientas de PostNext que programan, cancelan y borran. Si no tienes esa opción, usa **Needs approval** en modo Manual.

## Cinco prompts para copiar

Funcionan con o sin la skill. Para probarlos, usa la empresa inventada de nuestros [archivos de prueba](https://github.com/levercrew/claude-marketing-prompts/tree/main/test-files/es).

### 1. Planifica una semana

~~~text
Lee la ficha de marca y el artículo adjuntos. Dame cinco publicaciones para la próxima
semana en una tabla: día, red, la pregunta que se hace un comprador, el formato, la idea
única y la línea de los archivos que la demuestra. Usa cada pregunta dos veces como
máximo. Escribe FALTA donde los archivos no tengan prueba.
~~~

### 2. Escribe las láminas

~~~text
Escribe el texto de un carrusel de 6 láminas a partir de la fila 1 del plan. La lámina 1
es la pregunta, con 10 palabras como máximo. Las láminas 2 a 5 tienen una idea cada una,
con 20 palabras como máximo. La lámina 6 tiene una sola acción. Usa solo datos de los
archivos adjuntos. No diseñes nada todavía.
~~~

### 3. Diseña el carrusel

~~~text
Diseña estas 6 láminas en Claude Design con nuestro sistema de diseño. Una mesa de
trabajo por lámina, de 1080 x 1350 px. Usa el texto tal como está. Títulos de 72 px como
mínimo, texto de 32 px como mínimo y 80 px de margen. Después mira cada lámina y corrige
los textos cortados o apretados antes de enseñármelas.
~~~

### 4. Guarda los borradores

~~~text
Guarda este carrusel en PostNext como dos borradores, uno para Instagram y otro para
LinkedIn. Escribe un texto distinto para cada red y un texto alternativo para cada
lámina. Enséñame los dos textos, las cuentas y una hora para el martes por la mañana,
hora de Madrid. No programes nada hasta que te diga que sí.
~~~

### 5. Revisa la semana

~~~text
Mira en PostNext si las publicaciones de esta semana han salido. Dame una tabla con red,
hora, estado y el motivo de cada error. Para Instagram y X, añade los números que tenga
PostNext. Después dime una cosa que conviene repetir la próxima semana y por qué. No
expliques un número si los datos no muestran la causa.
~~~

## Límites de cada red

| Red | Caracteres | Imágenes por publicación | Tamaño que usamos |
|---|---|---|---|
| Instagram | 2.200 | 20 | 1080 x 1350 px |
| LinkedIn | 3.000 | 20 | 1080 x 1350 px |
| X | 280, o 25.000 con cuenta de pago | 20 | 1080 x 1350 px |
| Threads | 500 | 20 | 1080 x 1350 px |
| TikTok | 2.200 | 10 | 1080 x 1920 px |

Son los límites del servidor MCP de PostNext el 30 de diciembre de 2026.

## Antes de empezar

- **LinkedIn:** se publica en tu perfil personal, no en una página de empresa. Sale una publicación con varias imágenes, no un documento PDF.
- **TikTok:** por defecto llega a tu bandeja de TikTok y la publicas desde allí.
- **Páginas de Facebook:** no están en el servidor MCP. Usa la app de PostNext.
- **Subir archivos:** algunas apps de IA bloquean la dirección de subida. En ese caso, súbelos en [app.postnext.io/my-assets](https://app.postnext.io/my-assets).

## Quién lo mantiene

[LeverCrew](https://www.levercrew.com/es/), una agencia de marketing con IA para equipos de ventas y marketing, en Barcelona y Madrid. Así hacemos [contenido con IA](https://www.levercrew.com/es/contenido-ia/). Uno de nuestros fundadores dirige PostNext. LeverCrew no forma parte de Anthropic. Contacto: info@levercrew.com

## Licencia

Puedes usarlo, cambiarlo y compartirlo gratis, también en el trabajo: [licencia MIT](LICENSE). Los nombres de productos y las marcas son de sus propietarios.

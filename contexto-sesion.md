# Contexto de la sesión – Portfolio de Enrique Caballero

Resumen de todo lo realizado en este chat, para poder retomarlo en otra sesión.

## Estado actual

- Proyecto: **portfolio en Astro** en `C:\Users\Enrique_AE\Desktop\DAW_Segundo\portfolio`.
- Página única: `src/pages/index.astro` (+ `src/layouts/Layout.astro` con el sistema de diseño, `src/components/Icon.astro`).
- Build: `npm run build` compila sin errores. Servidor de preview en **http://localhost:4321**.
- Idioma del contenido: **inglés**.
- Responsive verificado con capturas reales (Edge headless + CDP) a **1440, 375 y 320 px**: sin desbordes horizontales ni secciones ocultas.

## Diseño

### Referencias

1. Tablero de Figma del usuario (`disenho-portfolio/`): 6 colores + 4 tipografías.
2. 7 posts de Instagram sobre **combinaciones tipográficas** y **paletas marrones**:
   - https://www.instagram.com/share/FRSj5ddM1 (Leonora – type pairings)
   - https://www.instagram.com/share/EQ3SS3KHg (Harrison Niap – font pairing)
   - https://www.instagram.com/share/Bo2F4tBqmn (AMTAKETHAT – font pairing guide)
   - https://www.instagram.com/share/EV-qeU9S9 (Derya Akbayrak – brown branding)
   - https://www.instagram.com/share/Dqa7_TgKY (Dopely Colors – brown combos)
   - https://www.instagram.com/share/GoGq3DBvh (Adarsh – font pairings)
   - https://www.instagram.com/share/GNYGVMMRM (AMTAKETHAT, repetido)

   *Método usado:* Instagram renderiza con JS, pero sirve metadatos OG a user-agents de bots. Con `facebookexternalhit` se obtienen `og:title` / `og:image`; las imágenes se descargan y se analizan.

### Paleta (valores exactos del Figma)

| Color | Hex | Uso |
|---|---|---|
| Espresso | `#322012` | Tinta principal, banda final |
| Crema | `#FEF7F2` | Fondo dominante |
| Caramelo | `#BA8460` | Acento |
| Arena | `#D7B89B` | Texto secundario, detalles |
| Gris | `#D5D3D6` | Neutro de la paleta |
| Carbón | `#383633` | Superficie / hover |

### Tipografía

- **Merienda** → nombre del hero ("Enrique").
- **Calligraffitti** → firma del nav.
- **Square Peg** → citas manuscritas (pull-quote del About, "what it taught me", idiomas).
- **Raflera** → titulares. ⚠️ Es comercial (Mada Type Studio), sin archivo web; el CSS cae en **Fraunces**. Cuando haya licencia: dejar el woff2 en `public/fonts/raflera.woff2` y activar el `@font-face` comentado en `Layout.astro`.
- Cuerpo: Instrument Sans. Etiquetas/mono: JetBrains Mono.

### Dirección visual

Editorial cálida tipo revista: crema dominante, secciones numeradas con línea fina, hero tipográfico grande (script + serif solapados), micro-etiquetas en mono, banda final oscura (espresso) para "Why me" + contacto + footer.

## Contenido

El usuario aportó un bloque completo en inglés (hero, About, What I bring, Skills, Projects, Experience, Education, Events, Languages, Beyond the code, Why me – Erasmus+, Contact) y se integró reestructurando la página:

1. Hero – nombre, rol, headline, subline, botones (See my projects · Let's talk · Download CV).
2. 01 About – statement "Code is my craft, collaboration is my superpower."
3. 02 What I bring – 10 puntos en grid de 2 columnas (sección tonal).
4. 03 Skills – Tech toolbox (Languages, Frameworks, Databases, Tools) + People toolbox.
5. 04 Featured projects – Kniffel, Atlantic Airlines, Camelia Challenge (Impac-thon 2026).
6. 05 Experience – Erasmus+ (Pesaro) + vendedor de helados.
7. 06 Education / 07 Events & achievements (duo).
8. 08 Languages / 09 Beyond the code (duo).
9. 10 Why me / 11 Contact – en la banda oscura final.

### Decisiones de contenido

- Nombre visible grande: **Enrique Caballero**; el nombre completo (*Ángel Enrique Caballero Alonso*) va en el footer.
- Se quitaron los emoji del texto original por el tono editorial.
- **TFG**: no venía en el contenido nuevo; se conserva como nota "also in progress" al final de proyectos (se puede quitar).
- **Atlantic Airlines**: el PDF de documentación se copió a `public/projects/atlantic-airlines.pdf` y el botón "View documentation (PDF)" apunta ahí.
- ⚠️ Dato a confirmar: el texto nuevo dice que Atlantic Airlines usó **PostgreSQL y MongoDB**; lo que constaba antes era solo PostgreSQL. Quedó tal cual lo pasó el usuario.
- Portugués: "B2 reading" (según CV).
- LinkedIn: inicialmente omitido (no existía cuenta).

### CV y contacto

- CV descargable: se copió el más reciente (`Desktop\DAW_Segundo\enrique_caballero_alonso_cv.pdf`, de hoy) a `portfolio/public/cv.pdf`.
- Contacto actual: email `ac.enriquealonso@gmail.com`, ubicación (Vigo, abierto a prácticas Erasmus+), GitHub `github.com/acenriquealonso`, **LinkedIn** `https://www.linkedin.com/in/enrique-caballero-alonso-19a6a5456/` (URL limpia, sin parámetros de tracking), CV.

## Comandos útiles

```powershell
# desde portfolio/
npm run build     # compilar
npm run preview   # servir el build en http://localhost:4321
npm run dev       # servidor con recarga automática
```

## Pendientes / ideas

- [ ] Licencia web de **Raflera** (o decidir dejarla con Fraunces).
- [ ] Confirmar el stack real de Atlantic Airlines (PostgreSQL vs PostgreSQL + MongoDB).
- [ ] Decidir si el TFG sale de la nota "also in progress" o se convierte en ficha de proyecto.
- [ ] Posible publicación (GitHub Pages encaja con Astro).
- [ ] LinkedIn en el footer o en el nav, si se quiere más visible.

[Read this page in English](README.en.md)

# IconAtlas

Un buscador de iconos en una sola página web. Encuentras el icono, lo copias o lo descargas, sin instalar nada ni crear una cuenta.

**[Abrir IconAtlas](https://svn11x.github.io/iconatlas/)**

![La página de IconAtlas con la búsqueda hana cloud y una lista de iconos encontrados.](docs/images/capture-search.es.svg)

## La idea en un minuto

Preparas una presentación y necesitas el icono de SAP HANA Cloud, el de Python y el de una base de datos. Cada uno está en una página distinta, con su propio formato y sus propias condiciones de uso.

Con IconAtlas lo haces en un solo lugar:

1. **🔎 Busca.** Escribe `hana cloud`. También entiende sinónimos como `base de datos` o `k8s`.
2. **📄 Revisa.** La ficha del icono muestra de quién es y qué permite su licencia.
3. **⬇️ Llévatelo.** Pulsa **Copiar imagen** y pégalo en PowerPoint, o descárgalo como archivo.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| SVG | Una imagen hecha de líneas. Se agranda sin verse borrosa. |
| PNG | Una imagen hecha de puntos. Sirve en casi cualquier programa. |
| Biblioteca | Un conjunto de iconos publicado por una empresa o una comunidad. |
| Licencia | Lo que el dueño del icono permite hacer con él. |
| Catálogo | La lista de todos los iconos en la que busca la página. |

## Inicio rápido

Para usarlo basta con [abrir la página](https://svn11x.github.io/iconatlas/). Para probar cambios en tu equipo necesitas [Git](https://git-scm.com/downloads) y [Node.js](https://nodejs.org/) 20 o superior, el programa que ejecuta el proyecto. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/iconatlas
cd iconatlas
npm install
npm run dev
```

La última línea prepara el catálogo la primera vez. Después, abre `http://localhost:5173/iconatlas/` en el navegador.

## Un paso más: qué pasa por dentro

![Las bibliotecas de iconos entran en un catálogo, el navegador busca en él y tú descargas el icono.](docs/images/how-it-works.es.svg)

Un programa reúne las bibliotecas en un catálogo y comprueba las licencias. Tu navegador busca en ese catálogo, así que no hay un servidor propio detrás. La página se publica gratis en GitHub Pages, el servicio de GitHub para sitios web.

Algunos iconos oficiales no se pueden descargar aquí, porque sus dueños no permiten que otros los repartan. Es el caso de la mayoría de los de Azure, AWS y Oracle.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver todas las funciones, comandos y límites | [Referencia](docs/REFERENCE.md) |
| Saber qué permite cada licencia | [Licencias](docs/LICENSES.md) |
| Añadir una biblioteca de iconos | [Catálogo](docs/CATALOG.md) |
| Publicar tu propia copia | [Despliegue](docs/DEPLOYMENT.md) |
| Entender el código | [Arquitectura](docs/ARCHITECTURE.md) |

## Contribuir

Lee la [guía para contribuir](docs/CONTRIBUTING.md) antes de proponer un cambio.

## Licencia

El código usa la licencia [MIT](LICENSE), que permite usarlo y modificarlo. Cada icono conserva la suya, y las marcas pertenecen a sus dueños.

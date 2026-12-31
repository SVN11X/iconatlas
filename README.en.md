[Lee esta página en español](README.md)

# IconAtlas

An icon finder in a single web page. You find the icon and copy or download it, with nothing to install and no account.

**[Open IconAtlas](https://svn11x.github.io/iconatlas/)**

![The IconAtlas page with the search hana cloud and a list of the icons it found.](docs/images/capture-search.en.svg)

## The idea in one minute

You are preparing a presentation and need the icons of SAP HANA Cloud, Python and a database. Each one is on a different page, with its own format and its own terms of use.

With IconAtlas you do it in one place:

1. **🔎 Search.** Type `hana cloud`. It also understands synonyms such as `base de datos` or `k8s`.
2. **📄 Review.** The page of the icon shows who owns it and what its license allows.
3. **⬇️ Take it.** Press **Copy image** and paste it in PowerPoint, or download it as a file.

## Words you will find

| Word | What it means |
| --- | --- |
| SVG | An image made of lines. It grows without looking blurry. |
| PNG | An image made of dots. It works in almost any program. |
| Library | A set of icons published by a company or a community. |
| License | What the owner of the icon allows you to do with it. |
| Catalog | The list of all the icons that the page searches. |

## Quick start

To use it, just [open the page](https://svn11x.github.io/iconatlas/). To try changes on your computer you need [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/) 20 or later, the program that runs the project. Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/iconatlas
cd iconatlas
npm install
npm run dev
```

The last line prepares the catalog the first time. Then open `http://localhost:5173/iconatlas/` in the browser.

## One step further: what happens inside

![The icon libraries go into a catalog, the browser searches it and you download the icon.](docs/images/how-it-works.en.svg)

A program gathers the libraries in one catalog and checks the licenses. Your browser searches that catalog, so there is no server of its own behind it. The page is published for free on GitHub Pages, the GitHub service for web sites.

Some official icons cannot be downloaded here, because their owners do not let others hand them out. This is the case of most icons of Azure, AWS and Oracle.

## Go deeper

The documents are in Spanish.

| If you want to | Read |
| --- | --- |
| See every function, command and limit | [Reference](docs/REFERENCE.md) |
| Know what each license allows | [Licenses](docs/LICENSES.md) |
| Add an icon library | [Catalog](docs/CATALOG.md) |
| Publish your own copy | [Deployment](docs/DEPLOYMENT.md) |
| Understand the code | [Architecture](docs/ARCHITECTURE.md) |

## Contributing

Read the [contributing guide](docs/CONTRIBUTING.md) before you propose a change.

## License

The code uses the [MIT](LICENSE) license, which allows using and changing it. Each icon keeps its own, and the brands belong to their owners.

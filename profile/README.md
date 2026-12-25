## Open Patterns

**Open formats and a shared vocabulary for garment patterns.**

Garment patterns travel between pattern CAD, 3D garment tools, viewers and production as DXF files whose meaning lives in layer numbers and free-text fields. Software agents are arriving in pattern making, but every tool and research system uses its own representation and its own names for pieces. Open Patterns publishes a common ground that everyone can read, write and check.

### Open Pattern Format (OPF)

An open JSON format for 2D garment patterns: the pieces of a garment, every size they are graded into, how they are sewn together, and what each piece is.

- 📄 [Specification](https://open-patterns.org/spec/): version 0.5.0
- 🏷️ [Garment Taxonomy](https://open-patterns.org/taxonomy/): the shared vocabulary for pieces and garments, version 0.1.0
- 🗺️ [Roadmap](https://open-patterns.org/roadmap/): named edges, measurements, grading and more
- 🧩 [JSON Schema](https://open-patterns.org/schema/opf-0.5.0.json) and a [worked example](https://github.com/open-patterns-org/open-pattern-format/blob/main/examples/minimal.opf.json)
- 🛝 [Playground](https://open-patterns.org/playground/): view OPF and DXF files in the browser
- 📦 [Releases](https://github.com/open-patterns-org/open-pattern-format/releases)

### Tools

- ⌨️ [`opf-cli`](https://github.com/open-patterns-org/opf-cli): one command to verify, summarize, convert and draw OPF patterns, for people, scripts and coding agents
- 📦 [`@open-patterns/opf`](https://www.npmjs.com/package/@open-patterns/opf): types, JSON Schemas, the taxonomy and a validator for JavaScript and TypeScript
- 🔄 [`dxf2opf`](https://github.com/open-patterns-org/dxf2opf): converts ASTM/AAMA DXF patterns from CAD systems to OPF
- 📐 [`opf2dxf`](https://github.com/open-patterns-org/opf2dxf): converts OPF patterns to ASTM/AAMA DXF for pattern CAD systems
- 🖼️ [`opf2svg`](https://github.com/open-patterns-org/opf2svg): draws OPF patterns as SVG at true scale, with every size, seams, topstitches and classification
- 🔍 [`opf-react`](https://github.com/open-patterns-org/opf-react): shows OPF patterns in React apps, with the parts to build your own viewer; try it in the [playbook](https://open-patterns-org.github.io/opf-react/)

```bash
npx @open-patterns/opf-cli verify pattern.opf.json
npx @open-patterns/opf-cli image pattern.opf.json -o pattern.png
npx @open-patterns/dxf2opf pattern.dxf -o pattern.opf.json
npx @open-patterns/opf2dxf pattern.opf.json -o pattern.dxf
npx @open-patterns/opf2svg pattern.opf.json -o pattern.svg
```

### Get involved

Questions, implementations and feedback on the format are welcome in the [issues](https://github.com/open-patterns-org/open-pattern-format/issues). If you produce or consume OPF in a tool, let us know.

The specification and taxonomy are licensed under CC BY 4.0; schemas and code under Apache 2.0. Maintained by [PixaScale GmbH](https://pixascale.com) · [Legal notice](https://open-patterns.org/legal-notice/) · [Privacy](https://open-patterns.org/privacy/)

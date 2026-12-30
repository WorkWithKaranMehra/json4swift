# JSON4Swift

**[🚀 Open JSON4Swift — Live Website](https://workwithkaranmehra.github.io/json4swift/)**

An independent, client-side JSON toolkit for Swift developers. Paste JSON to generate Codable, Decodable, or Encodable structs and final classes, with nested models, optional fields and explicit CodingKeys.

## Features
- Infer nested objects and arrays, including multiple object samples
- Merge missing and null fields into optional properties
- Handle mixed or unknown types with a Codable JSONValue enum
- Configure model name, property mutability, casing and conformance
- Format, minify, import, copy and download locally
- Light and dark themes, responsive UI
- Optional custom `init(from: Decoder)` generation with Int ↔ String decoding
- JSON Viewer with expandable tree and connected graph views, node search, JSON path/value copying, and JSON downloads
- Shared JSON input between the Swift generator and the viewer

## Development
The viewer is optional: set `ENABLE_JSON_VIEWER` to `false` in `index.html` to hide it.
Open `index.html` in a browser. No build step or dependency installation required. GitHub Pages can deploy directly from the root of the default branch.

The converter uses JavaScript JSON.parse; exceptionally large numeric literals beyond JavaScript’s safe integer range may lose precision. Inference is sample-based, not a complete schema. Review generated models before production use.

## Author

Made with ❤️ in India 🇮🇳 by [Karan Mehra](https://www.linkedin.com/in/mehrakarank/).

## License
MIT. This implementation was written independently; no source code from the referenced JSON converter is included.

# JSON4Swift

An independent Swift-only, client-side JSON model generator. Paste JSON to generate Codable, Decodable, or Encodable structs and final classes, with nested models, optional fields and explicit CodingKeys.

## Features
- Infer nested objects and arrays, including multiple object samples
- Merge missing and null fields into optional properties
- Handle mixed or unknown types with a Codable JSONValue enum
- Configure model name, property mutability, casing and conformance
- Format, minify, import, copy and download locally
- Light and dark themes, responsive UI

## Development
Open `index.html` in a browser. No build step or dependency installation required. GitHub Pages can deploy directly from the root of the default branch.

The converter uses JavaScript JSON.parse; exceptionally large numeric literals beyond JavaScript’s safe integer range may lose precision. Inference is sample-based, not a complete schema. Review generated models before production use.

## License
MIT. This implementation was written independently; no source code from the referenced JSON converter is included.

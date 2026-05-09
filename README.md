# Loomiq Registry 📦

This repository serves as the official package registry for [Loomiq](https://github.com/isaaskin/loomiq), an npm-style prompt package manager and execution engine.

It contains modular, versioned prompt packages that can be installed and executed via the Loomiq CLI.

## 📂 Structure

The registry is designed to be served as a static site (e.g., via GitHub Pages or raw file access) and follows a simple hierarchical structure:

- **`index.json`**: The root manifest containing a list of all available packages and their latest versions.
- **`packages/`**: Contains the actual package data.
    - **`{package-name}/`**:
        - **`{version}/`**:
            - **`package.yaml`**: The package manifest defining inputs, steps, and prompt templates.

## 🚀 Usage

The Loomiq CLI interacts with this registry automatically. By default, it fetches the `index.json` to discover packages and then downloads the `package.yaml` for the requested version.

### Installing a package
```bash
loomiq install <package-name>
```

### Running a package
```bash
loomiq run <package-name> --input key=value
```

## 🛠️ Contributing

To add a new package or a new version of an existing package:

1. Create the directory structure: `packages/<your-package-name>/<version>/`.
2. Add your `package.yaml` manifest.
3. Update `index.json` to include your package or increment the `latest` version.

## 📜 Example Manifest (`package.yaml`)

```yaml
name: youtube-growth-kit
version: 1.0.0
type: pipeline
inputs:
  niche: string
steps:
  - id: topic
    uses: topic-generator
    with:
      niche: "{{niche}}"
  - id: script
    uses: script-writer
    with:
      topic: "{{topic.output.topic}}"
```

## ⚖️ License

All packages in this registry are subject to the license terms specified in their respective manifests or the root license of this repository.

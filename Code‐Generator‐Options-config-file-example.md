You can use a configuration file named `code-generator-options.yaml` to set default values for the generator CLI options. This file should be placed in the **root directory** of your project.

## Purpose

The configuration file allows you to define default values for all supported CLI options of the generator. These defaults will be used automatically unless explicitly overridden via the CLI.

## Example Configuration

```yaml
section: "AppSection"
container: "User"
test: true
```

## CLI Overrides

Even if defaults are defined in `code-generator-options.yaml`, you can still override them using CLI options. For instance:
The above configuration sets `test: true`, but you can disable it during execution by adding `--no-test` option to the cli command.
This approach offers flexibility by combining a consistent default setup with the ability to customize behavior on demand.
We're currently building an extension compiler plugin generator that will take schemas for vendor extensions and generate extension compiler plugins that convert extensions found by openapic into compiled protocol buffers.

Some goals:

- it would be good to have one extension compiler plugin for multiple extension types. This would allow us to have a single extension compiler plugin for all of our supported Google extensions. 
- it might be useful to have a streaming interface between openapic and extension compiler plugins. This would reduce the number of invocations of extension compiler plugins.
- As an example, we could provide a sample set of schemas that correspond to our x-google extensions and a scripted flow for generating an extension compiler for them.

Glossary:
- extension: a custom field in an OpenAPI model
- extension compiler plugin: a binary that is invoked by openapic and given an extension name and text data (perhaps in YAML) and returns a compiled Protocol Buffer representation of the extension.
- extension compiler plugin generator: a tool that reads schemas that describe extensions and generates .proto files for the Protocol Buffer representations and source code for an extension compiler plugin.
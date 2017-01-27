We're currently building an extension compiler plugin generator that will take schemas for vendor extensions and generate extension compiler plugins that convert extensions found by openapic into compiled protocol buffers.

Some goals:

- it would be good to have one extension compiler plugin for multiple extension types. This would allow us to have a single extension compiler plugin for all of our supported Google extensions. 
- it might be useful to have a streaming interface between openapic and extension compiler plugins. This would reduce the number of invocations of extension compiler plugins.
- As an example, we could provide a sample set of schemas that correspond to our x-google extensions and a scripted flow for generating an extension compiler for them.

Glossary:
- extension: a custom field in an OpenAPI model
- extension compiler plugin: a binary that is invoked by openapic and given an extension name and text data (perhaps in YAML) and returns a compiled Protocol Buffer representation of the extension.
- extension compiler plugin generator: a tool that reads schemas that describe extensions and generates .proto files for the Protocol Buffer representations and source code for an extension compiler plugin.

# How to generate a extension compiler plugin using extension compiler plugin generator

[TODO]: Fix the links once the code is merged in the main branch of openapi-compiler.

**NOTE Please read this first**: Samples and below steps are based on the forked branch https://github.com/guptasu/openapi-compiler/tree/forkProtoExtensions. To browse the code reference [sample extension plugin installation script](https://github.com/guptasu/openapi-compiler/blob/forkProtoExtensions/openapivendorext/sample/INSTALL_SAMPLE.sh), [input OpenAPI spec with vendor extension lines 10~16](https://github.com/guptasu/openapi-compiler/blob/forkProtoExtensions/test/shared_parameters.json#L10) and [Generated OpenAPI Model lines 131-176](https://github.com/guptasu/openapi-compiler/blob/forkProtoExtensions/test/shared_parameters.text.text#L131)

Refer

1. Define a json schema for the extension.
Example : [x-google-extension.json](https://github.com/guptasu/openapi-compiler/blob/forkProtoExtensions/openapivendorext/sample/x-google-extensions.json) and [x-ibm-extensions](https://github.com/guptasu/openapi-compiler/blob/forkProtoExtensions/openapivendorext/sample/x-ibm-extensions.json)

2. Invoke `extension compiler plugin generator` with a list of json schemas and the extension names that the generated `extension compiler plugin` will handle. This step will generate `extension compiler plugin` which includes

  * The protobuf message representation of the json schema
  * Transformation code that will take an extension name and text data (as YAML) and returns a compiled Protocol Buffer representation of the extension. The created Protocol buffer is of type [`google.protobuf.any`](https://github.com/google/protobuf/blob/master/src/google/protobuf/any.proto#L112). The generated `google.protobuf.any` type's 'type_url` field will reference to the protocol buffer message that which is created from the given json schemas for the vendor extensions.

   Example to generate `extension compiler plugin` for the sample [x-google-extension.json](https://github.com/guptasu/openapi-compiler/blob/forkProtoExtensions/openapivendorext/sample/x-google-extensions.json):

    ```
    GOOGLE_EXTENSION_SCHEMA="sample/x-google-extensions.json"
    GOOGLE_EXTENSION_OUT_DIR="github.com/googleapis/openapi-compiler/openapivendorext/sample/generated/sample_x_google_extension_plugin"
    GOOGLE_EXTENSION_PROTO_NAMESPACE="GoogleExtensions"

    openapivendorextc $GOOGLE_EXTENSION_SCHEMA --out_dir_relative_to_gopath_src=$GOOGLE_EXTENSION_OUT_DIR \
    --proto_option_suffix=$GOOGLE_EXTENSION_PROTO_NAMESPACE \
    --extension_name_to_message=x-book:Book \
    --extension_name_to_message=x-shelve:Shelve \
    ```

3. Install the generated `extension compiler plugin`. But first run `protoc` on the generated proto files.
     ```
     pushd <Directory where the proto files are generated>`
    `protoc --go_out=Mgoogle/protobuf/any.proto=github.com/golang/protobuf/ptypes/any:. *.proto`
    `go install`
    `pushd <Directory where the transformation code is generated>`
    `go install`
    ```

4. Invoking `openapic` with a list of `extension compiler plugin` (plugins should be installed on your machine). `openapic` will invoke these plugin for every vendor extension it encounters when parsing in a given OpenAPI spec. The plugins are invoked in the order they are are passed into `openapic`, and the invoking will stop as soon as any `extension compiler plugin` handles the vendor extension.

  Example to invoke `openapic` for `sample_x_google_extension_plugin` plugin:
  ```
  openapic --text_out=openapi_out.text --custom_any_proto_gen=sample_x_google_extension_plugin $GOPATH/src/github.com/googleapis/openapi-compiler/test/shared_parameters.json
  ```
3. TODO : Document and write samples on how to use consume the OpenAPI model that has these google.protobuf.Any types for the vendor extension.

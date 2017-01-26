# The OpenAPI Compiler Generator

`openapic` is largely built from generated code. 

A code generator in the [generator](https://github.com/googleapis/openapi-compiler/tree/master/generator) directory reads an OpenAPI JSON schema and generates an equivalent Protocol Buffer representation and Go-language support code that converts JSON or YAML input into this representation. The generator currently only supports OpenAPI 2.0, but will be extended to support OpenAPI 3.0 as that specification develops.

Output of the compiler generator is committed to the `openapi-compiler` repository in the [OpenAPIv2](https://github.com/googleapis/openapi-compiler/tree/master/OpenAPIv2) directory.
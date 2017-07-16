# gnostic-generator

`gnostic` is largely built from generated code. 

A code generator in the [gnostic-generator](https://github.com/googleapis/gnostic/tree/master/generator) directory reads an OpenAPI JSON schema and generates an equivalent Protocol Buffer representation and Go-language support code that converts JSON or YAML input into this representation. The generator supports OpenAPI 2.0, a preliminary version of OpenAPI 3.0, and third-party "vendor" or "specification" extensions.

Output of the compiler generator is committed to the `gnostic` repository in the [OpenAPIv2](https://github.com/googleapis/gnostic/tree/master/OpenAPIv2) and [OpenAPIv3](https://github.com/googleapis/gnostic/tree/master/OpenAPIv3) directories.
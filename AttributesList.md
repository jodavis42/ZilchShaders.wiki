The folowing attributes are available in zilch shaders. Any attribute that has a parameter is denoted with (parameterName). Almost all attributes take an optional name that's used to override the field's name during compositing.

### [Input(name)]
Input is an alias for the attributes [FragmentInput][HardwareBuiltInInput][StageInput][BuiltInInput][PropertyInput]
### [Output(name)]
Output is an alias for the attributes [FragmentOutput][StageOutput]
### [FragmentInput(name)]
This input will match to any available [FragmentOutput] with the same name and type.
### [HardwareBuiltInInput(name)]
This input will match to any available hardware defined input. See the BuiltInStageDescription for the available inputs.
### [StageInput(name)]
This input will match to any available [StageOutput] with the same name and type. This can also map to any vertex input defined in native via VertexDefinitionDescription if used in a vertex fragment.
### [AppBuiltInInput(name)]
This input will match to any available uniform buffer defined by the user in native. See the BuiltInStageDescription for the available inputs. Note: This throws an error if no built-in input matches (only when explicitly using this attribute).
### [PropertyInput(name)]
This input will create a property available in the material uniform buffer for this shader stage.
### [SpecConstantInput(name)]
This input will create a specialization constant of the given name and type. A specialization constant is a constant that can be overridden during compilation.
### [FragmentShared(name)]
Defines that this field should shared across all fragments. Any other fragment that has the same name and type that's also declared with [FragmentShared] will end up sharing one static instance. This is primarily useful to share one SampledImage2d across multiple fragments. Note: Only some types are able to be shared, in particular any type that is opaque in SpirV (such as images, samplers, runtime arrays, etc...)
### [FragmentOutput(name)]
This output will match to all available [FragmentInput] with the same name and type.
### [StageOutput(name)]
This output will match to all available [StageInput] with the same name and type. This will also map to any defined render target name if used in a pixel fragment.
### [HardwareBuiltInOutput(name)]
This output will match to all available hardware defined output. See the BuiltInStageDescription for the available outputs.
### [Static]
Defines the given field as being statically accessible (not an instance member variable).
### [Extension]
Defines an extension method. An extension allows extending one class with another function not defined on it. This is useful for creating helper methods.
### [Implements]
Creates an implementation override method (requires also being an extension method). If a method in a dependent library (whether script or native) is implemented, then the definition of the provided function will be used whenever this library or a dependent library calls this method. This can be used to define any native bound functions that don't have translations or to override them. In fact, this is how most math functions are defined for shaders.
### [Vertex]
Defines a fragment as being a vertex fragment.
### [Geometry(maxVertices)]
Defines a fragment as being a geometry fragment. The given max vertices are used to tell the geometry shader the max number of vertices that can be output by this stage. Note: Geometry shader stages only allow one geometry fragment.
### [Pixel]
Defines a fragment as being a pixel fragment.
### [Compute(x, y, z)]
Defines a fragment as being a compute shader fragment. The given parameters are used to define the local dispatch size of the shader. It's not expected that a user will define this in a fragment, but that it'll be defined via native during compositing.



***

The below attributes are used during compositing. They can be defined by a user but are not expected to be and may have adverse affects if used incorrectly.

### [EntryPoint]
Defines a function as being the entry point to the shader. This is set on the entry point function generated during compositing.
### [SpecConstant]
Defines a specialization constant variable. This is used to create a spec constant that is passed to any [SpecConstantInput] fragments that resolve as such.

All of these can easily be changed to different names in source if desired. See ZilchSpirVSettings.cpp
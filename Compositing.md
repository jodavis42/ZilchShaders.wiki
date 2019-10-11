ZilchFragments use a compositing system to build more complex shaders from reusable pieces. Data flow is controlled between fragments and shader stages by adding attributes to fields.

# 1. Basics: Inputs and Outputs
Attributes are roughly broken up into two categories: Inputs and Outputs. An input marks a field as requesting it's value to come from some other source. An output marks a field as a potential source to fulfill an input request. At compositing time, the inputs and outputs are evaluated in order to determine what the final composited script should be. Here's a simple example showing input/output attributes on between two scripts.

Given two input fragments:
```C#
class FragmentA
{
  [Output] var Uv : Real2;
  function Main() {}
}
class FragmentB
{
  [Input] var Uv : Real2;
  function Main() {}
}
```

When building the composite of [FragmentA, FragmentB], the resultant composited shader will look like:
```C#
class Result
{
  function Main()
  {
    var fragmentA = FragmentA();
    fragmentA.Main();
    var fragmentB = FragmentB();
    fragmentB.Uv = fragmentA.Uv;
    fragmentB.Main();
  }
}
```

As you can see, the input of fragment B's Uv field was fulfilled by fragment A's output.

The same is true for a more complicated scenario with more than 2 fragments:
```C#
class FragmentA
{
  [Output] var Time : Real;
  [Output] var Uv : Real2;
  [Output] var Color : Real4;
  function Main() {}
}
class FragmentB
{
  [Input] var Time : Real;
  [Input][Output] var Uv : Real2;
  function Main() {}
}
class FragmentC
{
  [Input] var Time : Real;
  [Input] var Uv : Real2;
  [Input] var Color : Real4;
  function Main() {}
}
```

which will result in the composite:
```C#
class Result
{
  function Main()
  {
    var fragmentA = FragmentA();
    fragmentA.Main();

    var fragmentB = FragmentB();
    fragmentB.Uv = fragmentA.Uv;
    fragmentB.Time = fragmentA.Time;
    fragmentB.Main();

    var fragmentC = FragmentC();
    fragmentC.Uv = fragmentB.Uv;
    fragmentC.Time = fragmentA.Time;
    fragmentC.Color = fragmentC.Color;
    fragmentC.Main();
  }
}
```

In this case you can see that fragment B takes in both Uv and Time, both of which were outputs from fragment A. Fragment takes in the Uv from fragment B as it was an output, but Time still comes from fragment A since fragment B only input it and didn't output. Likewise, fragment C takes in Color from fragment A.

The rough way inputs/outputs are fulfilled is as follows:
- When a field is an output, it's name and type are recorded as the last fragment to output this field.
- When a field is an input, if there's a recorded field with the same name and type then the fragment that output this last fulfills the input

# 2. Compositing with shader stages
As shaders are composed of multiple stages, compositing has to handle transferring data between stages as well. This is handled in the exact same was as between fragments within the same stage. For a simple shader pipeline, a shader is composed of 4 stages:
- Cpu
- Vertex
- Pixel
- Gpu

The Cpu and Gpu stages are defined when setting up ZilchShaders in native. These aren't real stages per say, but they make understanding the data flow easier.

The Cpu stage defines the vertex attribute inputs for the vertex shader. This often includes things like position, normal, etc... basically all of your mesh data. Note that this is specifically the vertex attribute inputs (per vertex data) and not to be confused with any global inputs (more later).

The gpu stage defines the special fields that the gpu can consume at the end of the rendering pipeline. Most commonly, these are just the various bound render targets.

Now when defining inputs and outputs, there's one layer of complexity, does an input/output relate to a fragment or to a stage? We'll look at the simplest case now, but this is fully customizable and described in the Attributes section.

Resolution of attributes is roughly resolved as following:
- Inputs come from a fragment output if available, otherwise a stage output is attempted.
- Outputs can map to any input in the following fragment or stage.
So and input maps to only one output, but an output can map to any available input.

So given a defined cpu stage that outputs Normal and Position and a gpu stage that takes in Color, the fragments:
```C#
class VertexA
{
  [Input][Output] var Position : Real3;
  [Output] var Color : Real4;
  function Main() {}
}

class VertexB
{
  [Input] var Position : Real3;
  [Input][Output] var Normal : Real3;
}

class PixelA
{
  [Input] var Position : Real3;
  [Input][Output] var Color : Real4;
}
```
will create the composited shaders:
```C#
class CompositedVertex
{
  [Input] var Position : Real3;
  [Input] var Normal : Real3;
  [Output] var Color : Real4;
  function Main()
  {
    var vertexA = VertexA();
    vertexA.Position = this.Position;
    vertexA.Main();
    
    var vertexB = VertexB();
    vertexB.Position = vertexA.Position;
    vertexB.Normal = this.Normal;
    vertexB.Main();
    
    this.Position = vertexA.Position;
    this.Normal = vertexB.Normal;
    this.Color = vertexB.Color;
  }
}
class CompositedPixel
{
  [Input] var Position : Real3;
  [Input][Output] var Color : Real4;
  function Main()
  {
    var pixelA = PixelA();
    pixelA.Position = this.Position;
    pixelA.Color = this.Color;
    pixelA.Main();
    
    this.Color = pixelA.Color;
  }
}
```

Unpacking this example is a bit more complicated so let's take this in smaller pieces.
First of all, notice that a composite now declared fields. These fields are what's used to actually transfer data between the shader stages. So in this case, the vertex stage takes in Position and Normal since the cpu stage defines them as outputs. Likewise, as both Position and Color are inputs in the Pixel stage and they're available outputs from the Vertex stage then these are both defined as outputs from the vertex stage. Note that while Normal was defined as an output of a vertex fragment, as no pixel fragment inputs it this is not transferred between stages.

Next notice that the variables on the composite are read from or written to in order to fulfill the fragment's demands. So when reading from the stage, the fragment's input is set from 'this' as seen for VertexA.Position and VertexB.Normal. When writing out the final stage output, the same 'this' variable is copied from whoever last output it.

Finally, observe how inputs/outputs are resolved when there's multiple possible sources. It's worth taking an extra minute to evaluate each. Also think about what would happen if VertexA and VertexB were swapped in the compositing order (remember, the last output wins).

# 3. Built-ins and Properties
In a typical shader, constant input data is also transferred via the use of ConstantBuffers or UniformBuffers. These are also available in ZilchShaders, but via two different mechanisms:
Built-Ins:
- A built-in is a special uniform described in advance by native. This is used to define known possible inputs that native wants to control how they're grouped together. Common things include camera data, frame time, and so on.
- Properties are any other input that the user wants that weren't pre-defined by native. These are all grouped into one uniform buffer per shader stage, the "material" uniform buffer.

Now input means more as it can also map to a built-in or property. Note that output doesn't care about these because they're constant values and hence can't be written to. Now an input will attempt to map to the different input types in order, stopping at the first one available:
1. A fragment input if any fragment in the current stage outputs the same field
2. A stage output if any previous stage outputs the same field
3. A built-in if the field matches any native defined buffer field
4. A property can always be created and hence this has no conditional

# 4. Hardware stages
There's a few special variables defined by the hardware that can't be controlled by the user. For instance, the VertexId in a vertex fragment is a special constant provided by the gpu at runtime.

A hardware input can be fulfilled the same way as any other input, only the order chosen is a bit different than before. In particular, a hardware input can be thought of as a mapping to a stage output, but a special one provided by the gpu. For this reason, a hardware input will map after fragment inputs but before stage inputs.

Hardware outputs are a bit of a more special case. Due to complications with compositing when an output is both a hardware output and a stage output, the special attribute [HardwareBuiltInOutput] is used to write to a hardware output. Note that the gpu stage inputs are not considered hardware outputs as they still fit within a programmable interface. 

# 5. Advanced attributes

With the given input/output mechanisms, it's possible to define very complex systems of data transferal, however the resolution order of attributes is fairly strict and not always what is desired. What if a stage input is actually preferable over a fragment input? What if an output should be for a fragment but not a stage? Luckily, this can all be controlled by the user by changing up the attributes. In actuality, [Input] and [Output] are aliases for more complicated attributes.

[Input] is actually defined as [FragmentInput][HardwareBuiltInOutput][StageInput][BuiltInInput][PropertyInput]. This attempts to fulfill each input type in order, stopping at the first one available.
[Output] is defined as [FragmentOutput][StageOutput]. Note that this means an output can fulfill both fragment and stage inputs.

Now how do these resolve together? Well an input can only match to an output of the same type, so a StageInput has to map to a StageOutput. So when resolving inputs, they're walked in order until the first matching output is found then resolution stops.

Logically this poses the question: Can I change the order? The answer is yes! Simply use these attributes in whatever order you want and the first resolved input will be used. So it's entirely possible to define an input as:
[StageInput][BuiltInInput][FragmentInput][PropertyInput]
or even something like
[PropertyInput][FragmentInput]
which is not useful as a property input is always possible to fulfill.
Note that this also allows dropping any attributes that aren't desired, so an input can only map to fragments or whatever you chose.

There's actually more available attributes then the ones covered so far, but these are the ones defined by [Input] and [Output]. The full list can be found over at [Attribute List](https://github.com/jodavis42/ZilchShaders/wiki/AttributesList).
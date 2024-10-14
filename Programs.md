GPULang allows for program assembly to take place during compile time, and provides a suite of validation to make sure your shader combinations can actually translate to a pipeline object at runtime. 

To declare a program, write:

```zig
program MyProgram
{
   ...
};
```

A program can compose different shaders and a render state into a semi-complete pipeline object.

```zig
render_state MyRenderState
{
    DepthTest = true;
};

program MyProgram
{
    RenderState = MyRenderState;
    VertexShader = MyVertexShader;
    PixelShader = MyPixelShader;
};
```

The above example will setup a program using MyVertexShader and MyPixelShader, using the render state called MyRenderState to compose a partially complete pipeline object. GPULang will then validate the bindings between these two shaders to ensure compatibility, and generate the necessary target language code for these shaders, given the program. 

GPULang will not try to change the interface between the shaders in a program for the sake of keeping a consistent interface.

To bind a shader to a program, a function must be declared as `entry_point`. Example:

```zig
entry_point
MyPixelShader(
    in UV : f32x2
) void
{
    var color = textureSample(Albedo, Sampler, UV);
    gplExportColor(color, Framebuffer.Color);
}
```
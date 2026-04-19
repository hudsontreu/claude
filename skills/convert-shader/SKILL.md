---
name: convert-shader
description: Converts GLSL shader code between different versions for use in different environments and platforms. Use when converting a fragment shader to a different version, such as adapting a fragment shader written in webgl version 100 for use in a Touchdesigner glsl-top as version 4.6.
allowed-tools: Edit, Read, Grep, WebFetch
---

## General Conversion Guidelines

When converting GLSL shader code:

1. Write the converted code to a new file. Do not edit the file you are referencing for conversion.
2. Consider the environment and the version it requires.
3. Consider how the coordinates are defined: `st`, `uv`, `vUV`, etc.
4. Consider how uniforms need to be configured.
5. Consider include statements. If you cannot find included functions, ask for direction to the code snippets.
6. If the shader includes extra, unused code, sampler imports, or variables definitions, you can avoid including it in the conversion. Aim to make the converted file clean and well organized. 

### GLSL Version Reference

A GLSL version reference can be found at: https://github.com/mattdesl/lwjgl-basics/wiki/glsl-versions

## TouchDesigner

- TouchDesigner uses GLSL version 4.60.
- It is best to incorporate all code from include statements in the shader file to avoid complexity in Touchdesigner. 
- Do not add a version definition (ie. "#version 460") at the top of the file as this will throw an error.

### Example Pixel Shader

Below is a simple pixel shader example for TouchDesigner:

```
// Example Pixel Shader

uniform float time;
uniform float blendAmount;

out vec4 fragColor;
void main()
{
	// Sample the input texture
	vec4 imageTexture = texture(sTD2DInputs[0], vUV.st);

	vec4 color = vec4(1.0, 0.0, 0.0, 1.0);
	vec4 color2 = vec4(0.1843, 0.0, 1.0, 1.0);

	vec4 colorOut = mix(color, color2, vUV.st.x);

	// Animate blend amount back and forth using time
	float animatedBlend = sin(time) * 0.5 + 0.5;
	colorOut = mix(colorOut, imageTexture, animatedBlend);

	fragColor = TDOutputSwizzle(colorOut);
}
```

### Additional References

Only view these if additional information is needed for conversion:

- [GLSL TOP Documentation](https://derivative.ca/UserGuide/GLSL_TOP)
- [Write a GLSL TOP Guide](https://derivative.ca/UserGuide/Write_a_GLSL_TOP)
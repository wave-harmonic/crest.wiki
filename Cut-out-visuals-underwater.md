If you wish to cut out any visuals from the underwater curtain, you have two possible solutions explained in this article.
There are several use cases for this technique. eg. You can use it to display a side view of the interior of a submarine in a game.

### Underwater mask
If you wish to cut out visuals with a mask, you have to make use of the stencil buffer. First you need to add this part into the *UnderwaterPostProcessor.shader* _SubShader_ brackets:

TODO: Look at https://answers.unity.com/questions/621279/using-the-stencil-buffer-in-a-post-process.html

```ShaderLab
Stencil {
	Ref 1
	Comp NotEqual
	Pass keep
}
```

Then create a new shader *UnderwaterMask.shader*:

```ShaderLab
Shader "Crest/Mask/Underwater Mask"
{
	SubShader{
		   Tags { "RenderType" = "Transparent" "ForceNoShadowCasting" = "True" }

		   Lighting Off

		   Stencil {
			   Ref 1
			   Comp always
			   Pass replace
		   }

		   CGPROGRAM
		   #pragma surface surf Lambert alpha nofog

		   struct Input {
			   fixed3 Albedo;
		   };

		   void surf(Input IN, inout SurfaceOutput o) {
			   o.Albedo = fixed3(1, 1, 1);
			   o.Alpha = 0;
		   }
		   ENDCG
	}
		FallBack "Diffuse"
}
```

Create a material with the new shader. Now any object with that material will cut out its own geometry from the underwater curtain and render the stuff that is behind it.

![A diagram showing what the underwater mask should look like](https://raw.githubusercontent.com/wiki/crest-ocean/data/cut-out-visuals-underwater-diagram.png)

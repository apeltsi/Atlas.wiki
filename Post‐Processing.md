Atlas features a customizable render pipeline, allowing you to create your own graphical effects or using pre-existing ones.

# Adding Effects

```cs
Renderer.AddPostProcessEffect(new FXAAEffect(), 3); // Add a FXAA effect on layer 3
```

If you're not using any layers (meaning that all of your entities are on layer 0) you can just use

```cs
Renderer.AddPostProcessEffect(new FXAAEffect()); // Add a FXAA effect on layer 1
```
to add a the effect onto layer 1, which is the second layer. This means that the effect will be applied after all of your entities on layer 0.

# List of Builtin Effects

* `FXAAEffect` - A simple and fast anti aliasing filter
* `BloomEffect` - A bloom effect
* `BlurEffect` - A blur effect (can be bypassed)
* `ShaderEffect` - A simple effect that will render the screen with the given shader

# Bypass Effects

Bypass effects will not render the output of the effect onto the screen, but instead exposes the framebuffer with the output texture so that you can use the texture for other purposes. (An example use-case would be for a UI element that blurs the elements behind it)
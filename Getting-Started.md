# Getting Started

Let's start by simply opening a window with Atlas! We can then build upon this codebase and explore different concepts in Atlas.
> Also, if you have any trouble with Atlas or this Wiki, post an issue!

## Already Familiar with Atlas?

If you're already familiar with Atlas, or just prefer to get started quickly, you can install the [template package](https://www.nuget.org/packages/SolidCode.Atlas.Templates/) and run:
```bash
dotnet new atlas-empty
```
to generate a new empty Atlas project. 


## Create a .NET Project

Atlas currently supports .NET 6 & 7. You can get started by creating a C# console App. 

## Installing Atlas

To get started, we recommend downloading the SolidCode.Atlas NuGet package.

## Opening a Window

The first thing you should always do in an app using Atlas is to Call `Atlas.UseLogging()`. Not calling this method instantly when your app starts could lead to unexpected problems & longer startup times.

Next, to open a window we simply have to start Atlas. Let's do it in our Main() method.

Starting Atlas is separated into two methods: `Atlas.StartCoreFeatures([Window Name])` and `Atlas.Start()`. This allows you to call the `StartCoreFeatures()` method first, which gives you access to some of the Atlas APIs such as the `AssetManager`. 

After calling `StartCoreFeatures()`, we'll simply call `Start()`, which will actually start the framework.

```cs
using SolidCode.Atlas;
public static void Main()
{
    Atlas.UseLogging();
    Atlas.StartCoreFeatures("Hello World!");
    Atlas.Start();
}
```

# Rendering a Texture

So while having a window is pretty cool, having a window with a texture would be even cooler! So let's do just that.
But first, we'll have to assign that texture to an Entity.


## Creating Your First Entity

Creating a window is pretty simple. You just call the Entity constructor, with a name, like so:

```cs
using SolidCode.Atlas;
using SolidCode.Atlas.ECS;
public static void Main()
{
    Atlas.StartCoreFeatures("Hello World!");
    Entity e = new Entity("Hi World!");
    Atlas.Start();
}
```

## Adding Components

If you have ever used Unity before, this part will feel very familiar. Atlas entities can have Components, with different functions. And in our case, we want to render something with our Entity, so we can do that by adding a rendering component. In our case, we just want to render a simple texture so we'll use the `SpriteRenderer`.

We can add it to our entity by calling the `AddComponent<Component>()` method on our entity. Let's try it out!

```cs
using SolidCode.Atlas;
using SolidCode.Atlas.ECS;
public static void Main()
{
    Atlas.StartCoreFeatures("Hello World!");
    Entity e = new Entity("Hi World!");
    e.AddComponent<SpriteRenderer>();
    Atlas.Start();
}
```

If you run your project now you should see something like:
![Example](https://github.com/apeltsi/Atlas/assets/49206921/4845af69-8400-44e4-aa74-9fa9d94697d5)

# Loading a Texture with Atlas

So, obviously, we don't want to have a big Error sign as our texture. So let's load our own texture instead. And while we're at it, why don't we make ourselves familiar with the Atlas AssetManager & AtlasTools? 

## Installing AtlasTools

To install AtlasTools you'll first have to install toktx. [Download it here!](https://github.com/KhronosGroup/KTX-Software/releases)
> NOTE: Make sure that toktx is in your path so that AtlasTools can find it!

Next, you'll want to grab the latest release of the AtlasTools CLI. [NuGet Release](https://www.nuget.org/packages/atlastools)

## Compiling Your First Asset

AtlasTools will compile all assets inside the `assets` subdirectory, and output the assets as a AssetPack file, into the `assetpacks` subdirectory. So lets start by adding some assets. So inside your project create a `assets` directory, then create another `assets` subdirectory inside it (`assets/assets`). Next add any 32bit(RGBA) PNG picture into this folder. 

Next we'll have to tell AtlasTools what files to compile, and what our `AssetPack` will be named. For the purposes of this tutorial you can just copy the below text into a file named "main.assetpack.json" placed in your `assets` folder.


```json
{
  "version": "1.0",
  "optimizeFor": "speed",
  "include": ["**/*.*"],
  "excludeExtensions": []
}
```

Your folder-structure should now look like this:

![Folder Structure](https://github.com/apeltsi/Atlas/assets/49206921/3543a3cd-4a5a-4bfd-a3c5-561a779a7e37)

Now, inside the root of your project run `atlastools compile`. You should see AtlasTools generate a new directory in your project named `assetpacks`. This is where all of your compiled assets live. (You may ignore this directory in your version control)

## Project Configuration

Now that we have our compiled assets, we'll also want to copy them to our output directory. You can either do this in your IDE by selecting the `assetpacks` folder and marking it as `CopyToOutputDirectory`, OR by adding the following to your csproj file:
```xml
  <ItemGroup> 
    <Content Include="assetpacks\**">
      <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </Content>
  </ItemGroup>


```

## Loading Your Asset

You'll now be able to load your asset by calling the `AssetManager.GetTexture("[NAME OF YOUR FILE EXCLUDING EXTENSION]")`.

> Remember that Atlas won't include the extension in the asset name. So if your sprite is named `Example.png`, then you'll want to load `Example`

We can assign the texture like so:

```cs
using SolidCode.Atlas;
using SolidCode.Atlas.ECS;
public static void Main()
{
    Atlas.StartCoreFeatures("Hello World!");
    Entity e = new Entity("Hi World!");
    SpriteRenderer sr = e.AddComponent<SpriteRenderer>();
    sr.Sprite = AssetManager.GetTexture("[NAME OF YOUR FILE EXCLUDING EXTENSION]");
    Atlas.Start();
}
```

# Making Your Own Components

Components are crucial when wanting to add logic & interactivity to your apps or games. If you've ever used Unity, you'll once again feel right at home.

Let's take a look at a some methods!

```cs
using SolidCode.Atlas.ECS;
public class MyComponent : Component {
    public void Start() {
        // Start is called on the first tick. So either on App start or on the first tick of the entity being created
    }

    public void Tick() {
        // Tick is called at a set frequency (100 times per second by default). Although performance might impact the actual rate
        // (Similar to Unity's FixedUpdate)
        // You can change the rate by calling TickManager.SetThreadFrequency([Frequency])
    }

    public void SimulationTick() {
        // In some cases you might want to update some components at different rates.
        // If this is the case, you can create your own "TickThreads", A tick thread has a name, "Simulation" in this case, and a tick frequency
        // You can configure your TickThreads in the FrameworkConfiguration passed to StartCoreFeatures
        // The default "Tick" thread is named "Main"
    }

    public void Update() {
        // Update is called before rendering a frame
    }

    public void OnEnable() {
        // Called when a component is enabled
    }

    public void OnDisable() {
        // Called when a component is disabled
    }

    public void OnRemove() {
        // Called when an entity or component is removed
    }
}

```

# Useful features

Here is a list of some useful & basic features not covered in this tutorial

* [Time Class](https://github.com/apeltsi/Atlas/wiki/Time)
* [Audio Class](https://github.com/apeltsi/Atlas/wiki/Audio)
* [Input Class](https://github.com/apeltsi/Atlas/wiki/Input)
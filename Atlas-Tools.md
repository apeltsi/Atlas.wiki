Atlas Tools exists to simplify many steps in your pipeline (hopefully!). Atlas Tools, like Atlas, is still early in development and only features a few basic, but really useful features so far. 

# Asset Management with Atlas Tools

Atlas Tools can easily package your assets, just run `atlastools compile` to quickly compile all of your assets into their corresponding assetpacks. This command will also, on the fly, convert all files into their corresponding runtime formats without modifying the source files. 

> [Check out the AssetPacks article for more info](https://github.com/apeltsi/Atlas/wiki/AssetPacks)

## File conversion table

Atlas Tools will convert the following files by default

| Original Type | Converted Type      | Description                                                                                                |
|---------------|---------------------|------------------------------------------------------------------------------------------------------------|
| PNG           | KTX                 | Image files will be converted into KTX files as Atlas currently doesn't support loading PNG files.         |
| HLSL          | SPIR-V source files | Normal HLSL shaders & Compute HLSL shaders will be compiled into SPIR-V files for maximized compatibility. |

## Optional parameters

| Parameter        | Description                                          |
|------------------|------------------------------------------------------|
| -r or --readtest | Tests how long decompression & reading of files take |
| --no-map         | Disables the generation of a AssetMap file           |
utility to import and load lists of `Vector3` or `obj` files and help rendering them

### creating your 3D meshes

there are two different ways to import 3D meshes, using a list of `Vector3` and an `obj` file:

```csharp
new Mesh(FilePath, X, Y, Origin, Layer)
new Mesh(Vetrices, X, Y, Origin, Layer)
```

you can also add an optional parameter which will deny some points if a certain file renders too much objects, not recommended for use

there are plenty query methods you can use in order to have miscellaneous information about your mesh:

```csharp
Mesh.getFilePath() // only works when using an obj file
Mesh.getVetrices()
Mesh.getPosition()
Mesh.getOrigin()
Mesh.getLayer()
```

### rendering your mesh

you can then render your mesh using the command `Mesh.Render()`. it will output the list of `Sprite` used when making the mesh

this command takes various parameters:

`StartTime`: the moment your mesh will appear

`EndTime`: the moment your mesh will disappear

`RevolutionDuration`: the time it will take to make an entire revolution

`Scale`: the scale of the mesh

`Tilt`: the tilt of the mesh (positive and non-zero real, the closer it's getting to 0, the straighter it gets)

`SpriteScale`: the scale of the sprites

`SpritePath`: the path of the sprites

there also are optional parameters:

`ImageRotation = false`: rotates the sprites when the mesh is rotating

`AutoFade = true`: fade in at the beginning and fade out at the end, recommended not to use when dealing with fading the sprites

`AutoScale = true`: scale the sprite automatically, recommended not to use when dealing with scaling the sprites

`Revolution = true`: rotates the mesh rather rather than just rendering it
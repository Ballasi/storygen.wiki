### loading a font

you can call a font for you to use using the following command:
```csharp
Text.LoadFont(FontName, Size)
```
this will search for the font stored in your computer with the name `FontName`, make sure it's installed. `Size` is in pixels

### saving the png files

your text will automatically be saved into the folder `sb\text\`. if you want to change the path it will be saved to, use the following command:
```csharp
Text.ChangePath(Path)
```

### writing a sentence

in order to write a sentence with a certain `Font`, you can use the following command:

```csharp
Font.WriteSentence(Text, Time, Position, Origin, Layer, Alignment)
```

`Position` is a `Vector2` and tells where your sprite will appear.

`Alignment` is a `TextAlign` type that can be `TextAlign.Left`, `TextAlign.Centre` or `TextAlign.Right` and give the alignment of the text

you can also add two optional parameters `ScaleSprite = true`, `CharByChar = true` and `Size = 480.0 / 1080.0` which automatically give a Scale affectation to your sprite and modifies the sizes of the sprites. it's not recommended to change Size as it's adapted to 1080p screens

this commands outputs a `Sentence` object

### sentences

a `Sentence` type take three values

`Sentence.Size` gives you the width of the sentence

`Sentence.Sprites` gives you a list of `Sprite` involved in the making of your sentence

`Sentence.Alignment` gives you the alignment of your text in a `TextAlign` type. see above

`Sentence.Length` gives you the number of character in the sentence, not counting any spaces

if you need to retrieve the original position of one of the sprite located in the `Sentence.Sprites` list, you can use `Sprite.getX()` and `Sprite.getY()`
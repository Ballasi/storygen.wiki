## basics of programming

### creating a sprite

creating a sprite is easy; all layers have already been determined. you can create a sprite in these layers simply by using the `.CreateSprite()` command. this command can be used using theses methods:
```
Layer.CreateSprite(Path, Origin);
Layer.CreateSprite(Path, Origin, InitialX, InitialY);
Layer.CreateAnimation(Path, Origin, FrameCount, FrameDelay, LoopType);
Layer.CreateAnimation(Path, Origin, FrameCount, FrameDelay, LoopType, InitialX, InitialY);
```
Layer are all either `Background`, `Fail`, `Pass`, `Foreground`. More [here](https://osu.ppy.sh/wiki/Storyboard_Scripting_General_Rules#Layers).

### more soon
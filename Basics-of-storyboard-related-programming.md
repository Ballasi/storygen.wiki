# basics of programming

### creating a sprite

creating a sprite is easy; all layers have already been determined. you can create a sprite in these layers simply by using the `.CreateSprite()` command. this command can be used using theses methods:
```
layer.CreateSprite(Path, Origin);
layer.CreateSprite(Path, Origin, InitialX, InitialY);
layer.CreateAnimation(Path, Origin, FrameCount, FrameDelay, LoopType);
layer.CreateAnimation(Path, Origin, FrameCount, FrameDelay, LoopType, InitialX, InitialY);
```

### more soon
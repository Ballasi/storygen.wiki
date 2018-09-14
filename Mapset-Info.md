enables you to query beatmaps (difficulties) and mapset information through the `Mapset` class

### mapset and beatmaps informations

you can get an array list of `Beatmaps` using the `Mapset.getBeatmaps()` functions

there are also miscellaneous commands you can use to retrieve any information:

```csharp
Mapset.BeatDuration
Mapset.getArtistName()
Mapset.getTitle()
Mapset.getCreator()
Mapset.getBPM()
Mapset.getBPMAt(Time)
Mapset.getBeatDurationAt(Time)
```

you could pick any beatmaps you want in order to make sprites on certain difficulties when retrieving for `Beatmap.getDifficultyName()`. it is recommended to use a `foreach (Beatmap Beatmap in Mapset.getBeatmaps())` to reach out to the various difficulties available in your mapset

in order to create sprites on a certain difficulty, you can use the following commands:

```csharp
Beatmap.Layer.CreateSprite()
Beatmap.Layer.CreateAnimation()
```

for more informations about the `CreateSprite()` and `CreateAnimation()` function, check out [the basics commands](https://github.com/Zerss/storygen/wiki/Basics-of-storyboard-related-programming#creating-a-sprite)

there are also miscellaneous commands you can use to retrieve any information:

```csharp
Beatmap.getBPMAt(Time)
Beatmap.getSliderVelocityAt(Time)
```

when on a certain beatmap, you can query its hitobjects in an array list of `HitObject` using `Beatmap.HitObjects`. it is recommended to use a `foreach (HitObject HitObject in Beatmap.HitObjects)` to reach out to the various hitobjects of your difficulty

### hitobjects

**WARNING**: this part is still in development, meaning there will be missing features, what's written is what's available and the wiki will be updated for each updates

there is three types of hitobjects currently supported, `HitObjectType.Circle`, `HitObjectType.Slider` and `HitObjectType.Spinner` (_note: mania still isn't supported_)

you can query various information about the hitobject such as its start time, using `HitObject.StartTime`, its end time, using `HitObject.EndTime` its type, using `HitObject.getType()` or its combo color, using `HitObject.Color`

to retrieve any information about cursor positioning, simply use `HitObject.getInitialPosition()` or `HitObject.PositionAt(Time)` (_note: there isn't a slider support on the second function_)
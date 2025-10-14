---
aliases:
  - dockers
  - Dockers
  - docker
---
```python
dockers_list = Krita.dockers()
dockers_list.sort(key=lambda x: x.objectName())

print("# Dockers")
for i in dockers_list:
	id = i.objectName()
	name = i.windowTitle()
	print(f'> {id=}\n+ {name=}')
```
# Dockers

> id='AnimationCurvesDocker'

+ name='Animation Curves'

> id='ArrangeDocker'

+ name='Arrange'

> id='ArtisticColorSelector'

+ name='Artistic Colour Selector'

> id='ChannelDocker'

+ name='Channels'

> id='ColorSelectorNg'

+ name='Advanced Colour Selector'

> id='CompositionDocker'

+ name='Compositions'

> id='DigitalMixer'

+ name='Digital Colours Mixer'

> id='GamutMask'

+ name='Gamut Masks'

> id='GridDocker'

+ name='Grid and Guides'

> id='HistogramDocker'

+ name='Histogram'

> id='History'

+ name='Undo History'

> id='KisLayerBox'

+ name='Layers'

> id='LogDocker'

+ name='Log Viewer'

> id='LutDocker'

+ name='LUT Management'

> id='OnionSkinsDocker'

+ name='Onion Skins'

> id='OverviewDocker'

+ name='Overview'

> id='PaletteDocker'

+ name='Palette'

> id='PatternDocker'

+ name='Patterns'

> id='PresetDocker'

+ name='Brush Presets'

> id='PresetHistory'

+ name='Brush Preset History'

> id='RecorderDocker'

+ name='Recorder'

> id='SmallColorSelector'

+ name='Small Colour Selector'

> id='Snapshot'

+ name='Snapshot Docker'

> id='SpecificColorSelector'

+ name='Specific Colour Selector'

> id='StoryboardDocker'

+ name='Storyboard'

> id='SvgSymbolCollectionDocker'

+ name='Symbol Libraries'

> id='TasksetDocker'

+ name='Task Sets'

> id='TimelineDocker'

+ name='Animation Timeline'

> id='ToolBox'

+ name='Toolbox'

> id='TouchDocker'

+ name='Touch Docker'

> id='WideGamutColorSelector'

+ name='Wide Gamut Colour Selector'

> id='comics_project_manager_docker'

+ name='Comics Manager'

> id='lastdocumentsdocker'

+ name='Last Documents Docker'

> id='mixer_slider_docker'

+ name='Mixer Slider Docker'

> id='quick_settings_docker'

+ name='Quick Settings Docker'

> id='sharedtooldocker'

+ name='Tool Options'
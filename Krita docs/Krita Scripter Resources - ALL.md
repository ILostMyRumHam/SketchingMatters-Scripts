```python 
types = ['pattern', 'gradient', 'brush', 'preset', 'palette', 'workspace']

types.sort()

for t in types:
    resource_dict = Krita.instance().resources(t)
    tit = t.title() if t != "brush" else "Brushe"

    print("# " + tit + "s")

    for i in resource_dict.keys():
        name = i
        tp = resource_dict[i].type()
        file = resource_dict[i].filename()

        print(f'> {name=}\n+ {file=}\n+ type={tp}')

```

According to legacy Krita documentation, the following type names are valid for use with the resources() function.
+ 'pattern': a raster image representing a pattern
+ 'gradient': a gradient
+ 'brush': a brush tip
+ 'preset': a brush preset
+ 'palette': a color set
+ 'workspace': a workspace definition.

Source: https://api.kde.org/legacy/krita/html/Resource_8h_source.html 
Line: 48

# [[Krita Scripter Brushes|Brushes]]

> name='3_eroded'

+ file='chalk_chisel_random_small.gih'

+ type=brushes

> name='A -2 Sparkle 3'

+ file='bristles_grouped.gbr'

+ type=brushes

> name='A-4 Forest'

+ file='floor.gih'

+ type=brushes

> name='A-4 random vegetal2'

+ file='random-vegetal.gih'

+ type=brushes

> name='A_craqules'

+ file='crackles.gbr'

+ type=brushes

> name='Chalk Chisel'

+ file='chalk_chisel.gih'

+ type=brushes

> name='Chalk Chisel Random'

+ file='chalk_chisel_random.gih'

+ type=brushes

> name='Chisel Bent Rough'

+ file='chisel_bent_rough.gih'

+ type=brushes

> name='Circle Hard Eroded'

+ file='circle_hard_eroded.gih'

+ type=brushes

> name='Craig_02'

+ file='Craig_02.png'

+ type=brushes

> name='DA_RGBA bluegreen_small'

+ file='DA_RGBA bluegreen_small.png'

+ type=brushes

> name='DA_RGBA bluegreen_small1'

+ file='DA_RGBA bluegreen_small1.png'

+ type=brushes

> name='DA_Triangle grain'

+ file='DA_Triangle grain.png'

+ type=brushes

> name='GIMP Brush Pipe'

+ file='fairy-dust.gih'

+ type=brushes

> name='Graphite Grain'

+ file='graphite_grain.gih'

+ type=brushes

> name='Grass'

+ file='grass.gih'

+ type=brushes

> name='Grass Patch'

+ file='grass_patch.gih'

+ type=brushes

> name='Hearts'

+ file='hearts.gih'

+ type=brushes

> name='Mountain_Brush_01'

+ file='Mountain_Brush_01.png'

+ type=brushes

> name='Mountains Distant'

+ file='mountains_distant.gih'

+ type=brushes

> name='P_Graphite Black Grass'

+ file='noise.gih'

+ type=brushes

> name='Paint Splats'

+ file='paint_splats.gih'

+ type=brushes

> name='RGBA anim 01'

+ file='RGBA anim 01.gih'

+ type=brushes

> name='Rock Light'

+ file='rock_light.gih'

+ type=brushes

> name='Rock Pitted'

+ file='rock_pitted.gih'

+ type=brushes

> name='S_Splats 2'

+ file='splats_large.gih'

+ type=brushes

> name='Snow'

+ file='snow.gih'

+ type=brushes

> name='U Circle shape 5'

+ file='bokey_circle.gbr'

+ type=brushes

> name='Water Still'

+ file='water_still.gih'

+ type=brushes

> name='Watercolor'

+ file='watercolor.gih'

+ type=brushes

> name='abominable_snowman'

+ file='abominable_snowman.png'

+ type=brushes

> name='bamboo_leaves_random'

+ file='bamboo_leaves_random.gih'

+ type=brushes

> name='bristle'

+ file='bristle.png'

+ type=brushes

> name='bristles_chisel_dense'

+ file='bristles_chisel_dense.png'

+ type=brushes

> name='bristles_circle_dense'

+ file='bristles_circle_dense.png'

+ type=brushes

> name='bristles_circle_medium'

+ file='bristles_circle_medium.png'

+ type=brushes

> name='bristles_circle_random'

+ file='bristles_circle_random.gih'

+ type=brushes

> name='bristles_circle_sparse'

+ file='bristles_circle_sparse.png'

+ type=brushes

> name='bristles_circle_variable'

+ file='bristles_circle_variable.svg'

+ type=brushes

> name='chalk'

+ file='chalk.png'

+ type=brushes

> name='chalk_round_hard'

+ file='chalk_round_hard.png'

+ type=brushes

> name='chalk_sparse'

+ file='chalk_sparse.png'

+ type=brushes

> name='chisel_dense_smear'

+ file='chisel_dense_smear.png'

+ type=brushes

> name='chisel_eroded'

+ file='chisel_eroded.png'

+ type=brushes

> name='chisel_knife'

+ file='chisel_knife.gbr'

+ type=brushes

> name='chisel_soft'

+ file='chisel_soft.png'

+ type=brushes

> name='chisel_streaks'

+ file='chisel_streaks.png'

+ type=brushes

> name='deevad_vegetal-stylised_colormask_01'

+ file='vegetal_stylised.gih'

+ type=brushes

> name='flat-tip-dirty'

+ file='random-debris.gbr'

+ type=brushes

> name='freckles'

+ file='freckles.png'

+ type=brushes

> name='gradient'

+ file='gradient.png'

+ type=brushes

> name='hair'

+ file='hair.png'

+ type=brushes

> name='leaves'

+ file='leaves.png'

+ type=brushes

> name='leaves-scattered'

+ file='leaves-scattered.svg'

+ type=brushes

> name='oil_bristle'

+ file='oil_bristle.png'

+ type=brushes

> name='oil_knife'

+ file='oil_knife.png'

+ type=brushes

> name='plain_rake'

+ file='plain_rake.png'

+ type=brushes

> name='rake_dense'

+ file='rake_dense.png'

+ type=brushes

> name='rake_dotted'

+ file='rake_dotted.png'

+ type=brushes

> name='rake_flat'

+ file='rake_flat.png'

+ type=brushes

> name='rake_sparse'

+ file='rake_sparse.png'

+ type=brushes

> name='random-stroke'

+ file='impressionism_brush.gih'

+ type=brushes

> name='random_particles'

+ file='random_particles.png'

+ type=brushes

> name='rock'

+ file='rock.png'

+ type=brushes

> name='rock_scraped'

+ file='rock_scraped.gih'

+ type=brushes

> name='scales'

+ file='scales.png'

+ type=brushes

> name='scratches_rough'

+ file='scratches_rough.gih'

+ type=brushes

> name='scribbles'

+ file='scribbles.png'

+ type=brushes

> name='shapes_mech_random'

+ file='shapes_mech_random.gih'

+ type=brushes

> name='shapes_round_random'

+ file='shapes_round_random.gih'

+ type=brushes

> name='shapes_spiked_random'

+ file='shapes_spiked_random.gih'

+ type=brushes

> name='smear_paint'

+ file='smear_paint.png'

+ type=brushes

> name='smoke'

+ file='smoke.png'

+ type=brushes

> name='sparkle'

+ file='sparkle.png'

+ type=brushes

> name='spike_blob'

+ file='spike_blob.png'

+ type=brushes

> name='spike_eroded'

+ file='spike_eroded.png'

+ type=brushes

> name='spines'

+ file='spines.png'

+ type=brushes

> name='splat_dots'

+ file='splat_dots.png'

+ type=brushes

> name='square_eroded'

+ file='square_eroded.png'

+ type=brushes

> name='square_rough'

+ file='square_rough.png'

+ type=brushes

> name='square_rough_lightgrey'

+ file='square_rough_lightgrey.png'

+ type=brushes

> name='starfield'

+ file='starfield.png'

+ type=brushes

> name='tree flowers speedpainting strokes'

+ file='vegetal.gbr'

+ type=brushes

> name='triangle'

+ file='triangle.svg'

+ type=brushes

# [[Krita Scripter Gradients|Gradients]]

> name='0. Foreground to Background'

+ file='Foreground to Background.svg'

+ type=gradients

> name='1. Foreground to Transparent'

+ file='Foreground to Transparent.svg'

+ type=gradients

> name='BG-Krita2. Gradient background for brush preset icons.'

+ file='BG-Krita2.ggr'

+ type=gradients

> name='GPS FG Glare'

+ file='GPS-FG-Glare.ggr'

+ type=gradients

> name='GPS Fire Blueish'

+ file='GPS-Fire-Blueish.ggr'

+ type=gradients

> name='GPS Fire Burning Cloud'

+ file='GPS-Fire-Burning-Cloud.ggr'

+ type=gradients

> name='GPS Fire Dust'

+ file='GPS-Fire-Dust.ggr'

+ type=gradients

> name='GPS Fire Dust Blended'

+ file='GPS-Fire-Dust-Blended.ggr'

+ type=gradients

> name='GPS Fire Incandescent'

+ file='GPS-Fire-Incandescent.ggr'

+ type=gradients

> name='GPS Fire Life Span'

+ file='GPS-Fire-Life-Span.ggr'

+ type=gradients

> name='GPS Haze and Atmosphere'

+ file='GPS-Haze-and-Atmosphere.ggr'

+ type=gradients

> name='GPS Light Saber (Use FG color)'

+ file='GPS-Light-Saber-_Use-FG-color_.ggr'

+ type=gradients

> name='GPS Nature Pure greens'

+ file='GPS-Nature-Pure-greens.ggr'

+ type=gradients

> name='GPS Nature browns copy'

+ file='GPS-Nature-browns-copy.ggr'

+ type=gradients

> name='GPS Nature random greens'

+ file='GPS-Nature-random-greens.ggr'

+ type=gradients

> name='GPS Nature_Grass'

+ file='GPS-Nature_Grass.ggr'

+ type=gradients

> name='GPS Simple Smoke'

+ file='GPS-Simple-Smoke.ggr'

+ type=gradients

> name='GPS Steel Bars'

+ file='GPS-Steel-Bars.ggr'

+ type=gradients

> name='GPS eye (Blue)'

+ file='GPS-eye-_Blue_.ggr'

+ type=gradients

# [[Krita Scripter Palettes|Palettes]]

> name='Animation Color Set'

+ file='animation-color-set.gpl'

+ type=palettes

> name='Concept-cookie'

+ file='concept-cookie.gpl'

+ type=palettes

> name='Default'

+ file='default.gpl'

+ type=palettes

> name='Gradient'

+ file='gradient.gpl'

+ type=palettes

> name='Markers'

+ file='marker.gpl'

+ type=palettes

> name='PixelArt 16'

+ file='pixelart-16.gpl'

+ type=palettes

> name='PixelArt 32'

+ file='pixelart-32.gpl'

+ type=palettes

> name='Ps'

+ file='ps.gpl'

+ type=palettes

> name='Swatch CMYK'

+ file='swatch-cmyk.gpl'

+ type=palettes

> name='Swatch RGB'

+ file='swatch-rgb.gpl'

+ type=palettes

> name='Swatch colored grey'

+ file='swatch-colored-grey.gpl'

+ type=palettes

> name='Swatches'

+ file='swatche.gpl'

+ type=palettes

> name='Web'

+ file='web.gpl'

+ type=palettes

# [[Krita Scripter Patterns|Patterns]]

> name='01_canvas.png'

+ file='01_canvas.png'

+ type=patterns

> name='02_rough-canvas.png'

+ file='02_rough-canvas.png'

+ type=patterns

> name='02b_WoofTissue.png'

+ file='02b_WoofTissue.png'

+ type=patterns

> name='03_default-paper.png'

+ file='03_default-paper.png'

+ type=patterns

> name='04_paper-C-grain.png'

+ file='04_paper-C-grain.png'

+ type=patterns

> name='05_paper-torchon.png'

+ file='05_paper-torchon.png'

+ type=patterns

> name='06_hard-grain.png'

+ file='06_hard-grain.png'

+ type=patterns

> name='08_bump-relief.png'

+ file='08_bump-relief.png'

+ type=patterns

> name='09_drawed_crosshatched.png'

+ file='09_drawed_crosshatched.png'

+ type=patterns

> name='09b_drawed-CrossedLines.png'

+ file='09b_drawed-CrossedLines.png'

+ type=patterns

> name='10_drawed_dotted.png'

+ file='10_drawed_dotted.png'

+ type=patterns

> name='11_drawed_furry.png'

+ file='11_drawed_furry.png'

+ type=patterns

> name='12_drawed_vertical.png'

+ file='12_drawed_vertical.png'

+ type=patterns

> name='13_drawed_swirl.png'

+ file='13_drawed_swirl.png'

+ type=patterns

> name='14_texture-rock.png'

+ file='14_texture-rock.png'

+ type=patterns

> name='15_texture-rockB.png'

+ file='15_texture-rockB.png'

+ type=patterns

> name='16_texture-woody.png'

+ file='16_texture-woody.png'

+ type=patterns

> name='17_texture-melt.png'

+ file='17_texture-melt.png'

+ type=patterns

> name='18_texture-bark.png'

+ file='18_texture-bark.png'

+ type=patterns

> name='18b_WaveFlex.png'

+ file='18b_WaveFlex.png'

+ type=patterns

> name='19_texture-crackle.png'

+ file='19_texture-crackle.png'

+ type=patterns

> name='20_texture-vegetal.png'

+ file='20_texture-vegetal.png'

+ type=patterns

> name='21_texture-chainmail.png'

+ file='21_texture-chainmail.png'

+ type=patterns

> name='22_texture-reptile.png'

+ file='22_texture-reptile.png'

+ type=patterns

> name='23-dynamic-screentone-A.png'

+ file='23-dynamic-screentone-A.png'

+ type=patterns

> name='24-dynamic-screentone-B.png'

+ file='24-dynamic-screentone-B.png'

+ type=patterns

> name='25-dynamic-screentone-C.png'

+ file='25-dynamic-screentone-C.png'

+ type=patterns

> name='26_brush-marks.png'

+ file='26_brush-marks.png'

+ type=patterns

> name='Abstract_lines.png'

+ file='Abstract_lines.png'

+ type=patterns

> name='Canvas 04'

+ file='Crumpled_Paper.pat'

+ type=patterns

> name='Cross01.pat'

+ file='Cross01.pat'

+ type=patterns

> name='Cross02.pat'

+ file='Cross02.pat'

+ type=patterns

> name='Cross03.pat'

+ file='Cross03.pat'

+ type=patterns

> name='Cross04.pat'

+ file='Cross04.pat'

+ type=patterns

> name='Cross05.pat'

+ file='Cross05.pat'

+ type=patterns

> name='Cross06.pat'

+ file='Cross06.pat'

+ type=patterns

> name='Cross07.pat'

+ file='Cross07.pat'

+ type=patterns

> name='DITH 0202 CLUS'

+ file='DITH_0202_CLUS.pat'

+ type=patterns

> name='DITH 0202 GEN '

+ file='DITH_0202_GEN_.pat'

+ type=patterns

> name='DITH 0202 HORZ'

+ file='DITH_0202_HORZ.pat'

+ type=patterns

> name='DITH 0202 VERT'

+ file='DITH_0202_VERT.pat'

+ type=patterns

> name='DITH 0404 ALT '

+ file='DITH_0404_ALT_.pat'

+ type=patterns

> name='DITH 0404 BL22'

+ file='DITH_0404_BL22.pat'

+ type=patterns

> name='DITH 0404 CLUS'

+ file='DITH_0404_CLUS.pat'

+ type=patterns

> name='DITH 0404 CURL'

+ file='DITH_0404_CURL.pat'

+ type=patterns

> name='DITH 0404 DIAG'

+ file='DITH_0404_DIAG.pat'

+ type=patterns

> name='DITH 0404 ELL2'

+ file='DITH_0404_ELL2.pat'

+ type=patterns

> name='DITH 0404 ELL3'

+ file='DITH_0404_ELL3.pat'

+ type=patterns

> name='DITH 0404 ELLS'

+ file='DITH_0404_ELLS.pat'

+ type=patterns

> name='DITH 0404 GEN '

+ file='DITH_0404_GEN_.pat'

+ type=patterns

> name='DITH 0404 HORZ'

+ file='DITH_0404_HORZ.pat'

+ type=patterns

> name='DITH 0404 SHUR'

+ file='DITH_0404_SHUR.pat'

+ type=patterns

> name='DITH 0404 SLIC'

+ file='DITH_0404_SLIC.pat'

+ type=patterns

> name='DITH 0404 VERT'

+ file='DITH_0404_VERT.pat'

+ type=patterns

> name='DITH 0404 WAV2'

+ file='DITH_0404_WAV2.pat'

+ type=patterns

> name='DITH 0404 WAVE'

+ file='DITH_0404_WAVE.pat'

+ type=patterns

> name='DITH 0404 ZORO'

+ file='DITH_0404_ZORO.pat'

+ type=patterns

> name='DITH 0808 BL22'

+ file='DITH_0808_BL22.pat'

+ type=patterns

> name='DITH 0808 BL22 V'

+ file='DITH_0808_BL22_v.pat'

+ type=patterns

> name='DITH 0808 BUBL'

+ file='DITH_0808_BUBL.pat'

+ type=patterns

> name='DITH 0808 CIRC'

+ file='DITH_0808_CIRC.pat'

+ type=patterns

> name='DITH 0808 CLUS'

+ file='DITH_0808_CLUS.pat'

+ type=patterns

> name='DITH 0808 DIAM'

+ file='DITH_0808_DIAM.pat'

+ type=patterns

> name='DITH 0808 PANL'

+ file='DITH_0808_PANL.pat'

+ type=patterns

> name='DITH 0808 SPOT'

+ file='DITH_0808_SPOT.pat'

+ type=patterns

> name='DITH 0808 SWRL'

+ file='DITH_0808_SWRL.pat'

+ type=patterns

> name='DITH 0808 WAVE'

+ file='DITH_0808_WAVE.pat'

+ type=patterns

> name='DITH 3232 CURVED STRIPES'

+ file='DITH_3232_CSTR.pat'

+ type=patterns

> name='Fractal Pattern'

+ file='fractal_pattern.pat'

+ type=patterns

> name='Generic Paper 2'

+ file='generic_paper1.pat'

+ type=patterns

> name='Generic Paper 3'

+ file='generic_paper2.pat'

+ type=patterns

> name='Grid01.pat'

+ file='Grid01.pat'

+ type=patterns

> name='Grid02.pat'

+ file='Grid02.pat'

+ type=patterns

> name='Grid03.pat'

+ file='Grid03.pat'

+ type=patterns

> name='Grid04.pat'

+ file='Grid04.pat'

+ type=patterns

> name='Grid05.pat'

+ file='Grid05.pat'

+ type=patterns

> name='HR Pastel Paper 02'

+ file='HR_PastelPaper_02.pat'

+ type=patterns

> name='HR Wall Paper'

+ file='HR_Wall_Paper.pat'

+ type=patterns

> name='Hexacol BW By Tarkan'

+ file='hexacolBW__2.pat'

+ type=patterns

> name='Maze_lines.png'

+ file='Maze_lines.png'

+ type=patterns

> name='Pattern01.pat'

+ file='Pattern01.pat'

+ type=patterns

> name='Pattern02.pat'

+ file='Pattern02.pat'

+ type=patterns

> name='Pattern03.pat'

+ file='Pattern03.pat'

+ type=patterns

> name='Pattern04.pat'

+ file='Pattern04.pat'

+ type=patterns

> name='Pattern05.pat'

+ file='Pattern05.pat'

+ type=patterns

> name='Pattern06.pat'

+ file='Pattern06.pat'

+ type=patterns

> name='Rough_Paper.png'

+ file='Rough_Paper.png'

+ type=patterns

> name='Rough_Wall_With_Impasto.png'

+ file='Rough_Wall_With_Impasto.png'

+ type=patterns

> name='Sand_fine.png'

+ file='Sand_fine.png'

+ type=patterns

> name='Squares01.pat'

+ file='Squares01.pat'

+ type=patterns

> name='Squares02.pat'

+ file='Squares02.pat'

+ type=patterns

> name='Squares03.pat'

+ file='Squares03.pat'

+ type=patterns

> name='Squares04.pat'

+ file='Squares04.pat'

+ type=patterns

> name='Squares05.pat'

+ file='Squares05.pat'

+ type=patterns

> name='Squares06.pat'

+ file='Squares06.pat'

+ type=patterns

> name='Squares07.pat'

+ file='Squares07.pat'

+ type=patterns

> name='Squares08.pat'

+ file='Squares08.pat'

+ type=patterns

> name='Squares09.pat'

+ file='Squares09.pat'

+ type=patterns

> name='Squares10.pat'

+ file='Squares10.pat'

+ type=patterns

> name='Stars_Sized.png'

+ file='Stars_Sized.png'

+ type=patterns

> name='Stripes02.pat'

+ file='Stripes02.pat'

+ type=patterns

> name='Stripes03.pat'

+ file='Stripes03.pat'

+ type=patterns

> name='Stripes04.pat'

+ file='Stripes04.pat'

+ type=patterns

> name='Stripes05.pat'

+ file='Stripes05.pat'

+ type=patterns

> name='Stripes06.pat'

+ file='Stripes06.pat'

+ type=patterns

> name='Stripes07.pat'

+ file='Stripes07.pat'

+ type=patterns

> name='Stripes08.pat'

+ file='Stripes08.pat'

+ type=patterns

> name='Stripes09.pat'

+ file='Stripes09.pat'

+ type=patterns

> name='Zigzag01.pat'

+ file='Zigzag01.pat'

+ type=patterns

> name='Zigzag02.pat'

+ file='Zigzag02.pat'

+ type=patterns

> name='Zigzag03.pat'

+ file='Zigzag03.pat'

+ type=patterns

> name='Zigzag04.pat'

+ file='Zigzag04.pat'

+ type=patterns

# [[Krita Scripter Presets|Presets]]

> name='a) Eraser Circle'

+ file='a)_Eraser_Circle.kpp'

+ type=preset

> name='a) Eraser Small'

+ file='a)_Eraser_Small.kpp'

+ type=preset

> name='a) Eraser Soft'

+ file='a)_Eraser_Soft.kpp'

+ type=preset

> name='b) Airbrush Soft'

+ file='b)_Airbrush_Soft.kpp'

+ type=preset

> name='b) Basic-1'

+ file='b)_Basic-1.kpp'

+ type=preset

> name='b) Basic-2 Opacity'

+ file='b)_Basic-2_Opacity.kpp'

+ type=preset

> name='b) Basic-3 Flow'

+ file='b)_Basic-3_Flow.kpp'

+ type=preset

> name='b) Basic-4 Flow Opacity'

+ file='b)_Basic-4_Flow_Opacity.kpp'

+ type=preset

> name='b) Basic-5 Size'

+ file='b)_Basic-5_Size_default.kpp'

+ type=preset

> name='b) Basic-5 Size Opacity'

+ file='b)_Basic-5_Size_Opacity.kpp'

+ type=preset

> name='b) Basic-6 Details'

+ file='b)_Basic-6_Details.kpp'

+ type=preset

> name='c) Pencil 1 Sketch (mypaint)'

+ file='c)_Pencil_1_Sketch_(mypaint).myb'

+ type=preset

> name='c) Pencil 2b (mypaint)'

+ file='c)_Pencil_2b_(mypaint).myb'

+ type=preset

> name='c) Pencil-1 Hard'

+ file='c)_Pencil-1_Hard.kpp'

+ type=preset

> name='c) Pencil-2'

+ file='c)_Pencil-2.kpp'

+ type=preset

> name='c) Pencil-3 Large 4B'

+ file='c)_Pencil-3_Large_4B.kpp'

+ type=preset

> name='c) Pencil-4 Soft'

+ file='c)_Pencil-4_Soft.kpp'

+ type=preset

> name='c) Pencil-5 Tilted'

+ file='c)_Pencil-5_Tilted.kpp'

+ type=preset

> name='c) Pencil-6 Quick Shade'

+ file='c)_Pencil-6_Quick_Shade.kpp'

+ type=preset

> name='d) Ink pen (mypaint)'

+ file='d)_Ink_pen_(mypaint).myb'

+ type=preset

> name='d) Ink-1 Precision'

+ file='d)_Ink-1_Precision.kpp'

+ type=preset

> name='d) Ink-2 Fineliner'

+ file='d)_Ink-2_Fineliner.kpp'

+ type=preset

> name='d) Ink-3 Gpen'

+ file='d)_Ink-3_Gpen.kpp'

+ type=preset

> name='d) Ink-4 Pen Rough'

+ file='d)_Ink-4_Pen_Rough.kpp'

+ type=preset

> name='d) Ink-7 Brush Rough'

+ file='d)_Ink-7_Brush_Rough.kpp'

+ type=preset

> name='d) Ink-8 Sumi-e'

+ file='d)_Ink-8_Sumi-e.kpp'

+ type=preset

> name='e) Marker Chisel Smooth'

+ file='e)_Marker_Chisel_Smooth.kpp'

+ type=preset

> name='e) Marker Details'

+ file='e)_Marker_Details.kpp'

+ type=preset

> name='e) Marker Dry'

+ file='e)_Marker_Dry.kpp'

+ type=preset

> name='e) Marker Medium (mypaint)'

+ file='e)_Marker_Medium_(mypaint).myb'

+ type=preset

> name='e) Marker Plain (mypaint)'

+ file='e)_Marker_Plain_(mypaint).myb'

+ type=preset

> name='f) Bristles-1 Details'

+ file='f)_Bristles-1_Details.kpp'

+ type=preset

> name='f) Bristles-2 Flat Rough'

+ file='f)_Bristles-2_Flat_Rough.kpp'

+ type=preset

> name='f) Bristles-3 Large Smooth'

+ file='f)_Bristles-3_Large_Smooth.kpp'

+ type=preset

> name='f) Bristles-4 Glaze'

+ file='f)_Bristles-4_Glaze.kpp'

+ type=preset

> name='f) Bristles-5 Flat'

+ file='f)_Bristles-5_Flat.kpp'

+ type=preset

> name='f) Charcoal Rock Soft'

+ file='f)_Charcoal_Rock_Soft.kpp'

+ type=preset

> name='f) Dry Roller'

+ file='f)_Dry_Roller.kpp'

+ type=preset

> name='g) Dry Bristles'

+ file='g)_Dry_Bristles.kpp'

+ type=preset

> name='g) Dry Bristles Eroded'

+ file='g)_Dry_Bristles_Eroded.kpp'

+ type=preset

> name='g) Dry Brushing'

+ file='g)_Dry_Brushing.kpp'

+ type=preset

> name='g) Dry Textured Creases'

+ file='g)_Dry_Textured_Creases.kpp'

+ type=preset

> name='h) Chalk Details'

+ file='h)_Chalk_Details.kpp'

+ type=preset

> name='h) Chalk Grainy'

+ file='h)_Chalk_Grainy.kpp'

+ type=preset

> name='h) Chalk Soft'

+ file='h)_Chalk_Soft.kpp'

+ type=preset

> name='h) Charcoal Pencil Medium'

+ file='h)_Charcoal_Pencil_Medium.kpp'

+ type=preset

> name='h) Charcoal Pencil Thin'

+ file='h)_Charcoal_Pencil_Thin.kpp'

+ type=preset

> name='h) Charcoal pencil large'

+ file='h)_Charcoal_pencil_large.kpp'

+ type=preset

> name='i) Wet Bristles'

+ file='i)_Wet_Bristles.kpp'

+ type=preset

> name='i) Wet Bristles Rough'

+ file='i)_Wet_Bristles_Rough.kpp'

+ type=preset

> name='i) Wet Circle'

+ file='i)_Wet_Circle.kpp'

+ type=preset

> name='i) Wet Knife'

+ file='i)_Wet_Knife.kpp'

+ type=preset

> name='i) Wet Knife Plus (mypaint)'

+ file='i)_Wet_Knife_Plus_(mypaint).myb'

+ type=preset

> name='i) Wet Paint'

+ file='i)_Wet_Paint.kpp'

+ type=preset

> name='i) Wet Paint Details'

+ file='i)_Wet_Paint_Details.kpp'

+ type=preset

> name='i) Wet Paint Plus (mypaint)'

+ file='i)_Wet_Paint_Plus_(mypaint).myb'

+ type=preset

> name='i) Wet Smear'

+ file='i)_Wet_Smear.kpp'

+ type=preset

> name='i) Wet Textured Soft'

+ file='i)_Wet_Textured_Soft.kpp'

+ type=preset

> name='j) WaterC Basic Lines-Dry'

+ file='j)_WaterC_Basic_Lines-Dry.kpp'

+ type=preset

> name='j) WaterC Basic Lines-Wet'

+ file='j)_WaterC_Basic_Lines-Wet.kpp'

+ type=preset

> name='j) WaterC Basic Lines-Wet-Pattern'

+ file='j)_WaterC_Basic_Lines-Wet-Pattern.kpp'

+ type=preset

> name='j) WaterC Basic Round-Fringe 02'

+ file='j)_WaterC_Basic_Round-Fringe_02.kpp'

+ type=preset

> name='j) WaterC Basic Round-Grain'

+ file='j)_WaterC_Basic_Round-Grain.kpp'

+ type=preset

> name='j) WaterC Basic Round-Grunge'

+ file='j)_WaterC_Basic_Round-Grunge.kpp'

+ type=preset

> name='j) WaterC Flat Big-Grain Tilt'

+ file='j)_WaterC_Flat_Big-Grain_Tilt.kpp'

+ type=preset

> name='j) WaterC Flat Decay Tilt'

+ file='j)_WaterC_Flat_Decay_Tilt.kpp'

+ type=preset

> name='j) WaterC Special Blobs'

+ file='j)_WaterC_Special_Blobs.kpp'

+ type=preset

> name='j) WaterC Special Splats'

+ file='j)_WaterC_Special_Splats.kpp'

+ type=preset

> name='j) WaterC Spread'

+ file='j)_WaterC_Spread.kpp'

+ type=preset

> name='j) WaterC Spread WideArea'

+ file='j)_WaterC_Spread_WideArea.kpp'

+ type=preset

> name='j) WaterC Spread-Pattern'

+ file='j)_WaterC_Spread-Pattern.kpp'

+ type=preset

> name='j) WaterC Water-Pattern'

+ file='j)_WaterC_Water-Pattern.kpp'

+ type=preset

> name='j) Watercolor Fringe'

+ file='j)_Watercolor_Fringe.kpp'

+ type=preset

> name='j) Watercolor Texture'

+ file='j)_Watercolor_Texture.kpp'

+ type=preset

> name='j) Waterpaint Hard Edges'

+ file='j)_Waterpaint_Hard_Edges.kpp'

+ type=preset

> name='j) Waterpaint Soft Edges'

+ file='j)_Waterpaint_Soft_Edges.kpp'

+ type=preset

> name='k) Blender Basic'

+ file='k)_Blender_Basic.kpp'

+ type=preset

> name='k) Blender Blur'

+ file='k)_Blender_Blur.kpp'

+ type=preset

> name='k) Blender Knife Edge'

+ file='k)_Blender_Knife_Edge.kpp'

+ type=preset

> name='k) Blender Pixelize'

+ file='k)_Blender_Pixelize.kpp'

+ type=preset

> name='k) Blender Rake'

+ file='k)_Blender_Rake.kpp'

+ type=preset

> name='k) Blender Smear'

+ file='k)_Blender_Smear.kpp'

+ type=preset

> name='k) Blender Textured Soft'

+ file='k)_Blender_Textured_Soft.kpp'

+ type=preset

> name='l) Adjust Color'

+ file='l)_Adjust_Color.kpp'

+ type=preset

> name='l) Adjust Dodge'

+ file='l)_Adjust_Dodge.kpp'

+ type=preset

> name='l) Adjust Lighten'

+ file='l)_Adjust_Lighten.kpp'

+ type=preset

> name='l) Adjust Multiply'

+ file='l)_Adjust_Multiply.kpp'

+ type=preset

> name='l) Adjust Overlay Burn'

+ file='l)_Adjust_Overlay_Burn.kpp'

+ type=preset

> name='m) RGBA 01 Thick-dry'

+ file='m)_RGBA_01_Thick-dry.kpp'

+ type=preset

> name='m) RGBA 02 Thickpaint'

+ file='m)_RGBA_02_Thickpaint.kpp'

+ type=preset

> name='m) RGBA 03 Rake'

+ file='m)_RGBA_03_Rake.kpp'

+ type=preset

> name='m) RGBA 04 Impasto'

+ file='m)_RGBA_04_Impasto.kpp'

+ type=preset

> name='m) RGBA 05 Impasto-details'

+ file='m)_RGBA_05_Impasto-details.kpp'

+ type=preset

> name='m) RGBA 06 Rock'

+ file='m)_RGBA_06_Rock.kpp'

+ type=preset

> name='t) Shapes Fill'

+ file='t)_Shapes_Fill.kpp'

+ type=preset

> name='t) Shapes Mecha'

+ file='t)_Shapes_Mecha.kpp'

+ type=preset

> name='t) Shapes Rounded'

+ file='t)_Shapes_Rounded.kpp'

+ type=preset

> name='t) Shapes Spikes'

+ file='t)_Shapes_Spikes.kpp'

+ type=preset

> name='t) Shapes Square'

+ file='t)_Shapes_Square.kpp'

+ type=preset

> name='u) Pixel Art'

+ file='u)_Pixel_Art.kpp'

+ type=preset

> name='u) Pixel Art Dithering'

+ file='u)_Pixel_Art_Dithering.kpp'

+ type=preset

> name='u) Pixel Art Fill'

+ file='u)_Pixel_Art_Fill.kpp'

+ type=preset

> name='v) Clone Tool'

+ file='v)_Clone_Tool.kpp'

+ type=preset

> name='v) Distort Grow'

+ file='v)_Distort_Grow.kpp'

+ type=preset

> name='v) Distort Move'

+ file='v)_Distort_Move.kpp'

+ type=preset

> name='v) Distort Shrink'

+ file='v)_Distort_Shrink.kpp'

+ type=preset

> name='v) Experimental Webs'

+ file='v)_Experimental_Webs.kpp'

+ type=preset

> name='v) Sketching-1 Chrome Thin'

+ file='v)_Sketching-1_Chrome_Thin.kpp'

+ type=preset

> name='v) Sketching-2 Chrome Large'

+ file='v)_Sketching-2_Chrome_Large.kpp'

+ type=preset

> name='v) Sketching-3 Leaky'

+ file='v)_Sketching-3_Leaky.kpp'

+ type=preset

> name='v) Texture Impressionism'

+ file='v)_Texture_Impressionism.kpp'

+ type=preset

> name='v) Texture Pointillism'

+ file='v)_Texture_Pointillism.kpp'

+ type=preset

> name='w) Texture Normal Map'

+ file='w)_Texture_Normal_Map.kpp'

+ type=preset

> name='x) Filter Blur'

+ file='x)_Filter_Blur.kpp'

+ type=preset

> name='x) Filter Sharpen'

+ file='x)_Filter_Sharpen.kpp'

+ type=preset

> name='y) Screentone Moire'

+ file='y)_Screentone_Moire.kpp'

+ type=preset

> name='y) Screentone Pressure'

+ file='y)_Screentone_Pressure.kpp'

+ type=preset

> name='y) Screentones Regular'

+ file='y)_Screentones_Regular.kpp'

+ type=preset

> name='y) Texture Big'

+ file='y)_Texture_Big.kpp'

+ type=preset

> name='y) Texture Crackles'

+ file='y)_Texture_Crackles.kpp'

+ type=preset

> name='y) Texture Hair'

+ file='y)_Texture_Hair.kpp'

+ type=preset

> name='y) Texture Large Splat'

+ file='y)_Texture_Large_Splat.kpp'

+ type=preset

> name='y) Texture Noise'

+ file='y)_Texture_Noise.kpp'

+ type=preset

> name='y) Texture Random Particles'

+ file='y)_Texture_Random_Particles.kpp'

+ type=preset

> name='y) Texture Reptile'

+ file='y)_Texture_Reptile.kpp'

+ type=preset

> name='y) Texture Snow Pile'

+ file='y)_Texture_Snow_Pile.kpp'

+ type=preset

> name='y) Texture Spines'

+ file='y)_Texture_Spines.kpp'

+ type=preset

> name='y) Texture Splat'

+ file='y)_Texture_Splat.kpp'

+ type=preset

> name='y) Texture Spray'

+ file='y)_Texture_Spray.kpp'

+ type=preset

> name='y) Texture Starfield'

+ file='y)_Texture_Starfield.kpp'

+ type=preset

> name='y) Texture Wood Fiber'

+ file='y)_Texture_Wood_Fiber.kpp'

+ type=preset

> name='z) Stamp Bokeh'

+ file='z)_Stamp_Bokeh.kpp'

+ type=preset

> name='z) Stamp Floor'

+ file='z)_Stamp_Floor.kpp'

+ type=preset

> name='z) Stamp Grass'

+ file='z)_Stamp_Grass.kpp'

+ type=preset

> name='z) Stamp Grass Patch'

+ file='z)_Stamp_Grass_Patch.kpp'

+ type=preset

> name='z) Stamp Hearts'

+ file='z)_Stamp_Hearts.kpp'

+ type=preset

> name='z) Stamp Herbals'

+ file='z)_Stamp_Herbals.kpp'

+ type=preset

> name='z) Stamp Leaves'

+ file='z)_Stamp_Leaves.kpp'

+ type=preset

> name='z) Stamp Mountains Distant'

+ file='z)_Stamp_Mountains_Distant.kpp'

+ type=preset

> name='z) Stamp Shoujo Bubbles'

+ file='z)_Stamp_Shoujo_Bubbles.kpp'

+ type=preset

> name='z) Stamp Sparkles'

+ file='z)_Stamp_Sparkles.kpp'

+ type=preset

> name='z) Stamp Stylised Tree'

+ file='z)_Stamp_Stylised_Tree.kpp'

+ type=preset

> name='z) Stamp Vegetal'

+ file='z)_Stamp_Vegetal.kpp'

+ type=preset

> name='z) Stamp Water'

+ file='z)_Stamp_Water.kpp'

+ type=preset

# [[Krita Scripter Workspaces|Workspaces]]

> name='Animation'

+ file='Animation.kws'

+ type=workspaces

> name='Big_Paint'

+ file='Big_Paint.kws'

+ type=workspaces

> name='Big_Paint_2'

+ file='Big_Paint_2.kws'

+ type=workspaces

> name='Big_Vector'

+ file='Big_Vector.kws'

+ type=workspaces

> name='Default'

+ file='Default.kws'

+ type=workspaces

> name='Minimal'

+ file='Minimal.kws'

+ type=workspaces

> name='Small_Vector'

+ file='Small_Vector.kws'

+ type=workspaces

> name='Storyboarding'

+ file='Storyboarding.kws'

+ type=workspaces

> name='VFX_Paint'

+ file='VFX_Paint.kws'

+ type=workspaces
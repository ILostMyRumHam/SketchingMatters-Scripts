---
aliases:
  - Action
  - Actions
  - action
  - actions
---
```python
actions_list = Krita.actions()
actions_list.sort(key=lambda x: x.objectName())

print("# Actions")
for i in actions_list:
	name = i.objectName()
	
	tooltip = i.toolTip()
	
	print(f'> {name=}\n+ {tooltip=}')
```

# Actions

> name='BrushesAndStuff'

+ tooltip='Hide Brushes and Stuff Toolbar'

> name='EditLayerMetaData'

+ tooltip='Edit metadata'

> name='InteractionTool'

+ tooltip='Select Shapes Tool'

> name='KarbonCalligraphyTool'

+ tooltip='Calligraphy'

> name='KisAssistantTool'

+ tooltip='Assistant Tool (Ctrl+Alt+Num+2)'

> name='KisToolCrop'

+ tooltip='Crop the image to an area (C)'

> name='KisToolEncloseAndFill'

+ tooltip='Enclose and Fill Tool'

> name='KisToolPath'

+ tooltip='Bezier Curve Tool. Shift-mouseclick or double-click ends the curve.'

> name='KisToolPencil'

+ tooltip='Freehand Path Tool'

> name='KisToolPolygon'

+ tooltip='Polygon Tool. Shift-mouseclick ends the polygon.'

> name='KisToolPolyline'

+ tooltip='Polyline Tool. Shift-mouseclick ends the polyline.'

> name='KisToolSelectContiguous'

+ tooltip='Contiguous Selection Tool'

> name='KisToolSelectElliptical'

+ tooltip='Elliptical Selection Tool (J)'

> name='KisToolSelectMagnetic'

+ tooltip='Magnetic Curve Selection Tool'

> name='KisToolSelectOutline'

+ tooltip='Freehand Selection Tool (S)'

> name='KisToolSelectPath'

+ tooltip='Bezier Curve Selection Tool'

> name='KisToolSelectPolygonal'

+ tooltip='Polygonal Selection Tool'

> name='KisToolSelectRectangular'

+ tooltip='Rectangular Selection Tool (Ctrl+R)'

> name='KisToolSelectSimilar'

+ tooltip='Similar Colour Selection Tool'

> name='KisToolTransform'

+ tooltip='Transform a layer or a selection (Ctrl+T)'

> name='KritaFill/KisToolFill'

+ tooltip='Fill a contiguous area of colour with a colour, or fill a selection. (F)'

> name='KritaFill/KisToolGradient'

+ tooltip='Draw a gradient. (G)'

> name='KritaSelected/KisToolColorSampler'

+ tooltip='Sample a colour from the image or current layer (P)'

> name='KritaShape/KisToolBrush'

+ tooltip='Freehand Brush Tool (B)'

> name='KritaShape/KisToolDyna'

+ tooltip='Dynamic Brush Tool'

> name='KritaShape/KisToolEllipse'

+ tooltip='Ellipse Tool (Shift+J)'

> name='KritaShape/KisToolLazyBrush'

+ tooltip='Colourise Mask Tool'

> name='KritaShape/KisToolLine'

+ tooltip='Line Tool'

> name='KritaShape/KisToolMeasure'

+ tooltip='Measure the distance between two points'

> name='KritaShape/KisToolMultiBrush'

+ tooltip='Multibrush Tool (Q)'

> name='KritaShape/KisToolRectangle'

+ tooltip='Rectangle Tool (Shift+R)'

> name='KritaShape/KisToolSmartPatch'

+ tooltip='Smart Patch Tool'

> name='KritaTransform/KisToolMove'

+ tooltip='Move a layer (T)'

> name='LayerGroupSwitcher/next'

+ tooltip='Move into next group'

> name='LayerGroupSwitcher/previous'

+ tooltip='Move into previous group'

> name='Next Blending Mode'

+ tooltip='Next Blending Mode (Alt+Shift++)'

> name='PanTool'

+ tooltip='Pan Tool'

> name='PathTool'

+ tooltip='Edit Shapes Tool'

> name='Previous Blending Mode'

+ tooltip='Previous Blending Mode (Alt+Shift+-)'

> name='QMic'

+ tooltip="Start G'Mic-Qt"

> name='QMicAgain'

+ tooltip="Apply the last G'Mic-Qt action again"

> name='RenameCurrentLayer'

+ tooltip='Rename current layer (F2)'

> name='Select Behind Blending Mode'

+ tooltip='Select Behind Blending Mode (Alt+Shift+Q)'

> name='Select Clear Blending Mode'

+ tooltip='Select Clear Blending Mode (Alt+Shift+R)'

> name='Select Color Blending Mode'

+ tooltip='Select Colour Blending Mode (Alt+Shift+C)'

> name='Select Color Burn Blending Mode'

+ tooltip='Select Colour Burn Blending Mode (Alt+Shift+B)'

> name='Select Color Dodge Blending Mode'

+ tooltip='Select Colour Dodge Blending Mode (Alt+Shift+D)'

> name='Select Darken Blending Mode'

+ tooltip='Select Darken Blending Mode (Alt+Shift+K)'

> name='Select Difference Blending Mode'

+ tooltip='Select Difference Blending Mode (Alt+Shift+E)'

> name='Select Dissolve Blending Mode'

+ tooltip='Select Dissolve Blending Mode (Alt+Shift+I)'

> name='Select Exclusion Blending Mode'

+ tooltip='Select Exclusion Blending Mode (Alt+Shift+X)'

> name='Select Hard Light Blending Mode'

+ tooltip='Select Hard Light Blending Mode (Alt+Shift+H)'

> name='Select Hard Mix Blending Mode'

+ tooltip='Select Hard Mix Blending Mode (Alt+Shift+L)'

> name='Select Hard Overlay Blending Mode'

+ tooltip='Select Hard Overlay Blending Mode (Alt+Shift+P)'

> name='Select Hue Blending Mode'

+ tooltip='Select Hue Blending Mode (Alt+Shift+U)'

> name='Select Lighten Blending Mode'

+ tooltip='Select Lighten Blending Mode (Alt+Shift+G)'

> name='Select Linear Burn Blending Mode'

+ tooltip='Select Linear Burn Blending Mode (Alt+Shift+A)'

> name='Select Linear Dodge Blending Mode'

+ tooltip='Select Linear Dodge Blending Mode (Alt+Shift+W)'

> name='Select Linear Light Blending Mode'

+ tooltip='Select Linear Light Blending Mode (Alt+Shift+J)'

> name='Select Luminosity Blending Mode'

+ tooltip='Select Luminosity Blending Mode (Alt+Shift+Y)'

> name='Select Multiply Blending Mode'

+ tooltip='Select Multiply Blending Mode (Alt+Shift+M)'

> name='Select Normal Blending Mode'

+ tooltip='Select Normal Blending Mode (Alt+Shift+N)'

> name='Select Overlay Blending Mode'

+ tooltip='Select Overlay Blending Mode (Alt+Shift+O)'

> name='Select Pin Light Blending Mode'

+ tooltip='Select Pin Light Blending Mode (Alt+Shift+Z)'

> name='Select Saturation Blending Mode'

+ tooltip='Select Saturation Blending Mode (Alt+Shift+T)'

> name='Select Screen Blending Mode'

+ tooltip='Select Screen Blending Mode (Alt+Shift+S)'

> name='Select Soft Light Blending Mode'

+ tooltip='Select Soft Light Blending Mode (Alt+Shift+F)'

> name='Select Vivid Light Blending Mode'

+ tooltip='Select Vivid Light Blending Mode (Alt+Shift+V)'

> name='SvgTextTool'

+ tooltip='Text Tool'

> name='ToolReferenceImages'

+ tooltip='Reference Images Tool'

> name='ZoomTool'

+ tooltip='Zoom Tool'

> name='activateNextLayer'

+ tooltip='Activate next layer (PgUp)'

> name='activateNextSiblingLayer'

+ tooltip='Activate next sibling layer'

> name='activatePreviousLayer'

+ tooltip='Activate previous layer (PgDown)'

> name='activatePreviousSiblingLayer'

+ tooltip='Activate previous sibling layer'

> name='activate_preset_0'

+ tooltip=' (Ctrl+Alt+0)'

> name='activate_preset_1'

+ tooltip=' (Ctrl+Alt+1)'

> name='activate_preset_2'

+ tooltip=' (Ctrl+Alt+2)'

> name='activate_preset_3'

+ tooltip=' (Ctrl+Alt+3)'

> name='activate_preset_4'

+ tooltip=' (Ctrl+Alt+4)'

> name='activate_preset_5'

+ tooltip=' (Ctrl+Alt+5)'

> name='activate_preset_6'

+ tooltip=' (Ctrl+Alt+6)'

> name='activate_preset_7'

+ tooltip=' (Ctrl+Alt+7)'

> name='activate_preset_8'

+ tooltip=' (Ctrl+Alt+8)'

> name='activate_preset_9'

+ tooltip=' (Ctrl+Alt+9)'

> name='add_blank_frame'

+ tooltip='Add blank frame'

> name='add_duplicate_frame'

+ tooltip='Add duplicate frame'

> name='add_new_adjustment_layer'

+ tooltip='Add a new Filter Layer'

> name='add_new_clone_layer'

+ tooltip='Add a new Clone Layer'

> name='add_new_colorize_mask'

+ tooltip='Add a new Colourise Mask'

> name='add_new_file_layer'

+ tooltip='Add a new File Layer'

> name='add_new_fill_layer'

+ tooltip='Add a new Fill Layer'

> name='add_new_filter_mask'

+ tooltip='Add a new Filter Mask'

> name='add_new_group_layer'

+ tooltip='Add a new Group Layer'

> name='add_new_paint_layer'

+ tooltip='Add a new Paint Layer (Ins)'

> name='add_new_selection_mask'

+ tooltip='Add a new Local Selection'

> name='add_new_shape_layer'

+ tooltip='Add a new Vector Layer (Shift+Ins)'

> name='add_new_transform_mask'

+ tooltip='Add a new Transform Mask'

> name='add_new_transparency_mask'

+ tooltip='Add a new Transparency Mask'

> name='add_scalar_keyframes'

+ tooltip='Adds keyframe to control scalar property'

> name='adjust_filters'

+ tooltip='Adjust'

> name='artistic_filters'

+ tooltip='Artistic'

> name='auto_key'

+ tooltip='Auto Frame Mode'

> name='blur_filters'

+ tooltip='Blur'

> name='borderselection'

+ tooltip='Border Selection'

> name='brushslider1'

+ tooltip='Brush option slider 1'

> name='brushslider2'

+ tooltip='Brush option slider 2'

> name='brushslider3'

+ tooltip='Brush option slider 3'

> name='brushslider4'

+ tooltip='Brush option slider 4'

> name='buginfo'

+ tooltip='Show Krita log for bug reports.'

> name='calligraphy_decrease_angle'

+ tooltip='Calligraphy: decrease angle'

> name='calligraphy_decrease_width'

+ tooltip='Calligraphy: decrease width'

> name='calligraphy_increase_angle'

+ tooltip='Calligraphy: increase angle'

> name='calligraphy_increase_width'

+ tooltip='Calligraphy: increase width'

> name='canvassize'

+ tooltip='Resize Canvas (Ctrl+Alt+C)'

> name='chooseBackgroundColor'

+ tooltip='Choose Background Colour'

> name='chooseForegroundColor'

+ tooltip='Choose Foreground Colour'

> name='clear'

+ tooltip='Clear (Del)'

> name='clear_animation_cache'

+ tooltip='Clear entire animation cache. Useful for debugging.'

> name='clones_array'

+ tooltip='Clones Array'

> name='color_filters'

+ tooltip='Colours'

> name='color_space'

+ tooltip='Plugin to change colour space of selected documents.'

> name='colorrange'

+ tooltip='Select from Colour Range'

> name='command_bar_open'

+ tooltip='Open the command bar to search through actions. (Ctrl+Return)'

> name='composite_actions'

+ tooltip='Brush composite'

> name='convert-to-path'

+ tooltip='To Path (P)'

> name='convert_group_to_animated'

+ tooltip='Convert child layers into animation frames'

> name='convert_selection_to_shape'

+ tooltip='Convert to Shape'

> name='convert_shapes_to_vector_selection'

+ tooltip='Convert Shapes to Vector Selection'

> name='convert_to_animated'

+ tooltip='Convert layer into animation frames'

> name='convert_to_file_layer'

+ tooltip='Saves out the layers into a new image and then references that image.'

> name='convert_to_filter_mask'

+ tooltip='to Filter Mask'

> name='convert_to_paint_layer'

+ tooltip='to Paint Layer'

> name='convert_to_raster_selection'

+ tooltip='Convert to Raster Selection'

> name='convert_to_selection_mask'

+ tooltip='to Selection Mask'

> name='convert_to_transparency_mask'

+ tooltip='to Transparency Mask'

> name='convert_to_vector_selection'

+ tooltip='Convert to Vector Selection'

> name='copy_columns_to_clipboard'

+ tooltip='Copy columns to clipboard'

> name='copy_frames'

+ tooltip='Copy frames to clipboard'

> name='copy_frames_as_clones'

+ tooltip='Clone frames to clipboard'

> name='copy_layer_clipboard'

+ tooltip='Copy layer to clipboard'

> name='copy_layer_style'

+ tooltip='Copy Layer Style from the Current Node'

> name='copy_merged'

+ tooltip='Copy merged (Ctrl+Shift+C)'

> name='copy_selection_to_new_layer'

+ tooltip='Copy Selection to New Layer (Ctrl+Alt+J)'

> name='copy_sharp'

+ tooltip='Copy (sharp)'

> name='crashlog'

+ tooltip='Show crash log for bug reports.'

> name='create_copy'

+ tooltip='Create Copy From Current Image'

> name='create_quick_clipping_group'

+ tooltip='Group selected layers and add a layer with clipped alpha channel (Ctrl+Shift+G)'

> name='create_quick_group'

+ tooltip='Create a group layer containing selected layers (Ctrl+G)'

> name='create_snapshot'

+ tooltip='Create Snapshot'

> name='create_template'

+ tooltip='Create Template From Image'

> name='cut_columns_to_clipboard'

+ tooltip='Cut columns to clipboard'

> name='cut_frames'

+ tooltip='Cut frames to clipboard'

> name='cut_layer_clipboard'

+ tooltip='Cut layer to clipboard'

> name='cut_selection_to_new_layer'

+ tooltip='Cut Selection to New Layer (Ctrl+Shift+J)'

> name='cut_sharp'

+ tooltip='Cut (sharp)'

> name='dbexplorer'

+ tooltip='Resources Cache Database'

> name='decrease_brush_size'

+ tooltip='Decrease Brush Size (Shift+F)'

> name='decrease_fade'

+ tooltip='Decrease brush Fade'

> name='decrease_flow'

+ tooltip='Decrease brush Flow'

> name='decrease_opacity'

+ tooltip='Decrease brush Opacity (Shift+E)'

> name='decrease_scatter'

+ tooltip='Decrease brush Scatter strength'

> name='deselect'

+ tooltip='Deselect (Ctrl+D)'

> name='disable_pressure'

+ tooltip='Use Pen Pressure'

> name='document_tools'

+ tooltip='Plugin to manipulate properties of selected documents.'

> name='drop_frames'

+ tooltip='Drop Frames, enable to preserve playback timing.'

> name='dual'

+ tooltip='Colour'

> name='duplicatelayer'

+ tooltip='Duplicate Layer or Mask (Ctrl+J)'

> name='edge_filters'

+ tooltip='Edge Detection'

> name='editToolBar'

+ tooltip='Hide Edit Toolbar'

> name='edit_copy'

+ tooltip='Copy selection to clipboard (Ctrl+C)'

> name='edit_cut'

+ tooltip='Cut selection to clipboard (Ctrl+X)'

> name='edit_paste'

+ tooltip='Paste clipboard content (Ctrl+V)'

> name='edit_redo'

+ tooltip='Redo last undone action (Ctrl+Shift+Z)'

> name='edit_selection'

+ tooltip='Edit Selection'

> name='edit_undo'

+ tooltip='Undo last action (Ctrl+Z)'

> name='emboss_filters'

+ tooltip='Emboss'

> name='enhance_filters'

+ tooltip='Enhance'

> name='erase_action'

+ tooltip='Set eraser mode (E)'

> name='eraser_preset_action'

+ tooltip='Toggle eraser preset'

> name='execute_script_1'

+ tooltip=' (Ctrl+Shift+1)'

> name='execute_script_10'

+ tooltip=' (Ctrl+Shift+0)'

> name='execute_script_2'

+ tooltip=' (Ctrl+Shift+2)'

> name='execute_script_3'

+ tooltip=' (Ctrl+Shift+3)'

> name='execute_script_4'

+ tooltip=' (Ctrl+Shift+4)'

> name='execute_script_5'

+ tooltip=' (Ctrl+Shift+5)'

> name='execute_script_6'

+ tooltip=' (Ctrl+Shift+6)'

> name='execute_script_7'

+ tooltip=' (Ctrl+Shift+7)'

> name='execute_script_8'

+ tooltip=' (Ctrl+Shift+8)'

> name='execute_script_9'

+ tooltip=' (Ctrl+Shift+9)'

> name='expanding_spacer_0'

+ tooltip='Expanding Spacer'

> name='expanding_spacer_1'

+ tooltip='Expanding Spacer'

> name='export_layers'

+ tooltip='Plugin to export layers from a document.'

> name='featherselection'

+ tooltip='Feather Selection (Shift+F6)'

> name='file_close'

+ tooltip='Close (Ctrl+W)'

> name='file_close_all'

+ tooltip='Close All (Ctrl+Shift+W)'

> name='file_documentinfo'

+ tooltip='Document Information'

> name='file_export_advanced'

+ tooltip='Advanced Export'

> name='file_export_file'

+ tooltip='Export'

> name='file_import_animation'

+ tooltip='Import animation frames'

> name='file_import_file'

+ tooltip='Open existing Document as Untitled Document'

> name='file_import_video_animation'

+ tooltip='Import video animation'

> name='file_new'

+ tooltip='Create new document (Ctrl+N)'

> name='file_open'

+ tooltip='Open an existing document (Ctrl+O)'

> name='file_open_recent'

+ tooltip='Open a document which was recently opened'

> name='file_quit'

+ tooltip='Quit application (Ctrl+Q)'

> name='file_save'

+ tooltip='Save'

> name='file_save_as'

+ tooltip='Save document under a new name (Ctrl+Shift+S)'

> name='file_sessions'

+ tooltip='Open session manager'

> name='fill_selection_background_color'

+ tooltip='Fill with Background Colour (Backspace)'

> name='fill_selection_background_color_opacity'

+ tooltip='Fill with Background Colour (Opacity) (Ctrl+Backspace)'

> name='fill_selection_foreground_color'

+ tooltip='Fill with Foreground Colour (Shift+Backspace)'

> name='fill_selection_foreground_color_opacity'

+ tooltip='Fill with Foreground Colour (Opacity) (Ctrl+Shift+Backspace)'

> name='fill_selection_pattern'

+ tooltip='Fill with Pattern'

> name='fill_selection_pattern_opacity'

+ tooltip='Fill with Pattern (Opacity)'

> name='filter_apply_again'

+ tooltip='Apply Filter Again (Ctrl+F)'

> name='filter_apply_reprompt'

+ tooltip='Reapply Last Used Filter with Prompt for Configuration'

> name='filter_manager'

+ tooltip='Plugin to filters management.'

> name='first_frame'

+ tooltip='First Frame'

> name='flatten_image'

+ tooltip='Flatten image (Ctrl+Shift+E)'

> name='flatten_layer'

+ tooltip='Flatten Layer'

> name='fullscreen'

+ tooltip='Display the window in full screen (Ctrl+Shift+F)'

> name='gamutCheck'

+ tooltip='Turns on warnings for colours out of proofed gamut, needs soft proofing to be turned on. (Ctrl+Shift+Y)'

> name='gradients'

+ tooltip='Gradients'

> name='growselection'

+ tooltip='Grow Selection'

> name='help_about_app'

+ tooltip='About Krita'

> name='help_about_kde'

+ tooltip='About KDE'

> name='help_contents'

+ tooltip='Krita Handbook (F1)'

> name='help_report_bug'

+ tooltip='Report Bug'

> name='hmirror_action'

+ tooltip='Horizontal Mirror Tool'

> name='image_color'

+ tooltip='Change the background colour of the image'

> name='image_properties'

+ tooltip='Properties'

> name='imagecolorspaceconversion'

+ tooltip='Convert Image Colour Space'

> name='imagesize'

+ tooltip='Scale Image To New Size (Ctrl+Alt+I)'

> name='imagesplit'

+ tooltip='Image Split'

> name='import_layer_as_filter_mask'

+ tooltip='as Filter Mask'

> name='import_layer_as_paint_layer'

+ tooltip='as Paint Layer'

> name='import_layer_as_selection_mask'

+ tooltip='as Selection Mask'

> name='import_layer_as_transparency_mask'

+ tooltip='as Transparency Mask'

> name='import_layer_from_file'

+ tooltip='Import Layer'

> name='increase_brush_size'

+ tooltip='Increase Brush Size (Shift+R)'

> name='increase_fade'

+ tooltip='Increase brush Fade'

> name='increase_flow'

+ tooltip='Increase brush Flow'

> name='increase_opacity'

+ tooltip='Increase brush Opacity (Shift+D)'

> name='increase_scatter'

+ tooltip='Increase brush Scatter strength'

> name='insert_column_left'

+ tooltip='Insert column to the left of selection, moving the tail of animation to the right'

> name='insert_column_right'

+ tooltip='Insert column to the right of selection, moving the tail of animation to the right'

> name='insert_hold_column'

+ tooltip='Insert a hold column into the frame at the current position'

> name='insert_hold_frame'

+ tooltip='Insert a hold frame after every keyframe'

> name='insert_keyframe_left'

+ tooltip='Insert keyframes to the left of selection, moving the tail of animation to the right.'

> name='insert_keyframe_right'

+ tooltip='Insert keyframes to the right of selection, moving the tail of animation to the right.'

> name='insert_multiple_columns'

+ tooltip='Insert several columns based on user parameters.'

> name='insert_multiple_hold_columns'

+ tooltip='Insert N hold columns into the frame at the current position'

> name='insert_multiple_hold_frames'

+ tooltip='Insert N hold frames after every keyframe'

> name='insert_multiple_keyframes'

+ tooltip='Insert several keyframes based on user parameters.'

> name='interpolation_bezier'

+ tooltip='Bezier curve interpolation.'

> name='interpolation_constant'

+ tooltip='Hold constant value. No interpolation.'

> name='interpolation_linear'

+ tooltip='Linear interpolation.'

> name='invert_selection'

+ tooltip='Invert current selection (Ctrl+Shift+I)'

> name='isolate_active_group'

+ tooltip='Isolate Active Group'

> name='isolate_active_layer'

+ tooltip='Isolate Active Layer'

> name='krita_filter_asc-cdl'

+ tooltip='Slope, Offset, Power Filter'

> name='krita_filter_autocontrast'

+ tooltip='Auto Contrast'

> name='krita_filter_blur'

+ tooltip='Blur'

> name='krita_filter_burn'

+ tooltip='Burn'

> name='krita_filter_colorbalance'

+ tooltip='Colour Balance (Ctrl+B)'

> name='krita_filter_colortoalpha'

+ tooltip='Colour to Alpha'

> name='krita_filter_colortransfer'

+ tooltip='Colour Transfer'

> name='krita_filter_crosschannel'

+ tooltip='Cross-channel adjustment Filter'

> name='krita_filter_desaturate'

+ tooltip='Desaturate (Ctrl+Shift+U)'

> name='krita_filter_dodge'

+ tooltip='Dodge'

> name='krita_filter_edge detection'

+ tooltip='Edge Detection'

> name='krita_filter_emboss'

+ tooltip='Emboss with Variable Depth'

> name='krita_filter_emboss all directions'

+ tooltip='Emboss in All Directions'

> name='krita_filter_emboss horizontal and vertical'

+ tooltip='Emboss Horizontal & Vertical'

> name='krita_filter_emboss horizontal only'

+ tooltip='Emboss Horizontal Only'

> name='krita_filter_emboss laplascian'

+ tooltip='Emboss (Laplacian)'

> name='krita_filter_emboss vertical only'

+ tooltip='Emboss Vertical Only'

> name='krita_filter_gaussian blur'

+ tooltip='Gaussian Blur'

> name='krita_filter_gaussianhighpass'

+ tooltip='Gaussian High Pass Filter'

> name='krita_filter_gaussiannoisereducer'

+ tooltip='Gaussian Noise Reduction'

> name='krita_filter_gradientmap'

+ tooltip='Gradient Map Filter'

> name='krita_filter_halftone'

+ tooltip='Halftone Filter'

> name='krita_filter_height to normal'

+ tooltip='Height to Normal Map Filter'

> name='krita_filter_hsvadjustment'

+ tooltip='HSV Adjustment (Ctrl+U)'

> name='krita_filter_indexcolors'

+ tooltip='Index Colours'

> name='krita_filter_invert'

+ tooltip='Invert (Ctrl+I)'

> name='krita_filter_lens blur'

+ tooltip='Lens Blur'

> name='krita_filter_levels'

+ tooltip='Levels (Ctrl+L)'

> name='krita_filter_maximize'

+ tooltip='Maximise Channel'

> name='krita_filter_mean removal'

+ tooltip='Mean Removal'

> name='krita_filter_minimize'

+ tooltip='Minimise Channel'

> name='krita_filter_motion blur'

+ tooltip='Motion Blur'

> name='krita_filter_noise'

+ tooltip='Random Noise'

> name='krita_filter_normalize'

+ tooltip='Normalise Filter'

> name='krita_filter_oilpaint'

+ tooltip='Oilpaint'

> name='krita_filter_palettize'

+ tooltip='Palettise Filter'

> name='krita_filter_perchannel'

+ tooltip='Colour Adjustment curves (Ctrl+M)'

> name='krita_filter_phongbumpmap'

+ tooltip='Phong Bumpmap'

> name='krita_filter_pixelize'

+ tooltip='Pixelise'

> name='krita_filter_posterize'

+ tooltip='Posterise'

> name='krita_filter_raindrops'

+ tooltip='Raindrops'

> name='krita_filter_randompick'

+ tooltip='Random Pick'

> name='krita_filter_resettransparent'

+ tooltip='Reset Transparent'

> name='krita_filter_roundcorners'

+ tooltip='Round Corners'

> name='krita_filter_sharpen'

+ tooltip='Sharpen'

> name='krita_filter_smalltiles'

+ tooltip='Small Tiles'

> name='krita_filter_threshold'

+ tooltip='Threshold Filter'

> name='krita_filter_unsharp'

+ tooltip='Unsharp Mask'

> name='krita_filter_wave'

+ tooltip='Wave'

> name='krita_filter_waveletnoisereducer'

+ tooltip='Wavelet Noise Reducer'

> name='last_frame'

+ tooltip='Last Frame'

> name='layer_properties'

+ tooltip='Properties (F3)'

> name='layer_style'

+ tooltip='Layer Style'

> name='layercolorspaceconversion'

+ tooltip='Convert Layer Colour Space'

> name='layersize'

+ tooltip='Scale Layer to new Size'

> name='layersplit'

+ tooltip='Split Layer'

> name='level_of_detail_mode'

+ tooltip='Instant Preview Mode (Shift+L)'

> name='mainToolBar'

+ tooltip='Hide File Toolbar'

> name='make_brush_color_bluer'

+ tooltip='Make brush colour more blue'

> name='make_brush_color_darker'

+ tooltip='Make brush colour darker (K)'

> name='make_brush_color_desaturated'

+ tooltip='Make brush colour more desaturated'

> name='make_brush_color_greener'

+ tooltip='Make brush colour more green'

> name='make_brush_color_lighter'

+ tooltip='Make brush colour lighter (L)'

> name='make_brush_color_redder'

+ tooltip='Make brush colour more red'

> name='make_brush_color_saturated'

+ tooltip='Make brush colour more saturated'

> name='make_brush_color_yellower'

+ tooltip='Make brush colour more yellow'

> name='make_clones_unique'

+ tooltip='Convert clones to unique keyframe instances.'

> name='manage_bundles'

+ tooltip='Manage Resource Libraries'

> name='manage_resources'

+ tooltip='Manage Resources'

> name='map_filters'

+ tooltip='Map'

> name='merge_layer'

+ tooltip='Merge with Layer Below (Ctrl+E)'

> name='mirrorAllNodesX'

+ tooltip='Mirror All Layers Horizontally'

> name='mirrorAllNodesY'

+ tooltip='Mirror All Layers Vertically'

> name='mirrorImageHorizontal'

+ tooltip='Mirror Image Horizontally (Ctrl+9)'

> name='mirrorImageVertical'

+ tooltip='Mirror Image Vertically'

> name='mirrorNodeX'

+ tooltip='Mirror Layer Horizontally'

> name='mirrorNodeY'

+ tooltip='Mirror Layer Vertically'

> name='mirrorX-hideDecorations'

+ tooltip='Hide Mirror X Line'

> name='mirrorX-lock'

+ tooltip='Lock X Line'

> name='mirrorX-moveToCenter'

+ tooltip='Move to Canvas Centre X'

> name='mirrorY-hideDecorations'

+ tooltip='Hide Mirror Y Line'

> name='mirrorY-lock'

+ tooltip='Lock Y Line'

> name='mirrorY-moveToCenter'

+ tooltip='Move to Canvas Centre Y'

> name='mirror_actions'

+ tooltip='Mirror'

> name='mirror_canvas'

+ tooltip='Mirror View (M)'

> name='mirror_canvas_around_canvas'

+ tooltip='Mirror View Around Canvas'

> name='mirror_canvas_around_cursor'

+ tooltip='Mirror View Around Cursor (Alt+M)'

> name='mirror_columns'

+ tooltip="Mirror columns' position"

> name='mirror_frames'

+ tooltip="Mirror frames' position"

> name='move_layer_down'

+ tooltip='Move Layer or Mask Down (Ctrl+PgDown)'

> name='move_layer_up'

+ tooltip='Move Layer or Mask Up (Ctrl+PgUp)'

> name='movetool-move-down'

+ tooltip='Move down (Down)'

> name='movetool-move-down-more'

+ tooltip='Move down more (Shift+Down)'

> name='movetool-move-left'

+ tooltip='Move left (Left)'

> name='movetool-move-left-more'

+ tooltip='Move left more (Shift+Left)'

> name='movetool-move-right'

+ tooltip='Move right (Right)'

> name='movetool-move-right-more'

+ tooltip='Move right more (Shift+Right)'

> name='movetool-move-up'

+ tooltip='Move up (Up)'

> name='movetool-move-up-more'

+ tooltip='Move up more (Shift+Up)'

> name='movetool-show-coordinates'

+ tooltip='Show absolute coordinates and offset while move action (Ctrl+Alt+Shift+C)'

> name='new_from_visible'

+ tooltip='New layer from visible'

> name='next_favorite_preset'

+ tooltip='Next Favourite Preset (,)'

> name='next_frame'

+ tooltip='Change time to next frame'

> name='next_keyframe'

+ tooltip='Change time to next keyframe'

> name='next_matching_keyframe'

+ tooltip='Change time to next keyframe of the same colour'

> name='next_unfiltered_keyframe'

+ tooltip='Change time to next keyframe that has visible onion skin'

> name='object_align_horizontal_center'

+ tooltip='Horizontally Centre'

> name='object_align_horizontal_left'

+ tooltip='Align Left'

> name='object_align_horizontal_right'

+ tooltip='Align Right'

> name='object_align_vertical_bottom'

+ tooltip='Align Bottom'

> name='object_align_vertical_center'

+ tooltip='Vertically Centre'

> name='object_align_vertical_top'

+ tooltip='Align Top'

> name='object_distribute_horizontal_center'

+ tooltip='Distribute centres equidistantly horizontally'

> name='object_distribute_horizontal_gaps'

+ tooltip='Make horizontal gaps between objects equal'

> name='object_distribute_horizontal_left'

+ tooltip='Distribute left edges equidistantly'

> name='object_distribute_horizontal_right'

+ tooltip='Distribute right edges equidistantly'

> name='object_distribute_vertical_bottom'

+ tooltip='Distribute bottom edges equidistantly'

> name='object_distribute_vertical_center'

+ tooltip='Distribute centres equidistantly vertically'

> name='object_distribute_vertical_gaps'

+ tooltip='Make vertical gaps between objects equal'

> name='object_distribute_vertical_top'

+ tooltip='Distribute top edges equidistantly'

> name='object_group'

+ tooltip='Group'

> name='object_intersect'

+ tooltip='Create boolean intersection of multiple objects'

> name='object_order_back'

+ tooltip='Send to Back (Ctrl+Shift+[)'

> name='object_order_front'

+ tooltip='Bring to Front (Ctrl+Shift+])'

> name='object_order_lower'

+ tooltip='Lower (Ctrl+Alt+[)'

> name='object_order_raise'

+ tooltip='Raise (Ctrl+Alt+])'

> name='object_split'

+ tooltip='Split objects with multiple sub paths into multiple objects'

> name='object_subtract'

+ tooltip='Subtract multiple objects from the first selected one'

> name='object_transform_mirror_horizontally'

+ tooltip='Mirror object horizontally'

> name='object_transform_mirror_vertically'

+ tooltip='Mirror object vertically'

> name='object_transform_reset'

+ tooltip='Reset object transformations'

> name='object_transform_rotate_180'

+ tooltip='Rotate object 180°'

> name='object_transform_rotate_90_ccw'

+ tooltip='Rotate object 90° anticlockwise'

> name='object_transform_rotate_90_cw'

+ tooltip='Rotate object 90° clockwise'

> name='object_ungroup'

+ tooltip='Ungroup'

> name='object_unite'

+ tooltip='Create boolean union of multiple objects'

> name='offsetimage'

+ tooltip='Offset Image'

> name='offsetlayer'

+ tooltip='Offset Layer'

> name='open_resources_directory'

+ tooltip='Opens a file browser at the location Krita saves resources such as brushes to.'

> name='options_configure'

+ tooltip='Configure Krita'

> name='options_configure_toolbars'

+ tooltip='Configure Toolbars'

> name='other_filters'

+ tooltip='Other'

> name='paintops'

+ tooltip="Painter's Tools"

> name='paste_as_reference'

+ tooltip='Paste as Reference Image (Ctrl+Shift+R)'

> name='paste_at'

+ tooltip='Paste at cursor (Ctrl+Alt+V)'

> name='paste_columns_from_clipboard'

+ tooltip='Paste columns from clipboard'

> name='paste_frames'

+ tooltip='Paste frames from clipboard'

> name='paste_into'

+ tooltip='Paste into Active Layer'

> name='paste_layer_from_clipboard'

+ tooltip='Paste layer from clipboard'

> name='paste_layer_style'

+ tooltip='Paste Layer Style into the Current Node'

> name='paste_new'

+ tooltip='Paste into New Image (Ctrl+Shift+N)'

> name='paste_shape_style'

+ tooltip='Paste Shape Style'

> name='path-break-at-selection'

+ tooltip=''

> name='path-break-point'

+ tooltip='Break at point'

> name='path-break-segment'

+ tooltip='Break at segment'

> name='path-break-selection'

+ tooltip='Break at selection (Ctrl+B)'

> name='pathpoint-corner'

+ tooltip='Corner point'

> name='pathpoint-curve'

+ tooltip='Make curve point'

> name='pathpoint-insert'

+ tooltip='Insert point (Ins)'

> name='pathpoint-join'

+ tooltip='Join with segment (J)'

> name='pathpoint-line'

+ tooltip='Make line point'

> name='pathpoint-merge'

+ tooltip='Merge points'

> name='pathpoint-remove'

+ tooltip='Remove point (Backspace)'

> name='pathpoint-smooth'

+ tooltip='Smooth point'

> name='pathpoint-symmetric'

+ tooltip='Symmetric Point'

> name='pathsegment-curve'

+ tooltip='Segment to Curve (Shift+C)'

> name='pathsegment-line'

+ tooltip='Segment to Line (F)'

> name='patterns'

+ tooltip='Patterns'

> name='pin_to_timeline'

+ tooltip='If ticked, layer becomes pinned to the timeline, making it visible even when inactive.'

> name='plugin_importer_file'

+ tooltip='Import Python Plugin from File'

> name='plugin_importer_web'

+ tooltip='Import Python Plugin from Web'

> name='preserve_alpha'

+ tooltip='Preserve Alpha'

> name='previous_favorite_preset'

+ tooltip='Previous Favourite Preset (.)'

> name='previous_frame'

+ tooltip='Change time to previous frame'

> name='previous_keyframe'

+ tooltip='Change time to previous keyframe'

> name='previous_matching_keyframe'

+ tooltip='Change time to previous keyframe of the same colour'

> name='previous_preset'

+ tooltip='Switch to Previous Preset (/)'

> name='previous_unfiltered_keyframe'

+ tooltip='Change time to previous keyframe that has visible onion skin'

> name='python_scripter'

+ tooltip='Scripter'

> name='quick_ungroup'

+ tooltip='Remove grouping of the layers or remove one layer out of the group (Ctrl+Alt+G)'

> name='recorder_export'

+ tooltip='Export Timelapse...'

> name='recorder_record_toggle'

+ tooltip='Record Timelapse'

> name='reload_preset_action'

+ tooltip='Reload Original Preset'

> name='remove_columns'

+ tooltip='Remove columns without moving anything around'

> name='remove_columns_and_pull'

+ tooltip='Remove columns moving the tail of animation to the left'

> name='remove_frames'

+ tooltip='Remove keyframes without moving anything around'

> name='remove_frames_and_pull'

+ tooltip='Remove keyframes moving the tail of animation to the left'

> name='remove_hold_column'

+ tooltip='Remove a hold column from the frame at the current position'

> name='remove_hold_frame'

+ tooltip='Remove a hold frame after every keyframe'

> name='remove_layer'

+ tooltip='Remove Layer (Shift+Del)'

> name='remove_multiple_hold_columns'

+ tooltip='Remove N hold columns from the frame at the current position'

> name='remove_multiple_hold_frames'

+ tooltip='Remove N hold frames after every keyframe'

> name='remove_scalar_keyframe'

+ tooltip='Removes the selected scalar keyframe'

> name='remove_snapshot'

+ tooltip='Remove Selected Snapshot'

> name='render_animation'

+ tooltip='Render Animation to GIF, Image Sequence or Video'

> name='render_animation_again'

+ tooltip='Render Animation Again'

> name='reselect'

+ tooltip='Reselect (Ctrl+Shift+D)'

> name='reset_canvas_rotation'

+ tooltip='Reset Canvas Rotation'

> name='reset_configurations'

+ tooltip='Reset All Settings to Default'

> name='reset_display'

+ tooltip='Reset zoom, rotation, and mirroring to their default states.'

> name='reset_fg_bg'

+ tooltip='Set foreground and background colours to black and white (D)'

> name='resizeimagetolayer'

+ tooltip='Trim to Current Layer'

> name='resizeimagetoselection'

+ tooltip='Trim to Selection'

> name='rotateAllLayers'

+ tooltip='Rotate All Layers'

> name='rotateAllLayers180'

+ tooltip='Rotate All Layers 180°'

> name='rotateAllLayersCCW90'

+ tooltip='Rotate All Layers 90° to the Left'

> name='rotateAllLayersCW90'

+ tooltip='Rotate All Layers 90° to the Right'

> name='rotateImage180'

+ tooltip='Rotate Image 180°'

> name='rotateImageCCW90'

+ tooltip='Rotate Image 90° to the Left'

> name='rotateImageCW90'

+ tooltip='Rotate Image 90° to the Right'

> name='rotateLayer180'

+ tooltip='Rotate Layer 180°'

> name='rotateLayerCCW90'

+ tooltip='Rotate Layer 90° to the Left'

> name='rotateLayerCW90'

+ tooltip='Rotate Layer 90° to the Right'

> name='rotate_brush_tip_clockwise'

+ tooltip='Rotate brush tip clockwise'

> name='rotate_brush_tip_clockwise_precise'

+ tooltip='Rotate brush tip clockwise (precise)'

> name='rotate_brush_tip_counter_clockwise'

+ tooltip='Rotate brush tip anticlockwise'

> name='rotate_brush_tip_counter_clockwise_precise'

+ tooltip='Rotate brush tip anticlockwise (precise)'

> name='rotate_canvas_left'

+ tooltip='Rotate Canvas Left (Ctrl+[)'

> name='rotate_canvas_right'

+ tooltip='Rotate Canvas Right (Ctrl+])'

> name='rotateimage'

+ tooltip='Rotate Image'

> name='rotatelayer'

+ tooltip='Rotate Layer'

> name='ruler_pixel_multiple2'

+ tooltip='Use multiple of 2 for pixel scale'

> name='rulers_track_mouse'

+ tooltip='Rulers Track Pointer'

> name='sample_screen_color'

+ tooltip='Sample a colour from the screen'

> name='sample_screen_color_real_canvas'

+ tooltip='Sample a colour from the screen while sampling a real colour from the canvas if the cursor is over it'

> name='save_groups_as_images'

+ tooltip='Save Group Layers'

> name='save_incremental_backup'

+ tooltip='Save Incremental Backup (F4)'

> name='save_incremental_version'

+ tooltip='Save Incremental Version (Ctrl+Alt+S)'

> name='save_node_as_image'

+ tooltip='Save Layer/Mask'

> name='save_vector_node_to_svg'

+ tooltip='Save Vector Layer as SVG'

> name='scaleAllLayers'

+ tooltip='Scale All Layers to new Size'

> name='select_all'

+ tooltip='Select All (Ctrl+A)'

> name='select_all_layers'

+ tooltip='Select all layers'

> name='select_invisible_layers'

+ tooltip='Select all invisible layers'

> name='select_locked_layers'

+ tooltip='Select all locked layers'

> name='select_unlocked_layers'

+ tooltip='Select all unlocked layers'

> name='select_visible_layers'

+ tooltip='Select all visible layers'

> name='selection_tool_mode_add'

+ tooltip='Selection Mode: Add'

> name='selection_tool_mode_intersect'

+ tooltip='Selection Mode: Intersect'

> name='selection_tool_mode_replace'

+ tooltip='Selection Mode: Replace'

> name='selection_tool_mode_subtract'

+ tooltip='Selection Mode: Subtract'

> name='selectionscale'

+ tooltip='Scale'

> name='selectopaque'

+ tooltip='Select Opaque'

> name='selectopaque_add'

+ tooltip='Select Opaque (Add)'

> name='selectopaque_intersect'

+ tooltip='Select Opaque (Intersect)'

> name='selectopaque_subtract'

+ tooltip='Select Opaque (Subtract)'

> name='separate'

+ tooltip='Separate Image'

> name='set-copy-from'

+ tooltip='Set the source for the selected clone layer(s).'

> name='set_end_time'

+ tooltip='Set End Time'

> name='set_no_brush_smoothing'

+ tooltip='Brush Smoothing: Disabled'

> name='set_simple_brush_smoothing'

+ tooltip='Brush Smoothing: Basic'

> name='set_stabilizer_brush_smoothing'

+ tooltip='Brush Smoothing: Stabiliser'

> name='set_start_time'

+ tooltip='Set Start Time'

> name='set_weighted_brush_smoothing'

+ tooltip='Brush Smoothing: Weighted'

> name='settings_active_author'

+ tooltip='Active Author Profile'

> name='settings_dockers_menu'

+ tooltip='Dockers'

> name='shearAllLayers'

+ tooltip='Shear All Layers'

> name='shearimage'

+ tooltip='Shear Image'

> name='shearlayer'

+ tooltip='Shear Layer'

> name='shift_brush_color_clockwise'

+ tooltip='Shift brush colour hue clockwise'

> name='shift_brush_color_counter_clockwise'

+ tooltip='Shift brush colour hue counter-clockwise'

> name='show-global-selection-mask'

+ tooltip='Shows global selection as a usual selection mask in <interface>Layers</interface> docker'

> name='showStatusBar'

+ tooltip='Show or hide the status bar'

> name='show_brush_editor'

+ tooltip='Show Brush Editor (F5)'

> name='show_brush_presets'

+ tooltip='Show Brush Presets (F6)'

> name='show_snap_options_popup'

+ tooltip='Show Snap Options Popup (Shift+S)'

> name='show_wg_color_history'

+ tooltip='Show colour history'

> name='show_wg_color_selector'

+ tooltip='Show colour selector (Shift+O)'

> name='show_wg_mypaint_selector'

+ tooltip='Show MyPaint selector'

> name='show_wg_shade_selector'

+ tooltip='Show shade selector'

> name='shrinkselection'

+ tooltip='Shrink Selection'

> name='smoothselection'

+ tooltip='Smooth'

> name='softProof'

+ tooltip='Turns on Soft Proofing (Ctrl+Y)'

> name='split_alpha_into_mask'

+ tooltip='Alpha into Mask'

> name='split_alpha_save_merged'

+ tooltip='Save Merged'

> name='split_alpha_write'

+ tooltip='Write as Alpha'

> name='stop_playback'

+ tooltip='Stop animation'

> name='stroke_selection'

+ tooltip='Stroke selection'

> name='stroke_shapes'

+ tooltip='Stroke selected shapes'

> name='style_menu'

+ tooltip='Styles'

> name='switchToPreviouslyActiveNode'

+ tooltip='Activate previously selected layer (;)'

> name='switch_application_language'

+ tooltip='Switch Application Language'

> name='switchto_snapshot'

+ tooltip='Switch to selected snapshot'

> name='sysinfo'

+ tooltip='Show system information for bug reports.'

> name='tablet_debugger'

+ tooltip='Toggle Tablet Debugger (Ctrl+Shift+T)'

> name='tangents_sharp'

+ tooltip='Sharp interpolation tangents.'

> name='tangents_smooth'

+ tooltip='Smooth interpolation tangents.'

> name='ten_brushes'

+ tooltip='Assign ten brush presets to ten shortcuts.'

> name='ten_scripts'

+ tooltip='Assign ten scripts to ten shortcuts.'

> name='theme_menu'

+ tooltip='Themes'

> name='toggle-selection-overlay-mode'

+ tooltip='Toggle Selection Display Mode'

> name='toggle_assistant'

+ tooltip='Toggle Snap to Assistants (Ctrl+Shift+L)'

> name='toggle_brush_outline'

+ tooltip='Disable the brush outline, or enable the previously used brush outline shape if already disabled'

> name='toggle_display_selection'

+ tooltip='Display Selection (Ctrl+H)'

> name='toggle_fg_bg'

+ tooltip='Swap foreground and background colours (X)'

> name='toggle_layer_alpha_lock'

+ tooltip='Toggle layer alpha'

> name='toggle_layer_inherit_alpha'

+ tooltip='Toggle layer alpha inheritance'

> name='toggle_layer_lock'

+ tooltip='Toggle layer lock'

> name='toggle_layer_soloing'

+ tooltip='Toggle layer soloing, temporarily disabling visibility of all non-child layers.'

> name='toggle_layer_visibility'

+ tooltip='Toggle layer visibility'

> name='toggle_onion_skin'

+ tooltip='Toggle onion skin'

> name='toggle_playback'

+ tooltip='Play / pause animation'

> name='toggle_zoom_to_fit'

+ tooltip='Toggle Fit to View'

> name='trim_to_image'

+ tooltip='Trim to Image Size'

> name='undo_polygon_selection'

+ tooltip='Undo Polygon Selection Points (Shift+Z)'

> name='unifylayerscolorspace'

+ tooltip='Convert all the layers into the image colour space (if they happen to have a different colour space)'

> name='update_playback_range'

+ tooltip='Update Playback Range'

> name='view_detached_canvas'

+ tooltip='Show the canvas on a separate window'

> name='view_grid'

+ tooltip="Show Grid (Ctrl+Shift+')"

> name='view_lock_guides'

+ tooltip='Lock or unlock guides'

> name='view_newwindow'

+ tooltip='New Window'

> name='view_pixel_grid'

+ tooltip='Show Pixel Grid'

> name='view_print_size'

+ tooltip='Map the canvas display to print size, based on the image resolution.'

> name='view_ruler'

+ tooltip='Show Rulers'

> name='view_show_canvas_only'

+ tooltip='Show just the canvas or the whole window (Tab)'

> name='view_show_guides'

+ tooltip='Show or hide guides'

> name='view_snap_bounding_box'

+ tooltip='Snap Bounding Box'

> name='view_snap_extension'

+ tooltip='Snap Extension'

> name='view_snap_image_bounds'

+ tooltip='Snap Image Bounds'

> name='view_snap_image_center'

+ tooltip='Snap Image Centre'

> name='view_snap_intersection'

+ tooltip='Snap Intersection'

> name='view_snap_node'

+ tooltip='Snap Node'

> name='view_snap_orthogonal'

+ tooltip='Snap Orthogonal'

> name='view_snap_to_grid'

+ tooltip='Snap To Grid (Ctrl+Shift+;)'

> name='view_snap_to_guides'

+ tooltip='Snap cursor to guides position'

> name='view_snap_to_pixel'

+ tooltip='Snap Pixel'

> name='view_toggle_assistant_previews'

+ tooltip='Show Assistant Previews (Ctrl+Alt+Num+0)'

> name='view_toggle_painting_assistants'

+ tooltip='Show Painting Assistants'

> name='view_toggle_reference_images'

+ tooltip='Show Reference Images'

> name='view_toggledockers'

+ tooltip='Show Dockers'

> name='view_toggledockertitlebars'

+ tooltip='Show Docker Titlebars'

> name='view_zoom_in'

+ tooltip='Zoom In (Ctrl+=)'

> name='view_zoom_out'

+ tooltip='Zoom Out (Ctrl+-)'

> name='vmirror_action'

+ tooltip='Vertical Mirror Tool'

> name='waveletdecompose'

+ tooltip='Wavelet Decompose'

> name='wgcs_darken_color'

+ tooltip='Decreases value, lightness, intensity or luma of the selected colour, depending on selected colour model'

> name='wgcs_decrease_saturation'

+ tooltip='Decrease saturation of the selected colour'

> name='wgcs_increase_saturation'

+ tooltip='Increase saturation of the selected colour'

> name='wgcs_lighten_color'

+ tooltip='Increase value, lightness, intensity or luma of the selected colour, depending on selected colour model'

> name='wgcs_shift_hue_clockwise'

+ tooltip='Shift hue of the selected colour clockwise'

> name='wgcs_shift_hue_counterclockwise'

+ tooltip='Shift hue of the selected colour counter-clockwise'

> name='window'

+ tooltip='Window'

> name='windows_cascade'

+ tooltip='Cascade'

> name='windows_next'

+ tooltip='Next'

> name='windows_previous'

+ tooltip='Previous'

> name='windows_tile'

+ tooltip='Tile'

> name='workspaces'

+ tooltip='Workspaces'

> name='wrap_around_h_axis'

+ tooltip='Wrap Around Horizontally'

> name='wrap_around_hv_axis'

+ tooltip='Wrap Around Both Directions'

> name='wrap_around_mode'

+ tooltip='Wrap Around Mode (Shift+W)'

> name='wrap_around_v_axis'

+ tooltip='Wrap Around Vertically'

> name='zoom_to_100pct'

+ tooltip='Zoom to 100% (Ctrl+0)'

> name='zoom_to_fit'

+ tooltip='Fit Canvas to View'

> name='zoom_to_fit_curve'

+ tooltip='Zoom view to fit curve.'

> name='zoom_to_fit_height'

+ tooltip='Fit Canvas to View Height'

> name='zoom_to_fit_range'

+ tooltip='Zoom view to fit channel range.'

> name='zoom_to_fit_width'

+ tooltip='Fit Canvas to View Width'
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
	text = i.iconText()
	
	print(f'> {name=}\n+ {tooltip=}\n+ {text=}')
```
# Actions

> name='BrushesAndStuff'

+ tooltip='Hide Brushes and Stuff Toolbar'

+ text='Hide Brushes and Stuff Toolbar'

> name='EditLayerMetaData'

+ tooltip='Edit metadata'

+ text='Edit metadata'

> name='InteractionTool'

+ tooltip='Select Shapes Tool'

+ text='Select Shapes Tool'

> name='KarbonCalligraphyTool'

+ tooltip='Calligraphy'

+ text='Calligraphy'

> name='KisAssistantTool'

+ tooltip='Assistant Tool (Ctrl+Alt+Num+2)'

+ text='Assistant Tool'

> name='KisToolCrop'

+ tooltip='Crop the image to an area (C)'

+ text='Crop the image to an area'

> name='KisToolEncloseAndFill'

+ tooltip='Enclose and Fill Tool'

+ text='Enclose and Fill Tool'

> name='KisToolPath'

+ tooltip='Bezier Curve Tool. Shift-mouseclick or double-click ends the curve.'

+ text='Bezier Curve Tool. Shift-mouseclick or double-click ends the curve.'

> name='KisToolPencil'

+ tooltip='Freehand Path Tool'

+ text='Freehand Path Tool'

> name='KisToolPolygon'

+ tooltip='Polygon Tool. Shift-mouseclick ends the polygon.'

+ text='Polygon Tool. Shift-mouseclick ends the polygon.'

> name='KisToolPolyline'

+ tooltip='Polyline Tool. Shift-mouseclick ends the polyline.'

+ text='Polyline Tool. Shift-mouseclick ends the polyline.'

> name='KisToolSelectContiguous'

+ tooltip='Contiguous Selection Tool'

+ text='Contiguous Selection Tool'

> name='KisToolSelectElliptical'

+ tooltip='Elliptical Selection Tool (J)'

+ text='Elliptical Selection Tool'

> name='KisToolSelectMagnetic'

+ tooltip='Magnetic Curve Selection Tool'

+ text='Magnetic Curve Selection Tool'

> name='KisToolSelectOutline'

+ tooltip='Freehand Selection Tool (S)'

+ text='Freehand Selection Tool'

> name='KisToolSelectPath'

+ tooltip='Bezier Curve Selection Tool'

+ text='Bezier Curve Selection Tool'

> name='KisToolSelectPolygonal'

+ tooltip='Polygonal Selection Tool'

+ text='Polygonal Selection Tool'

> name='KisToolSelectRectangular'

+ tooltip='Rectangular Selection Tool (Ctrl+R)'

+ text='Rectangular Selection Tool'

> name='KisToolSelectSimilar'

+ tooltip='Similar Colour Selection Tool'

+ text='Similar Colour Selection Tool'

> name='KisToolTransform'

+ tooltip='Transform a layer or a selection (Ctrl+T)'

+ text='Transform a layer or a selection'

> name='KritaFill/KisToolFill'

+ tooltip='Fill a contiguous area of colour with a colour, or fill a selection. (F)'

+ text='Fill Tool'

> name='KritaFill/KisToolGradient'

+ tooltip='Draw a gradient. (G)'

+ text='Gradient Tool'

> name='KritaSelected/KisToolColorSampler'

+ tooltip='Sample a colour from the image or current layer (P)'

+ text='Colour Sampler'

> name='KritaShape/KisToolBrush'

+ tooltip='Freehand Brush Tool (B)'

+ text='Freehand Brush Tool'

> name='KritaShape/KisToolDyna'

+ tooltip='Dynamic Brush Tool'

+ text='Dynamic Brush Tool'

> name='KritaShape/KisToolEllipse'

+ tooltip='Ellipse Tool (Shift+J)'

+ text='Ellipse Tool'

> name='KritaShape/KisToolLazyBrush'

+ tooltip='Colourise Mask Tool'

+ text='Colourise Mask Tool'

> name='KritaShape/KisToolLine'

+ tooltip='Line Tool'

+ text='Line Tool'

> name='KritaShape/KisToolMeasure'

+ tooltip='Measure the distance between two points'

+ text='Measurement Tool'

> name='KritaShape/KisToolMultiBrush'

+ tooltip='Multibrush Tool (Q)'

+ text='Multibrush Tool'

> name='KritaShape/KisToolRectangle'

+ tooltip='Rectangle Tool (Shift+R)'

+ text='Rectangle Tool'

> name='KritaShape/KisToolSmartPatch'

+ tooltip='Smart Patch Tool'

+ text='Smart Patch Tool'

> name='KritaTransform/KisToolMove'

+ tooltip='Move a layer (T)'

+ text='Move Tool'

> name='LayerGroupSwitcher/next'

+ tooltip='Move into next group'

+ text='Move into next group'

> name='LayerGroupSwitcher/previous'

+ tooltip='Move into previous group'

+ text='Move into previous group'

> name='Next Blending Mode'

+ tooltip='Next Blending Mode (Alt+Shift++)'

+ text='Next Blending Mode'

> name='PanTool'

+ tooltip='Pan Tool'

+ text='Pan Tool'

> name='PathTool'

+ tooltip='Edit Shapes Tool'

+ text='Edit Shapes Tool'

> name='Previous Blending Mode'

+ tooltip='Previous Blending Mode (Alt+Shift+-)'

+ text='Previous Blending Mode'

> name='QMic'

+ tooltip="Start G'Mic-Qt"

+ text="Start G'Mic-Qt"

> name='QMicAgain'

+ tooltip="Apply the last G'Mic-Qt action again"

+ text="Apply the last G'Mic-Qt action again"

> name='RenameCurrentLayer'

+ tooltip='Rename current layer (F2)'

+ text='Rename current layer'

> name='Select Behind Blending Mode'

+ tooltip='Select Behind Blending Mode (Alt+Shift+Q)'

+ text='Select Behind Blending Mode'

> name='Select Clear Blending Mode'

+ tooltip='Select Clear Blending Mode (Alt+Shift+R)'

+ text='Select Clear Blending Mode'

> name='Select Color Blending Mode'

+ tooltip='Select Colour Blending Mode (Alt+Shift+C)'

+ text='Select Colour Blending Mode'

> name='Select Color Burn Blending Mode'

+ tooltip='Select Colour Burn Blending Mode (Alt+Shift+B)'

+ text='Select Colour Burn Blending Mode'

> name='Select Color Dodge Blending Mode'

+ tooltip='Select Colour Dodge Blending Mode (Alt+Shift+D)'

+ text='Select Colour Dodge Blending Mode'

> name='Select Darken Blending Mode'

+ tooltip='Select Darken Blending Mode (Alt+Shift+K)'

+ text='Select Darken Blending Mode'

> name='Select Difference Blending Mode'

+ tooltip='Select Difference Blending Mode (Alt+Shift+E)'

+ text='Select Difference Blending Mode'

> name='Select Dissolve Blending Mode'

+ tooltip='Select Dissolve Blending Mode (Alt+Shift+I)'

+ text='Select Dissolve Blending Mode'

> name='Select Exclusion Blending Mode'

+ tooltip='Select Exclusion Blending Mode (Alt+Shift+X)'

+ text='Select Exclusion Blending Mode'

> name='Select Hard Light Blending Mode'

+ tooltip='Select Hard Light Blending Mode (Alt+Shift+H)'

+ text='Select Hard Light Blending Mode'

> name='Select Hard Mix Blending Mode'

+ tooltip='Select Hard Mix Blending Mode (Alt+Shift+L)'

+ text='Select Hard Mix Blending Mode'

> name='Select Hard Overlay Blending Mode'

+ tooltip='Select Hard Overlay Blending Mode (Alt+Shift+P)'

+ text='Select Hard Overlay Blending Mode'

> name='Select Hue Blending Mode'

+ tooltip='Select Hue Blending Mode (Alt+Shift+U)'

+ text='Select Hue Blending Mode'

> name='Select Lighten Blending Mode'

+ tooltip='Select Lighten Blending Mode (Alt+Shift+G)'

+ text='Select Lighten Blending Mode'

> name='Select Linear Burn Blending Mode'

+ tooltip='Select Linear Burn Blending Mode (Alt+Shift+A)'

+ text='Select Linear Burn Blending Mode'

> name='Select Linear Dodge Blending Mode'

+ tooltip='Select Linear Dodge Blending Mode (Alt+Shift+W)'

+ text='Select Linear Dodge Blending Mode'

> name='Select Linear Light Blending Mode'

+ tooltip='Select Linear Light Blending Mode (Alt+Shift+J)'

+ text='Select Linear Light Blending Mode'

> name='Select Luminosity Blending Mode'

+ tooltip='Select Luminosity Blending Mode (Alt+Shift+Y)'

+ text='Select Luminosity Blending Mode'

> name='Select Multiply Blending Mode'

+ tooltip='Select Multiply Blending Mode (Alt+Shift+M)'

+ text='Select Multiply Blending Mode'

> name='Select Normal Blending Mode'

+ tooltip='Select Normal Blending Mode (Alt+Shift+N)'

+ text='Select Normal Blending Mode'

> name='Select Overlay Blending Mode'

+ tooltip='Select Overlay Blending Mode (Alt+Shift+O)'

+ text='Select Overlay Blending Mode'

> name='Select Pin Light Blending Mode'

+ tooltip='Select Pin Light Blending Mode (Alt+Shift+Z)'

+ text='Select Pin Light Blending Mode'

> name='Select Saturation Blending Mode'

+ tooltip='Select Saturation Blending Mode (Alt+Shift+T)'

+ text='Select Saturation Blending Mode'

> name='Select Screen Blending Mode'

+ tooltip='Select Screen Blending Mode (Alt+Shift+S)'

+ text='Select Screen Blending Mode'

> name='Select Soft Light Blending Mode'

+ tooltip='Select Soft Light Blending Mode (Alt+Shift+F)'

+ text='Select Soft Light Blending Mode'

> name='Select Vivid Light Blending Mode'

+ tooltip='Select Vivid Light Blending Mode (Alt+Shift+V)'

+ text='Select Vivid Light Blending Mode'

> name='SvgTextTool'

+ tooltip='Text Tool'

+ text='Text Tool'

> name='ToolReferenceImages'

+ tooltip='Reference Images Tool'

+ text='Reference Images Tool'

> name='ZoomTool'

+ tooltip='Zoom Tool'

+ text='Zoom Tool'

> name='activateNextLayer'

+ tooltip='Activate next layer (PgUp)'

+ text='Activate next layer'

> name='activateNextSiblingLayer'

+ tooltip='Activate next sibling layer'

+ text='Activate next sibling layer'

> name='activatePreviousLayer'

+ tooltip='Activate previous layer (PgDown)'

+ text='Activate previous layer'

> name='activatePreviousSiblingLayer'

+ tooltip='Activate previous sibling layer'

+ text='Activate previous sibling layer'

> name='activate_preset_0'

+ tooltip=' (Ctrl+Alt+0)'

+ text='Activate Brush Preset 0'

> name='activate_preset_1'

+ tooltip=' (Ctrl+Alt+1)'

+ text='Activate Brush Preset 1'

> name='activate_preset_2'

+ tooltip=' (Ctrl+Alt+2)'

+ text='Activate Brush Preset 2'

> name='activate_preset_3'

+ tooltip=' (Ctrl+Alt+3)'

+ text='Activate Brush Preset 3'

> name='activate_preset_4'

+ tooltip=' (Ctrl+Alt+4)'

+ text='Activate Brush Preset 4'

> name='activate_preset_5'

+ tooltip=' (Ctrl+Alt+5)'

+ text='Activate Brush Preset 5'

> name='activate_preset_6'

+ tooltip=' (Ctrl+Alt+6)'

+ text='Activate Brush Preset 6'

> name='activate_preset_7'

+ tooltip=' (Ctrl+Alt+7)'

+ text='Activate Brush Preset 7'

> name='activate_preset_8'

+ tooltip=' (Ctrl+Alt+8)'

+ text='Activate Brush Preset 8'

> name='activate_preset_9'

+ tooltip=' (Ctrl+Alt+9)'

+ text='Activate Brush Preset 9'

> name='add_blank_frame'

+ tooltip='Add blank frame'

+ text='Add blank frame'

> name='add_duplicate_frame'

+ tooltip='Add duplicate frame'

+ text='Add duplicate frame'

> name='add_new_adjustment_layer'

+ tooltip='Add a new Filter Layer'

+ text='Filter Layer'

> name='add_new_clone_layer'

+ tooltip='Add a new Clone Layer'

+ text='Clone Layer'

> name='add_new_colorize_mask'

+ tooltip='Add a new Colourise Mask'

+ text='Colourise Mask'

> name='add_new_file_layer'

+ tooltip='Add a new File Layer'

+ text='File Layer'

> name='add_new_fill_layer'

+ tooltip='Add a new Fill Layer'

+ text='Fill Layer'

> name='add_new_filter_mask'

+ tooltip='Add a new Filter Mask'

+ text='Filter Mask'

> name='add_new_group_layer'

+ tooltip='Add a new Group Layer'

+ text='Group Layer'

> name='add_new_paint_layer'

+ tooltip='Add a new Paint Layer (Ins)'

+ text='Paint Layer'

> name='add_new_selection_mask'

+ tooltip='Add a new Local Selection'

+ text='Local Selection'

> name='add_new_shape_layer'

+ tooltip='Add a new Vector Layer (Shift+Ins)'

+ text='Vector Layer'

> name='add_new_transform_mask'

+ tooltip='Add a new Transform Mask'

+ text='Transform Mask'

> name='add_new_transparency_mask'

+ tooltip='Add a new Transparency Mask'

+ text='Transparency Mask'

> name='add_scalar_keyframes'

+ tooltip='Adds keyframe to control scalar property'

+ text='Add scalar keyframes'

> name='adjust_filters'

+ tooltip='Adjust'

+ text='Adjust'

> name='artistic_filters'

+ tooltip='Artistic'

+ text='Artistic'

> name='auto_key'

+ tooltip='Auto Frame Mode'

+ text='Auto Frame Mode'

> name='blur_filters'

+ tooltip='Blur'

+ text='Blur'

> name='borderselection'

+ tooltip='Border Selection'

+ text='Border Selection'

> name='brushslider1'

+ tooltip='Brush option slider 1'

+ text='Brush option slider 1'

> name='brushslider2'

+ tooltip='Brush option slider 2'

+ text='Brush option slider 2'

> name='brushslider3'

+ tooltip='Brush option slider 3'

+ text='Brush option slider 3'

> name='brushslider4'

+ tooltip='Brush option slider 4'

+ text='Brush option slider 4'

> name='buginfo'

+ tooltip='Show Krita log for bug reports.'

+ text='Show Krita log for bug reports.'

> name='calligraphy_decrease_angle'

+ tooltip='Calligraphy: decrease angle'

+ text='Calligraphy: decrease angle'

> name='calligraphy_decrease_width'

+ tooltip='Calligraphy: decrease width'

+ text='Calligraphy: decrease width'

> name='calligraphy_increase_angle'

+ tooltip='Calligraphy: increase angle'

+ text='Calligraphy: increase angle'

> name='calligraphy_increase_width'

+ tooltip='Calligraphy: increase width'

+ text='Calligraphy: increase width'

> name='canvassize'

+ tooltip='Resize Canvas (Ctrl+Alt+C)'

+ text='Resize Canvas'

> name='chooseBackgroundColor'

+ tooltip='Choose Background Colour'

+ text='Open Background colour selector'

> name='chooseForegroundColor'

+ tooltip='Choose Foreground Colour'

+ text='Open Foreground colour selector'

> name='clear'

+ tooltip='Clear (Del)'

+ text='Clear'

> name='clear_animation_cache'

+ tooltip='Clear entire animation cache. Useful for debugging.'

+ text='Clear Cache'

> name='clones_array'

+ tooltip='Clones Array'

+ text='Clones Array'

> name='color_filters'

+ tooltip='Colours'

+ text='Colours'

> name='color_space'

+ tooltip='Plugin to change colour space of selected documents.'

+ text='Colour Space'

> name='colorrange'

+ tooltip='Select from Colour Range'

+ text='Select from Colour Range'

> name='command_bar_open'

+ tooltip='Open the command bar to search through actions. (Ctrl+Return)'

+ text='Search Actions'

> name='composite_actions'

+ tooltip='Brush composite'

+ text='Brush composite'

> name='convert-to-path'

+ tooltip='To Path (P)'

+ text='To Path'

> name='convert_group_to_animated'

+ tooltip='Convert child layers into animation frames'

+ text='Convert child layers into animation frames'

> name='convert_selection_to_shape'

+ tooltip='Convert to Shape'

+ text='Convert to Shape'

> name='convert_shapes_to_vector_selection'

+ tooltip='Convert Shapes to Vector Selection'

+ text='Convert Shapes to Vector Selection'

> name='convert_to_animated'

+ tooltip='Convert layer into animation frames'

+ text='Convert layer into animation frames'

> name='convert_to_file_layer'

+ tooltip='Saves out the layers into a new image and then references that image.'

+ text='Convert to File Layer'

> name='convert_to_filter_mask'

+ tooltip='to Filter Mask'

+ text='to Filter Mask'

> name='convert_to_paint_layer'

+ tooltip='to Paint Layer'

+ text='to Paint Layer'

> name='convert_to_raster_selection'

+ tooltip='Convert to Raster Selection'

+ text='Convert to Raster Selection'

> name='convert_to_selection_mask'

+ tooltip='to Selection Mask'

+ text='to Selection Mask'

> name='convert_to_transparency_mask'

+ tooltip='to Transparency Mask'

+ text='to Transparency Mask'

> name='convert_to_vector_selection'

+ tooltip='Convert to Vector Selection'

+ text='Convert to Vector Selection'

> name='copy_columns_to_clipboard'

+ tooltip='Copy columns to clipboard'

+ text='Copy Columns'

> name='copy_frames'

+ tooltip='Copy frames to clipboard'

+ text='Copy Keyframes'

> name='copy_frames_as_clones'

+ tooltip='Clone frames to clipboard'

+ text='Clone Keyframes'

> name='copy_layer_clipboard'

+ tooltip='Copy layer to clipboard'

+ text='Copy layer to clipboard'

> name='copy_layer_style'

+ tooltip='Copy Layer Style from the Current Node'

+ text='Copy Layer Style'

> name='copy_merged'

+ tooltip='Copy merged (Ctrl+Shift+C)'

+ text='Copy merged'

> name='copy_selection_to_new_layer'

+ tooltip='Copy Selection to New Layer (Ctrl+Alt+J)'

+ text='Copy Selection to New Layer'

> name='copy_sharp'

+ tooltip='Copy (sharp)'

+ text='Copy (sharp)'

> name='crashlog'

+ tooltip='Show crash log for bug reports.'

+ text='Show crash log for bug reports.'

> name='create_copy'

+ tooltip='Create Copy From Current Image'

+ text='Create Copy From Current Image'

> name='create_quick_clipping_group'

+ tooltip='Group selected layers and add a layer with clipped alpha channel (Ctrl+Shift+G)'

+ text='Quick Clipping Group'

> name='create_quick_group'

+ tooltip='Create a group layer containing selected layers (Ctrl+G)'

+ text='Quick Group'

> name='create_snapshot'

+ tooltip='Create Snapshot'

+ text='Create Snapshot'

> name='create_template'

+ tooltip='Create Template From Image'

+ text='Create Template From Image'

> name='cut_columns_to_clipboard'

+ tooltip='Cut columns to clipboard'

+ text='Cut Columns'

> name='cut_frames'

+ tooltip='Cut frames to clipboard'

+ text='Cut Keyframes'

> name='cut_layer_clipboard'

+ tooltip='Cut layer to clipboard'

+ text='Cut layer to clipboard'

> name='cut_selection_to_new_layer'

+ tooltip='Cut Selection to New Layer (Ctrl+Shift+J)'

+ text='Cut Selection to New Layer'

> name='cut_sharp'

+ tooltip='Cut (sharp)'

+ text='Cut (sharp)'

> name='dbexplorer'

+ tooltip='Resources Cache Database'

+ text='Resources Cache Database'

> name='decrease_brush_size'

+ tooltip='Decrease Brush Size (Shift+F)'

+ text='Decrease Brush Size'

> name='decrease_fade'

+ tooltip='Decrease brush Fade'

+ text='Decrease Fade'

> name='decrease_flow'

+ tooltip='Decrease brush Flow'

+ text='Decrease Flow'

> name='decrease_opacity'

+ tooltip='Decrease brush Opacity (Shift+E)'

+ text='Decrease Opacity'

> name='decrease_scatter'

+ tooltip='Decrease brush Scatter strength'

+ text='Decrease Scatter'

> name='deselect'

+ tooltip='Deselect (Ctrl+D)'

+ text='Deselect'

> name='disable_pressure'

+ tooltip='Use Pen Pressure'

+ text='Use Pen Pressure'

> name='document_tools'

+ tooltip='Plugin to manipulate properties of selected documents.'

+ text='Document Tools'

> name='drop_frames'

+ tooltip='Drop Frames, enable to preserve playback timing.'

+ text='Drop Frames'

> name='dual'

+ tooltip='Colour'

+ text='Choose foreground and background colours'

> name='duplicatelayer'

+ tooltip='Duplicate Layer or Mask (Ctrl+J)'

+ text='Duplicate Layer or Mask'

> name='edge_filters'

+ tooltip='Edge Detection'

+ text='Edge Detection'

> name='editToolBar'

+ tooltip='Hide Edit Toolbar'

+ text='Hide Edit Toolbar'

> name='edit_copy'

+ tooltip='Copy selection to clipboard (Ctrl+C)'

+ text='Copy'

> name='edit_cut'

+ tooltip='Cut selection to clipboard (Ctrl+X)'

+ text='Cut'

> name='edit_paste'

+ tooltip='Paste clipboard content (Ctrl+V)'

+ text='Paste'

> name='edit_redo'

+ tooltip='Redo last undone action (Ctrl+Shift+Z)'

+ text='Redo'

> name='edit_selection'

+ tooltip='Edit Selection'

+ text='Edit Selection'

> name='edit_undo'

+ tooltip='Undo last action (Ctrl+Z)'

+ text='Undo'

> name='emboss_filters'

+ tooltip='Emboss'

+ text='Emboss'

> name='enhance_filters'

+ tooltip='Enhance'

+ text='Enhance'

> name='erase_action'

+ tooltip='Set eraser mode (E)'

+ text='Set eraser mode'

> name='eraser_preset_action'

+ tooltip='Toggle eraser preset'

+ text='Toggle eraser preset'

> name='execute_script_1'

+ tooltip=' (Ctrl+Shift+1)'

+ text='Execute Script 1'

> name='execute_script_10'

+ tooltip=' (Ctrl+Shift+0)'

+ text='Execute Script 10'

> name='execute_script_2'

+ tooltip=' (Ctrl+Shift+2)'

+ text='Execute Script 2'

> name='execute_script_3'

+ tooltip=' (Ctrl+Shift+3)'

+ text='Execute Script 3'

> name='execute_script_4'

+ tooltip=' (Ctrl+Shift+4)'

+ text='Execute Script 4'

> name='execute_script_5'

+ tooltip=' (Ctrl+Shift+5)'

+ text='Execute Script 5'

> name='execute_script_6'

+ tooltip=' (Ctrl+Shift+6)'

+ text='Execute Script 6'

> name='execute_script_7'

+ tooltip=' (Ctrl+Shift+7)'

+ text='Execute Script 7'

> name='execute_script_8'

+ tooltip=' (Ctrl+Shift+8)'

+ text='Execute Script 8'

> name='execute_script_9'

+ tooltip=' (Ctrl+Shift+9)'

+ text='Execute Script 9'

> name='expanding_spacer_0'

+ tooltip='Expanding Spacer'

+ text='Expanding Spacer'

> name='expanding_spacer_1'

+ tooltip='Expanding Spacer'

+ text='Expanding Spacer'

> name='export_layers'

+ tooltip='Plugin to export layers from a document.'

+ text='Export Layers'

> name='featherselection'

+ tooltip='Feather Selection (Shift+F6)'

+ text='Feather Selection'

> name='file_close'

+ tooltip='Close (Ctrl+W)'

+ text='Close'

> name='file_close_all'

+ tooltip='Close All (Ctrl+Shift+W)'

+ text='Close All'

> name='file_documentinfo'

+ tooltip='Document Information'

+ text='Document Information'

> name='file_export_advanced'

+ tooltip='Advanced Export'

+ text='Export'

> name='file_export_file'

+ tooltip='Export'

+ text='Export'

> name='file_import_animation'

+ tooltip='Import animation frames'

+ text='Import animation frames'

> name='file_import_file'

+ tooltip='Open existing Document as Untitled Document'

+ text='Open existing Document as Untitled Document'

> name='file_import_video_animation'

+ tooltip='Import video animation'

+ text='Import video animation'

> name='file_new'

+ tooltip='Create new document (Ctrl+N)'

+ text='New'

> name='file_open'

+ tooltip='Open an existing document (Ctrl+O)'

+ text='Open'

> name='file_open_recent'

+ tooltip='Open a document which was recently opened'

+ text='Open Recent'

> name='file_quit'

+ tooltip='Quit application (Ctrl+Q)'

+ text='Quit'

> name='file_save'

+ tooltip='Save'

+ text='Save'

> name='file_save_as'

+ tooltip='Save document under a new name (Ctrl+Shift+S)'

+ text='Save As'

> name='file_sessions'

+ tooltip='Open session manager'

+ text='Sessions'

> name='fill_selection_background_color'

+ tooltip='Fill with Background Colour (Backspace)'

+ text='Fill with Background Colour'

> name='fill_selection_background_color_opacity'

+ tooltip='Fill with Background Colour (Opacity) (Ctrl+Backspace)'

+ text='Fill with Background Colour (Opacity)'

> name='fill_selection_foreground_color'

+ tooltip='Fill with Foreground Colour (Shift+Backspace)'

+ text='Fill with Foreground Colour'

> name='fill_selection_foreground_color_opacity'

+ tooltip='Fill with Foreground Colour (Opacity) (Ctrl+Shift+Backspace)'

+ text='Fill with Foreground Colour (Opacity)'

> name='fill_selection_pattern'

+ tooltip='Fill with Pattern'

+ text='Fill with Pattern'

> name='fill_selection_pattern_opacity'

+ tooltip='Fill with Pattern (Opacity)'

+ text='Fill with Pattern (Opacity)'

> name='filter_apply_again'

+ tooltip='Apply Filter Again (Ctrl+F)'

+ text='Apply Filter Again'

> name='filter_apply_reprompt'

+ tooltip='Reapply Last Used Filter with Prompt for Configuration'

+ text='Reapply Last Used Filter with Prompt for Configuration'

> name='filter_manager'

+ tooltip='Plugin to filters management.'

+ text='Filter Manager'

> name='first_frame'

+ tooltip='First Frame'

+ text='First Frame'

> name='flatten_image'

+ tooltip='Flatten image (Ctrl+Shift+E)'

+ text='Flatten image'

> name='flatten_layer'

+ tooltip='Flatten Layer'

+ text='Flatten Layer'

> name='fullscreen'

+ tooltip='Display the window in full screen (Ctrl+Shift+F)'

+ text='Full Screen Mode'

> name='gamutCheck'

+ tooltip='Turns on warnings for colours out of proofed gamut, needs soft proofing to be turned on. (Ctrl+Shift+Y)'

+ text='Turns on warnings for colours out of proofed gamut, needs soft proofing to be turned on.'

> name='gradients'

+ tooltip='Gradients'

+ text='Gradients'

> name='growselection'

+ tooltip='Grow Selection'

+ text='Grow Selection'

> name='help_about_app'

+ tooltip='About Krita'

+ text='About Krita'

> name='help_about_kde'

+ tooltip='About KDE'

+ text='About KDE'

> name='help_contents'

+ tooltip='Krita Handbook (F1)'

+ text='Krita Handbook'

> name='help_report_bug'

+ tooltip='Report Bug'

+ text='Report Bug'

> name='hmirror_action'

+ tooltip='Horizontal Mirror Tool'

+ text='Horizontal Mirror Tool'

> name='image_color'

+ tooltip='Change the background colour of the image'

+ text='Image Background Colour and Transparency'

> name='image_properties'

+ tooltip='Properties'

+ text='Properties'

> name='imagecolorspaceconversion'

+ tooltip='Convert Image Colour Space'

+ text='Convert Image Colour Space'

> name='imagesize'

+ tooltip='Scale Image To New Size (Ctrl+Alt+I)'

+ text='Scale Image To New Size'

> name='imagesplit'

+ tooltip='Image Split'

+ text='Image Split'

> name='import_layer_as_filter_mask'

+ tooltip='as Filter Mask'

+ text='as Filter Mask'

> name='import_layer_as_paint_layer'

+ tooltip='as Paint Layer'

+ text='as Paint Layer'

> name='import_layer_as_selection_mask'

+ tooltip='as Selection Mask'

+ text='as Selection Mask'

> name='import_layer_as_transparency_mask'

+ tooltip='as Transparency Mask'

+ text='as Transparency Mask'

> name='import_layer_from_file'

+ tooltip='Import Layer'

+ text='Import Layer'

> name='increase_brush_size'

+ tooltip='Increase Brush Size (Shift+R)'

+ text='Increase Brush Size'

> name='increase_fade'

+ tooltip='Increase brush Fade'

+ text='Increase Fade'

> name='increase_flow'

+ tooltip='Increase brush Flow'

+ text='Increase Flow'

> name='increase_opacity'

+ tooltip='Increase brush Opacity (Shift+D)'

+ text='Increase Opacity'

> name='increase_scatter'

+ tooltip='Increase brush Scatter strength'

+ text='Increase Scatter'

> name='insert_column_left'

+ tooltip='Insert column to the left of selection, moving the tail of animation to the right'

+ text='Insert Column Left'

> name='insert_column_right'

+ tooltip='Insert column to the right of selection, moving the tail of animation to the right'

+ text='Insert Column Right'

> name='insert_hold_column'

+ tooltip='Insert a hold column into the frame at the current position'

+ text='Insert Hold Column'

> name='insert_hold_frame'

+ tooltip='Insert a hold frame after every keyframe'

+ text='Insert Hold Frame'

> name='insert_keyframe_left'

+ tooltip='Insert keyframes to the left of selection, moving the tail of animation to the right.'

+ text='Insert Keyframe Left'

> name='insert_keyframe_right'

+ tooltip='Insert keyframes to the right of selection, moving the tail of animation to the right.'

+ text='Insert Keyframe Right'

> name='insert_multiple_columns'

+ tooltip='Insert several columns based on user parameters.'

+ text='Insert Multiple Columns'

> name='insert_multiple_hold_columns'

+ tooltip='Insert N hold columns into the frame at the current position'

+ text='Insert Multiple Hold Columns'

> name='insert_multiple_hold_frames'

+ tooltip='Insert N hold frames after every keyframe'

+ text='Insert Multiple Hold Frames'

> name='insert_multiple_keyframes'

+ tooltip='Insert several keyframes based on user parameters.'

+ text='Insert Multiple Keyframes'

> name='interpolation_bezier'

+ tooltip='Bezier curve interpolation.'

+ text='Bezier curve interpolation.'

> name='interpolation_constant'

+ tooltip='Hold constant value. No interpolation.'

+ text='Hold constant value. No interpolation.'

> name='interpolation_linear'

+ tooltip='Linear interpolation.'

+ text='Linear interpolation.'

> name='invert_selection'

+ tooltip='Invert current selection (Ctrl+Shift+I)'

+ text='Invert Selection'

> name='isolate_active_group'

+ tooltip='Isolate Active Group'

+ text='Isolate Active Group'

> name='isolate_active_layer'

+ tooltip='Isolate Active Layer'

+ text='Isolate Active Layer'

> name='krita_filter_asc-cdl'

+ tooltip='Slope, Offset, Power Filter'

+ text='Slope, Offset, Power'

> name='krita_filter_autocontrast'

+ tooltip='Auto Contrast'

+ text='Auto Contrast'

> name='krita_filter_blur'

+ tooltip='Blur'

+ text='Blur'

> name='krita_filter_burn'

+ tooltip='Burn'

+ text='Burn'

> name='krita_filter_colorbalance'

+ tooltip='Colour Balance (Ctrl+B)'

+ text='Colour Balance'

> name='krita_filter_colortoalpha'

+ tooltip='Colour to Alpha'

+ text='Colour to Alpha'

> name='krita_filter_colortransfer'

+ tooltip='Colour Transfer'

+ text='Colour Transfer'

> name='krita_filter_crosschannel'

+ tooltip='Cross-channel adjustment Filter'

+ text='Cross-channel adjustment curves'

> name='krita_filter_desaturate'

+ tooltip='Desaturate (Ctrl+Shift+U)'

+ text='Desaturate'

> name='krita_filter_dodge'

+ tooltip='Dodge'

+ text='Dodge'

> name='krita_filter_edge detection'

+ tooltip='Edge Detection'

+ text='Edge Detection'

> name='krita_filter_emboss'

+ tooltip='Emboss with Variable Depth'

+ text='Emboss with Variable Depth'

> name='krita_filter_emboss all directions'

+ tooltip='Emboss in All Directions'

+ text='Emboss in All Directions'

> name='krita_filter_emboss horizontal and vertical'

+ tooltip='Emboss Horizontal & Vertical'

+ text='Emboss Horizontal & Vertical'

> name='krita_filter_emboss horizontal only'

+ tooltip='Emboss Horizontal Only'

+ text='Emboss Horizontal Only'

> name='krita_filter_emboss laplascian'

+ tooltip='Emboss (Laplacian)'

+ text='Emboss (Laplacian)'

> name='krita_filter_emboss vertical only'

+ tooltip='Emboss Vertical Only'

+ text='Emboss Vertical Only'

> name='krita_filter_gaussian blur'

+ tooltip='Gaussian Blur'

+ text='Gaussian Blur'

> name='krita_filter_gaussianhighpass'

+ tooltip='Gaussian High Pass Filter'

+ text='Gaussian High Pass'

> name='krita_filter_gaussiannoisereducer'

+ tooltip='Gaussian Noise Reduction'

+ text='Gaussian Noise Reduction'

> name='krita_filter_gradientmap'

+ tooltip='Gradient Map Filter'

+ text='Gradient Map'

> name='krita_filter_halftone'

+ tooltip='Halftone Filter'

+ text='Halftone'

> name='krita_filter_height to normal'

+ tooltip='Height to Normal Map Filter'

+ text='Height to Normal Map'

> name='krita_filter_hsvadjustment'

+ tooltip='HSV Adjustment (Ctrl+U)'

+ text='HSV Adjustment'

> name='krita_filter_indexcolors'

+ tooltip='Index Colours'

+ text='Index Colours'

> name='krita_filter_invert'

+ tooltip='Invert (Ctrl+I)'

+ text='Invert'

> name='krita_filter_lens blur'

+ tooltip='Lens Blur'

+ text='Lens Blur'

> name='krita_filter_levels'

+ tooltip='Levels (Ctrl+L)'

+ text='Levels'

> name='krita_filter_maximize'

+ tooltip='Maximise Channel'

+ text='Maximise Channel'

> name='krita_filter_mean removal'

+ tooltip='Mean Removal'

+ text='Mean Removal'

> name='krita_filter_minimize'

+ tooltip='Minimise Channel'

+ text='Minimise Channel'

> name='krita_filter_motion blur'

+ tooltip='Motion Blur'

+ text='Motion Blur'

> name='krita_filter_noise'

+ tooltip='Random Noise'

+ text='Random Noise'

> name='krita_filter_normalize'

+ tooltip='Normalise Filter'

+ text='Normalise'

> name='krita_filter_oilpaint'

+ tooltip='Oilpaint'

+ text='Oilpaint'

> name='krita_filter_palettize'

+ tooltip='Palettise Filter'

+ text='Palettise'

> name='krita_filter_perchannel'

+ tooltip='Colour Adjustment curves (Ctrl+M)'

+ text='Colour Adjustment curves'

> name='krita_filter_phongbumpmap'

+ tooltip='Phong Bumpmap'

+ text='Phong Bumpmap'

> name='krita_filter_pixelize'

+ tooltip='Pixelise'

+ text='Pixelise'

> name='krita_filter_posterize'

+ tooltip='Posterise'

+ text='Posterise'

> name='krita_filter_raindrops'

+ tooltip='Raindrops'

+ text='Raindrops'

> name='krita_filter_randompick'

+ tooltip='Random Pick'

+ text='Random Pick'

> name='krita_filter_resettransparent'

+ tooltip='Reset Transparent'

+ text='Reset Transparent'

> name='krita_filter_roundcorners'

+ tooltip='Round Corners'

+ text='Round Corners'

> name='krita_filter_sharpen'

+ tooltip='Sharpen'

+ text='Sharpen'

> name='krita_filter_smalltiles'

+ tooltip='Small Tiles'

+ text='Small Tiles'

> name='krita_filter_threshold'

+ tooltip='Threshold Filter'

+ text='Threshold'

> name='krita_filter_unsharp'

+ tooltip='Unsharp Mask'

+ text='Unsharp Mask'

> name='krita_filter_wave'

+ tooltip='Wave'

+ text='Wave'

> name='krita_filter_waveletnoisereducer'

+ tooltip='Wavelet Noise Reducer'

+ text='Wavelet Noise Reducer'

> name='last_frame'

+ tooltip='Last Frame'

+ text='Last Frame'

> name='layer_properties'

+ tooltip='Properties (F3)'

+ text='Properties'

> name='layer_style'

+ tooltip='Layer Style'

+ text='Layer Style'

> name='layercolorspaceconversion'

+ tooltip='Convert Layer Colour Space'

+ text='Convert Layer Colour Space'

> name='layersize'

+ tooltip='Scale Layer to new Size'

+ text='Scale Layer to new Size'

> name='layersplit'

+ tooltip='Split Layer'

+ text='Split Layer'

> name='level_of_detail_mode'

+ tooltip='Instant Preview Mode (Shift+L)'

+ text='Instant Preview Mode'

> name='mainToolBar'

+ tooltip='Hide File Toolbar'

+ text='Hide File Toolbar'

> name='make_brush_color_bluer'

+ tooltip='Make brush colour more blue'

+ text='Make brush colour more blue'

> name='make_brush_color_darker'

+ tooltip='Make brush colour darker (K)'

+ text='Make brush colour darker'

> name='make_brush_color_desaturated'

+ tooltip='Make brush colour more desaturated'

+ text='Make brush colour more desaturated'

> name='make_brush_color_greener'

+ tooltip='Make brush colour more green'

+ text='Make brush colour more green'

> name='make_brush_color_lighter'

+ tooltip='Make brush colour lighter (L)'

+ text='Make brush colour lighter'

> name='make_brush_color_redder'

+ tooltip='Make brush colour more red'

+ text='Make brush colour more red'

> name='make_brush_color_saturated'

+ tooltip='Make brush colour more saturated'

+ text='Make brush colour more saturated'

> name='make_brush_color_yellower'

+ tooltip='Make brush colour more yellow'

+ text='Make brush colour more yellow'

> name='make_clones_unique'

+ tooltip='Convert clones to unique keyframe instances.'

+ text='Make Unique'

> name='manage_bundles'

+ tooltip='Manage Resource Libraries'

+ text='Manage Resource Libraries'

> name='manage_resources'

+ tooltip='Manage Resources'

+ text='Manage Resources'

> name='map_filters'

+ tooltip='Map'

+ text='Map'

> name='merge_layer'

+ tooltip='Merge with Layer Below (Ctrl+E)'

+ text='Merge with Layer Below'

> name='mirrorAllNodesX'

+ tooltip='Mirror All Layers Horizontally'

+ text='Mirror All Layers Horizontally'

> name='mirrorAllNodesY'

+ tooltip='Mirror All Layers Vertically'

+ text='Mirror All Layers Vertically'

> name='mirrorImageHorizontal'

+ tooltip='Mirror Image Horizontally (Ctrl+9)'

+ text='Mirror Image Horizontally'

> name='mirrorImageVertical'

+ tooltip='Mirror Image Vertically'

+ text='Mirror Image Vertically'

> name='mirrorNodeX'

+ tooltip='Mirror Layer Horizontally'

+ text='Mirror Layer Horizontally'

> name='mirrorNodeY'

+ tooltip='Mirror Layer Vertically'

+ text='Mirror Layer Vertically'

> name='mirrorX-hideDecorations'

+ tooltip='Hide Mirror X Line'

+ text='Hide Mirror X Line'

> name='mirrorX-lock'

+ tooltip='Lock X Line'

+ text='Lock X Line'

> name='mirrorX-moveToCenter'

+ tooltip='Move to Canvas Centre X'

+ text='Move to Canvas Centre X'

> name='mirrorY-hideDecorations'

+ tooltip='Hide Mirror Y Line'

+ text='Hide Mirror Y Line'

> name='mirrorY-lock'

+ tooltip='Lock Y Line'

+ text='Lock Y Line'

> name='mirrorY-moveToCenter'

+ tooltip='Move to Canvas Centre Y'

+ text='Move to Canvas Centre Y'

> name='mirror_actions'

+ tooltip='Mirror'

+ text='Mirror'

> name='mirror_canvas'

+ tooltip='Mirror View (M)'

+ text='Mirror View'

> name='mirror_canvas_around_canvas'

+ tooltip='Mirror View Around Canvas'

+ text='Mirror View Around Canvas'

> name='mirror_canvas_around_cursor'

+ tooltip='Mirror View Around Cursor (Alt+M)'

+ text='Mirror View Around Cursor'

> name='mirror_columns'

+ tooltip="Mirror columns' position"

+ text='Mirror Columns'

> name='mirror_frames'

+ tooltip="Mirror frames' position"

+ text='Mirror Frames'

> name='move_layer_down'

+ tooltip='Move Layer or Mask Down (Ctrl+PgDown)'

+ text='Move Layer or Mask Down'

> name='move_layer_up'

+ tooltip='Move Layer or Mask Up (Ctrl+PgUp)'

+ text='Move Layer or Mask Up'

> name='movetool-move-down'

+ tooltip='Move down (Down)'

+ text='Move down'

> name='movetool-move-down-more'

+ tooltip='Move down more (Shift+Down)'

+ text='Move down more'

> name='movetool-move-left'

+ tooltip='Move left (Left)'

+ text='Move left'

> name='movetool-move-left-more'

+ tooltip='Move left more (Shift+Left)'

+ text='Move left more'

> name='movetool-move-right'

+ tooltip='Move right (Right)'

+ text='Move right'

> name='movetool-move-right-more'

+ tooltip='Move right more (Shift+Right)'

+ text='Move right more'

> name='movetool-move-up'

+ tooltip='Move up (Up)'

+ text='Move up'

> name='movetool-move-up-more'

+ tooltip='Move up more (Shift+Up)'

+ text='Move up more'

> name='movetool-show-coordinates'

+ tooltip='Show absolute coordinates and offset while move action (Ctrl+Alt+Shift+C)'

+ text='Show Coordinates'

> name='new_from_visible'

+ tooltip='New layer from visible'

+ text='New layer from visible'

> name='next_favorite_preset'

+ tooltip='Next Favourite Preset (,)'

+ text='Next Favourite Preset'

> name='next_frame'

+ tooltip='Change time to next frame'

+ text='Next Frame'

> name='next_keyframe'

+ tooltip='Change time to next keyframe'

+ text='Next Keyframe'

> name='next_matching_keyframe'

+ tooltip='Change time to next keyframe of the same colour'

+ text='Next Matching Keyframe'

> name='next_unfiltered_keyframe'

+ tooltip='Change time to next keyframe that has visible onion skin'

+ text='Next Unfiltered Keyframe'

> name='object_align_horizontal_center'

+ tooltip='Horizontally Centre'

+ text='Horizontally Centre'

> name='object_align_horizontal_left'

+ tooltip='Align Left'

+ text='Align Left'

> name='object_align_horizontal_right'

+ tooltip='Align Right'

+ text='Align Right'

> name='object_align_vertical_bottom'

+ tooltip='Align Bottom'

+ text='Align Bottom'

> name='object_align_vertical_center'

+ tooltip='Vertically Centre'

+ text='Vertically Centre'

> name='object_align_vertical_top'

+ tooltip='Align Top'

+ text='Align Top'

> name='object_distribute_horizontal_center'

+ tooltip='Distribute centres equidistantly horizontally'

+ text='Distribute Centres Horizontally'

> name='object_distribute_horizontal_gaps'

+ tooltip='Make horizontal gaps between objects equal'

+ text='Distribute Horizontal Gap'

> name='object_distribute_horizontal_left'

+ tooltip='Distribute left edges equidistantly'

+ text='Distribute Left'

> name='object_distribute_horizontal_right'

+ tooltip='Distribute right edges equidistantly'

+ text='Distribute Right'

> name='object_distribute_vertical_bottom'

+ tooltip='Distribute bottom edges equidistantly'

+ text='Distribute Bottom'

> name='object_distribute_vertical_center'

+ tooltip='Distribute centres equidistantly vertically'

+ text='Distribute Centres Vertically'

> name='object_distribute_vertical_gaps'

+ tooltip='Make vertical gaps between objects equal'

+ text='Distribute Vertical Gap'

> name='object_distribute_vertical_top'

+ tooltip='Distribute top edges equidistantly'

+ text='Distribute Top'

> name='object_group'

+ tooltip='Group'

+ text='Group'

> name='object_intersect'

+ tooltip='Create boolean intersection of multiple objects'

+ text='Intersect'

> name='object_order_back'

+ tooltip='Send to Back (Ctrl+Shift+[)'

+ text='Send to Back'

> name='object_order_front'

+ tooltip='Bring to Front (Ctrl+Shift+])'

+ text='Bring to Front'

> name='object_order_lower'

+ tooltip='Lower (Ctrl+Alt+[)'

+ text='Lower'

> name='object_order_raise'

+ tooltip='Raise (Ctrl+Alt+])'

+ text='Raise'

> name='object_split'

+ tooltip='Split objects with multiple sub paths into multiple objects'

+ text='Split'

> name='object_subtract'

+ tooltip='Subtract multiple objects from the first selected one'

+ text='Subtract'

> name='object_transform_mirror_horizontally'

+ tooltip='Mirror object horizontally'

+ text='Mirror Horizontally'

> name='object_transform_mirror_vertically'

+ tooltip='Mirror object vertically'

+ text='Mirror Vertically'

> name='object_transform_reset'

+ tooltip='Reset object transformations'

+ text='Reset Transformations'

> name='object_transform_rotate_180'

+ tooltip='Rotate object 180°'

+ text='Rotate 180°'

> name='object_transform_rotate_90_ccw'

+ tooltip='Rotate object 90° anticlockwise'

+ text='Rotate 90° ACW'

> name='object_transform_rotate_90_cw'

+ tooltip='Rotate object 90° clockwise'

+ text='Rotate 90° CW'

> name='object_ungroup'

+ tooltip='Ungroup'

+ text='Ungroup'

> name='object_unite'

+ tooltip='Create boolean union of multiple objects'

+ text='Unite'

> name='offsetimage'

+ tooltip='Offset Image'

+ text='Offset Image'

> name='offsetlayer'

+ tooltip='Offset Layer'

+ text='Offset Layer'

> name='open_resources_directory'

+ tooltip='Opens a file browser at the location Krita saves resources such as brushes to.'

+ text='Open Resources Folder'

> name='options_configure'

+ tooltip='Configure Krita'

+ text='Configure Krita'

> name='options_configure_toolbars'

+ tooltip='Configure Toolbars'

+ text='Configure Toolbars'

> name='other_filters'

+ tooltip='Other'

+ text='Other'

> name='paintops'

+ tooltip="Painter's Tools"

+ text="Painter's Tools"

> name='paste_as_reference'

+ tooltip='Paste as Reference Image (Ctrl+Shift+R)'

+ text='Paste as Reference Image'

> name='paste_at'

+ tooltip='Paste at cursor (Ctrl+Alt+V)'

+ text='Paste at cursor'

> name='paste_columns_from_clipboard'

+ tooltip='Paste columns from clipboard'

+ text='Paste Columns'

> name='paste_frames'

+ tooltip='Paste frames from clipboard'

+ text='Paste Keyframes'

> name='paste_into'

+ tooltip='Paste into Active Layer'

+ text='Paste into Active Layer'

> name='paste_layer_from_clipboard'

+ tooltip='Paste layer from clipboard'

+ text='Paste layer from clipboard'

> name='paste_layer_style'

+ tooltip='Paste Layer Style into the Current Node'

+ text='Paste Layer Style'

> name='paste_new'

+ tooltip='Paste into New Image (Ctrl+Shift+N)'

+ text='Paste into New Image'

> name='paste_shape_style'

+ tooltip='Paste Shape Style'

+ text='Paste Shape Style'

> name='path-break-at-selection'

+ tooltip=''

+ text=''

> name='path-break-point'

+ tooltip='Break at point'

+ text='Break at point'

> name='path-break-segment'

+ tooltip='Break at segment'

+ text='Break at segment'

> name='path-break-selection'

+ tooltip='Break at selection (Ctrl+B)'

+ text='Break at selection'

> name='pathpoint-corner'

+ tooltip='Corner point'

+ text='Corner point'

> name='pathpoint-curve'

+ tooltip='Make curve point'

+ text='Make curve point'

> name='pathpoint-insert'

+ tooltip='Insert point (Ins)'

+ text='Insert point'

> name='pathpoint-join'

+ tooltip='Join with segment (J)'

+ text='Join with segment'

> name='pathpoint-line'

+ tooltip='Make line point'

+ text='Make line point'

> name='pathpoint-merge'

+ tooltip='Merge points'

+ text='Merge points'

> name='pathpoint-remove'

+ tooltip='Remove point (Backspace)'

+ text='Remove point'

> name='pathpoint-smooth'

+ tooltip='Smooth point'

+ text='Smooth point'

> name='pathpoint-symmetric'

+ tooltip='Symmetric Point'

+ text='Symmetric Point'

> name='pathsegment-curve'

+ tooltip='Segment to Curve (Shift+C)'

+ text='Segment to Curve'

> name='pathsegment-line'

+ tooltip='Segment to Line (F)'

+ text='Segment to Line'

> name='patterns'

+ tooltip='Patterns'

+ text='Patterns'

> name='pin_to_timeline'

+ tooltip='If ticked, layer becomes pinned to the timeline, making it visible even when inactive.'

+ text='Pin to Timeline'

> name='plugin_importer_file'

+ tooltip='Import Python Plugin from File'

+ text='Import Python Plugin from File'

> name='plugin_importer_web'

+ tooltip='Import Python Plugin from Web'

+ text='Import Python Plugin from Web'

> name='preserve_alpha'

+ tooltip='Preserve Alpha'

+ text='Preserve Alpha'

> name='previous_favorite_preset'

+ tooltip='Previous Favourite Preset (.)'

+ text='Previous Favourite Preset'

> name='previous_frame'

+ tooltip='Change time to previous frame'

+ text='Previous Frame'

> name='previous_keyframe'

+ tooltip='Change time to previous keyframe'

+ text='Previous Keyframe'

> name='previous_matching_keyframe'

+ tooltip='Change time to previous keyframe of the same colour'

+ text='Previous Matching Keyframe'

> name='previous_preset'

+ tooltip='Switch to Previous Preset (/)'

+ text='Switch to Previous Preset'

> name='previous_unfiltered_keyframe'

+ tooltip='Change time to previous keyframe that has visible onion skin'

+ text='Previous Unfiltered Keyframe'

> name='python_scripter'

+ tooltip='Scripter'

+ text='Scripter'

> name='quick_ungroup'

+ tooltip='Remove grouping of the layers or remove one layer out of the group (Ctrl+Alt+G)'

+ text='Quick Ungroup'

> name='recorder_export'

+ tooltip='Export Timelapse...'

+ text='Export Timelapse...'

> name='recorder_record_toggle'

+ tooltip='Record Timelapse'

+ text='Record Timelapse'

> name='reload_preset_action'

+ tooltip='Reload Original Preset'

+ text='Reload Original Preset'

> name='remove_columns'

+ tooltip='Remove columns without moving anything around'

+ text='Remove Column'

> name='remove_columns_and_pull'

+ tooltip='Remove columns moving the tail of animation to the left'

+ text='Remove Column and Pull'

> name='remove_frames'

+ tooltip='Remove keyframes without moving anything around'

+ text='Remove Keyframe'

> name='remove_frames_and_pull'

+ tooltip='Remove keyframes moving the tail of animation to the left'

+ text='Remove Frame and Pull'

> name='remove_hold_column'

+ tooltip='Remove a hold column from the frame at the current position'

+ text='Remove Hold Column'

> name='remove_hold_frame'

+ tooltip='Remove a hold frame after every keyframe'

+ text='Remove Hold Frame'

> name='remove_layer'

+ tooltip='Remove Layer (Shift+Del)'

+ text='Remove Layer'

> name='remove_multiple_hold_columns'

+ tooltip='Remove N hold columns from the frame at the current position'

+ text='Remove Multiple Hold Columns'

> name='remove_multiple_hold_frames'

+ tooltip='Remove N hold frames after every keyframe'

+ text='Remove Multiple Hold Frames'

> name='remove_scalar_keyframe'

+ tooltip='Removes the selected scalar keyframe'

+ text='Remove scalar keyframe'

> name='remove_snapshot'

+ tooltip='Remove Selected Snapshot'

+ text='Remove Selected Snapshot'

> name='render_animation'

+ tooltip='Render Animation to GIF, Image Sequence or Video'

+ text='Render Animation'

> name='render_animation_again'

+ tooltip='Render Animation Again'

+ text='Render Animation'

> name='reselect'

+ tooltip='Reselect (Ctrl+Shift+D)'

+ text='Reselect'

> name='reset_canvas_rotation'

+ tooltip='Reset Canvas Rotation'

+ text='Reset Canvas Rotation'

> name='reset_configurations'

+ tooltip='Reset All Settings to Default'

+ text='Reset Settings'

> name='reset_display'

+ tooltip='Reset zoom, rotation, and mirroring to their default states.'

+ text='Reset Display'

> name='reset_fg_bg'

+ tooltip='Set foreground and background colours to black and white (D)'

+ text='Set Foreground and Background Colours to Black and White'

> name='resizeimagetolayer'

+ tooltip='Trim to Current Layer'

+ text='Trim to Current Layer'

> name='resizeimagetoselection'

+ tooltip='Trim to Selection'

+ text='Trim to Selection'

> name='rotateAllLayers'

+ tooltip='Rotate All Layers'

+ text='Rotate All Layers'

> name='rotateAllLayers180'

+ tooltip='Rotate All Layers 180°'

+ text='Rotate All Layers 180°'

> name='rotateAllLayersCCW90'

+ tooltip='Rotate All Layers 90° to the Left'

+ text='Rotate All Layers 90° to the Left'

> name='rotateAllLayersCW90'

+ tooltip='Rotate All Layers 90° to the Right'

+ text='Rotate All Layers 90° to the Right'

> name='rotateImage180'

+ tooltip='Rotate Image 180°'

+ text='Rotate Image 180°'

> name='rotateImageCCW90'

+ tooltip='Rotate Image 90° to the Left'

+ text='Rotate Image 90° to the Left'

> name='rotateImageCW90'

+ tooltip='Rotate Image 90° to the Right'

+ text='Rotate Image 90° to the Right'

> name='rotateLayer180'

+ tooltip='Rotate Layer 180°'

+ text='Rotate Layer 180°'

> name='rotateLayerCCW90'

+ tooltip='Rotate Layer 90° to the Left'

+ text='Rotate Layer 90° to the Left'

> name='rotateLayerCW90'

+ tooltip='Rotate Layer 90° to the Right'

+ text='Rotate Layer 90° to the Right'

> name='rotate_brush_tip_clockwise'

+ tooltip='Rotate brush tip clockwise'

+ text='Rotate brush tip clockwise'

> name='rotate_brush_tip_clockwise_precise'

+ tooltip='Rotate brush tip clockwise (precise)'

+ text='Rotate brush tip clockwise (precise)'

> name='rotate_brush_tip_counter_clockwise'

+ tooltip='Rotate brush tip anticlockwise'

+ text='Rotate brush tip anticlockwise'

> name='rotate_brush_tip_counter_clockwise_precise'

+ tooltip='Rotate brush tip anticlockwise (precise)'

+ text='Rotate brush tip anticlockwise (precise)'

> name='rotate_canvas_left'

+ tooltip='Rotate Canvas Left (Ctrl+[)'

+ text='Rotate Canvas Left'

> name='rotate_canvas_right'

+ tooltip='Rotate Canvas Right (Ctrl+])'

+ text='Rotate Canvas Right'

> name='rotateimage'

+ tooltip='Rotate Image'

+ text='Rotate Image'

> name='rotatelayer'

+ tooltip='Rotate Layer'

+ text='Rotate Layer'

> name='ruler_pixel_multiple2'

+ tooltip='Use multiple of 2 for pixel scale'

+ text='Use multiple of 2 for pixel scale'

> name='rulers_track_mouse'

+ tooltip='Rulers Track Pointer'

+ text='Rulers Track Pointer'

> name='sample_screen_color'

+ tooltip='Sample a colour from the screen'

+ text='Sample Screen Colour'

> name='sample_screen_color_real_canvas'

+ tooltip='Sample a colour from the screen while sampling a real colour from the canvas if the cursor is over it'

+ text='Sample Screen Colour (Sample Real Canvas)'

> name='save_groups_as_images'

+ tooltip='Save Group Layers'

+ text='Save Group Layers'

> name='save_incremental_backup'

+ tooltip='Save Incremental Backup (F4)'

+ text='Save Incremental Backup'

> name='save_incremental_version'

+ tooltip='Save Incremental Version (Ctrl+Alt+S)'

+ text='Save Incremental Version'

> name='save_node_as_image'

+ tooltip='Save Layer/Mask'

+ text='Save Layer/Mask'

> name='save_vector_node_to_svg'

+ tooltip='Save Vector Layer as SVG'

+ text='Save Vector Layer as SVG'

> name='scaleAllLayers'

+ tooltip='Scale All Layers to new Size'

+ text='Scale All Layers to new Size'

> name='select_all'

+ tooltip='Select All (Ctrl+A)'

+ text='Select All'

> name='select_all_layers'

+ tooltip='Select all layers'

+ text='Select all layers'

> name='select_invisible_layers'

+ tooltip='Select all invisible layers'

+ text='Select all invisible layers'

> name='select_locked_layers'

+ tooltip='Select all locked layers'

+ text='Select all locked layers'

> name='select_unlocked_layers'

+ tooltip='Select all unlocked layers'

+ text='Select all unlocked layers'

> name='select_visible_layers'

+ tooltip='Select all visible layers'

+ text='Select all visible layers'

> name='selection_tool_mode_add'

+ tooltip='Selection Mode: Add'

+ text='Selection Mode: Add'

> name='selection_tool_mode_intersect'

+ tooltip='Selection Mode: Intersect'

+ text='Selection Mode: Intersect'

> name='selection_tool_mode_replace'

+ tooltip='Selection Mode: Replace'

+ text='Selection Mode: Replace'

> name='selection_tool_mode_subtract'

+ tooltip='Selection Mode: Subtract'

+ text='Selection Mode: Subtract'

> name='selectionscale'

+ tooltip='Scale'

+ text='Scale'

> name='selectopaque'

+ tooltip='Select Opaque'

+ text='Select Opaque'

> name='selectopaque_add'

+ tooltip='Select Opaque (Add)'

+ text='Select Opaque (Add)'

> name='selectopaque_intersect'

+ tooltip='Select Opaque (Intersect)'

+ text='Select Opaque (Intersect)'

> name='selectopaque_subtract'

+ tooltip='Select Opaque (Subtract)'

+ text='Select Opaque (Subtract)'

> name='separate'

+ tooltip='Separate Image'

+ text='Separate Image'

> name='set-copy-from'

+ tooltip='Set the source for the selected clone layer(s).'

+ text='Set Copy From'

> name='set_end_time'

+ tooltip='Set End Time'

+ text='Set End Time'

> name='set_no_brush_smoothing'

+ tooltip='Brush Smoothing: Disabled'

+ text='Brush Smoothing: Disabled'

> name='set_simple_brush_smoothing'

+ tooltip='Brush Smoothing: Basic'

+ text='Brush Smoothing: Basic'

> name='set_stabilizer_brush_smoothing'

+ tooltip='Brush Smoothing: Stabiliser'

+ text='Brush Smoothing: Stabiliser'

> name='set_start_time'

+ tooltip='Set Start Time'

+ text='Set Start Time'

> name='set_weighted_brush_smoothing'

+ tooltip='Brush Smoothing: Weighted'

+ text='Brush Smoothing: Weighted'

> name='settings_active_author'

+ tooltip='Active Author Profile'

+ text='Active Author Profile'

> name='settings_dockers_menu'

+ tooltip='Dockers'

+ text='Dockers'

> name='shearAllLayers'

+ tooltip='Shear All Layers'

+ text='Shear All Layers'

> name='shearimage'

+ tooltip='Shear Image'

+ text='Shear Image'

> name='shearlayer'

+ tooltip='Shear Layer'

+ text='Shear Layer'

> name='shift_brush_color_clockwise'

+ tooltip='Shift brush colour hue clockwise'

+ text='Shift brush colour hue clockwise'

> name='shift_brush_color_counter_clockwise'

+ tooltip='Shift brush colour hue counter-clockwise'

+ text='Shift brush colour hue counter-clockwise'

> name='show-global-selection-mask'

+ tooltip='Shows global selection as a usual selection mask in <interface>Layers</interface> docker'

+ text='Show Global Selection Mask'

> name='showStatusBar'

+ tooltip='Show or hide the status bar'

+ text='Show Status Bar'

> name='show_brush_editor'

+ tooltip='Show Brush Editor (F5)'

+ text='Show Brush Editor'

> name='show_brush_presets'

+ tooltip='Show Brush Presets (F6)'

+ text='Show Brush Presets'

> name='show_snap_options_popup'

+ tooltip='Show Snap Options Popup (Shift+S)'

+ text='Show Snap Options Popup'

> name='show_wg_color_history'

+ tooltip='Show colour history'

+ text='Show colour history'

> name='show_wg_color_selector'

+ tooltip='Show colour selector (Shift+O)'

+ text='Show colour selector'

> name='show_wg_mypaint_selector'

+ tooltip='Show MyPaint selector'

+ text='Show MyPaint selector'

> name='show_wg_shade_selector'

+ tooltip='Show shade selector'

+ text='Show shade selector'

> name='shrinkselection'

+ tooltip='Shrink Selection'

+ text='Shrink Selection'

> name='smoothselection'

+ tooltip='Smooth'

+ text='Smooth'

> name='softProof'

+ tooltip='Turns on Soft Proofing (Ctrl+Y)'

+ text='Turns on Soft Proofing'

> name='split_alpha_into_mask'

+ tooltip='Alpha into Mask'

+ text='Alpha into Mask'

> name='split_alpha_save_merged'

+ tooltip='Save Merged'

+ text='Save Merged'

> name='split_alpha_write'

+ tooltip='Write as Alpha'

+ text='Write as Alpha'

> name='stop_playback'

+ tooltip='Stop animation'

+ text='Stop animation'

> name='stroke_selection'

+ tooltip='Stroke selection'

+ text='Stroke selection'

> name='stroke_shapes'

+ tooltip='Stroke selected shapes'

+ text='Stroke selected shapes'

> name='style_menu'

+ tooltip='Styles'

+ text='Styles'

> name='switchToPreviouslyActiveNode'

+ tooltip='Activate previously selected layer (;)'

+ text='Activate previously selected layer'

> name='switch_application_language'

+ tooltip='Switch Application Language'

+ text='Switch Application Language'

> name='switchto_snapshot'

+ tooltip='Switch to selected snapshot'

+ text='Switch to Selected Snapshot'

> name='sysinfo'

+ tooltip='Show system information for bug reports.'

+ text='Show system information for bug reports.'

> name='tablet_debugger'

+ tooltip='Toggle Tablet Debugger (Ctrl+Shift+T)'

+ text='Toggle Tablet Debugger'

> name='tangents_sharp'

+ tooltip='Sharp interpolation tangents.'

+ text='Sharp interpolation tangents.'

> name='tangents_smooth'

+ tooltip='Smooth interpolation tangents.'

+ text='Smooth interpolation tangents.'

> name='ten_brushes'

+ tooltip='Assign ten brush presets to ten shortcuts.'

+ text='Ten Brushes'

> name='ten_scripts'

+ tooltip='Assign ten scripts to ten shortcuts.'

+ text='Ten Scripts'

> name='theme_menu'

+ tooltip='Themes'

+ text='Themes'

> name='toggle-selection-overlay-mode'

+ tooltip='Toggle Selection Display Mode'

+ text='Toggle Selection Display Mode'

> name='toggle_assistant'

+ tooltip='Toggle Snap to Assistants (Ctrl+Shift+L)'

+ text='Toggle Snap To Assistants'

> name='toggle_brush_outline'

+ tooltip='Disable the brush outline, or enable the previously used brush outline shape if already disabled'

+ text='Toggle Brush Outline'

> name='toggle_display_selection'

+ tooltip='Display Selection (Ctrl+H)'

+ text='Display Selection'

> name='toggle_fg_bg'

+ tooltip='Swap foreground and background colours (X)'

+ text='Swap Foreground and Background Colours'

> name='toggle_layer_alpha_lock'

+ tooltip='Toggle layer alpha'

+ text='Toggle layer alpha'

> name='toggle_layer_inherit_alpha'

+ tooltip='Toggle layer alpha inheritance'

+ text='Toggle layer alpha inheritance'

> name='toggle_layer_lock'

+ tooltip='Toggle layer lock'

+ text='Toggle layer lock'

> name='toggle_layer_soloing'

+ tooltip='Toggle layer soloing, temporarily disabling visibility of all non-child layers.'

+ text='Toggle layer soloing'

> name='toggle_layer_visibility'

+ tooltip='Toggle layer visibility'

+ text='Toggle layer visibility'

> name='toggle_onion_skin'

+ tooltip='Toggle onion skin'

+ text='Toggle onion skin'

> name='toggle_playback'

+ tooltip='Play / pause animation'

+ text='Play / pause animation'

> name='toggle_zoom_to_fit'

+ tooltip='Toggle Fit to View'

+ text='Toggle Fit to View'

> name='trim_to_image'

+ tooltip='Trim to Image Size'

+ text='Trim to Image Size'

> name='undo_polygon_selection'

+ tooltip='Undo Polygon Selection Points (Shift+Z)'

+ text='Undo Polygon Selection Points'

> name='unifylayerscolorspace'

+ tooltip='Convert all the layers into the image colour space (if they happen to have a different colour space)'

+ text='Unify Layers Colour Space'

> name='update_playback_range'

+ tooltip='Update Playback Range'

+ text='Update Playback Range'

> name='view_detached_canvas'

+ tooltip='Show the canvas on a separate window'

+ text='Detach Canvas'

> name='view_grid'

+ tooltip="Show Grid (Ctrl+Shift+')"

+ text='Show Grid'

> name='view_lock_guides'

+ tooltip='Lock or unlock guides'

+ text='Lock Guides'

> name='view_newwindow'

+ tooltip='New Window'

+ text='New Window'

> name='view_pixel_grid'

+ tooltip='Show Pixel Grid'

+ text='Show Pixel Grid'

> name='view_print_size'

+ tooltip='Map the canvas display to print size, based on the image resolution.'

+ text='View Print Size'

> name='view_ruler'

+ tooltip='Show Rulers'

+ text='Show Rulers'

> name='view_show_canvas_only'

+ tooltip='Show just the canvas or the whole window (Tab)'

+ text='Show Canvas Only'

> name='view_show_guides'

+ tooltip='Show or hide guides'

+ text='Show Guides'

> name='view_snap_bounding_box'

+ tooltip='Snap Bounding Box'

+ text='Snap Bounding Box'

> name='view_snap_extension'

+ tooltip='Snap Extension'

+ text='Snap Extension'

> name='view_snap_image_bounds'

+ tooltip='Snap Image Bounds'

+ text='Snap Image Bounds'

> name='view_snap_image_center'

+ tooltip='Snap Image Centre'

+ text='Snap Image Centre'

> name='view_snap_intersection'

+ tooltip='Snap Intersection'

+ text='Snap Intersection'

> name='view_snap_node'

+ tooltip='Snap Node'

+ text='Snap Node'

> name='view_snap_orthogonal'

+ tooltip='Snap Orthogonal'

+ text='Snap Orthogonal'

> name='view_snap_to_grid'

+ tooltip='Snap To Grid (Ctrl+Shift+;)'

+ text='Snap To Grid'

> name='view_snap_to_guides'

+ tooltip='Snap cursor to guides position'

+ text='Snap to Guides'

> name='view_snap_to_pixel'

+ tooltip='Snap Pixel'

+ text='Snap Pixel'

> name='view_toggle_assistant_previews'

+ tooltip='Show Assistant Previews (Ctrl+Alt+Num+0)'

+ text='Show Assistant Previews'

> name='view_toggle_painting_assistants'

+ tooltip='Show Painting Assistants'

+ text='Show Painting Assistants'

> name='view_toggle_reference_images'

+ tooltip='Show Reference Images'

+ text='Show Reference Images'

> name='view_toggledockers'

+ tooltip='Show Dockers'

+ text='Show Dockers'

> name='view_toggledockertitlebars'

+ tooltip='Show Docker Titlebars'

+ text='Show Docker Titlebars'

> name='view_zoom_in'

+ tooltip='Zoom In (Ctrl+=)'

+ text='Zoom In'

> name='view_zoom_out'

+ tooltip='Zoom Out (Ctrl+-)'

+ text='Zoom Out'

> name='vmirror_action'

+ tooltip='Vertical Mirror Tool'

+ text='Vertical Mirror Tool'

> name='waveletdecompose'

+ tooltip='Wavelet Decompose'

+ text='Wavelet Decompose'

> name='wgcs_darken_color'

+ tooltip='Decreases value, lightness, intensity or luma of the selected colour, depending on selected colour model'

+ text='Make colour darker'

> name='wgcs_decrease_saturation'

+ tooltip='Decrease saturation of the selected colour'

+ text='Decrease colour saturation'

> name='wgcs_increase_saturation'

+ tooltip='Increase saturation of the selected colour'

+ text='Increase colour saturation'

> name='wgcs_lighten_color'

+ tooltip='Increase value, lightness, intensity or luma of the selected colour, depending on selected colour model'

+ text='Make colour lighter'

> name='wgcs_shift_hue_clockwise'

+ tooltip='Shift hue of the selected colour clockwise'

+ text='Shift hue clockwise'

> name='wgcs_shift_hue_counterclockwise'

+ tooltip='Shift hue of the selected colour counter-clockwise'

+ text='Shift hue counter-clockwise'

> name='window'

+ tooltip='Window'

+ text='Window'

> name='windows_cascade'

+ tooltip='Cascade'

+ text='Cascade'

> name='windows_next'

+ tooltip='Next'

+ text='Next'

> name='windows_previous'

+ tooltip='Previous'

+ text='Previous'

> name='windows_tile'

+ tooltip='Tile'

+ text='Tile'

> name='workspaces'

+ tooltip='Workspaces'

+ text='Workspaces'

> name='wrap_around_h_axis'

+ tooltip='Wrap Around Horizontally'

+ text='Wrap Around Horizontally'

> name='wrap_around_hv_axis'

+ tooltip='Wrap Around Both Directions'

+ text='Wrap Around Both Directions'

> name='wrap_around_mode'

+ tooltip='Wrap Around Mode (Shift+W)'

+ text='Wrap Around Mode'

> name='wrap_around_v_axis'

+ tooltip='Wrap Around Vertically'

+ text='Wrap Around Vertically'

> name='zoom_to_100pct'

+ tooltip='Zoom to 100% (Ctrl+0)'

+ text='Zoom to 100%'

> name='zoom_to_fit'

+ tooltip='Fit Canvas to View'

+ text='Fit to View'

> name='zoom_to_fit_curve'

+ tooltip='Zoom view to fit curve.'

+ text='Zoom view to fit curve.'

> name='zoom_to_fit_height'

+ tooltip='Fit Canvas to View Height'

+ text='Fit to View Height'

> name='zoom_to_fit_range'

+ tooltip='Zoom view to fit channel range.'

+ text='Zoom view to fit channel range.'

> name='zoom_to_fit_width'

+ tooltip='Fit Canvas to View Width'

+ text='Fit to View Width'
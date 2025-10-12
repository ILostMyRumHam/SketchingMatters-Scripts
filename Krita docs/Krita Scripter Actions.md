```python
# Run this in the Krita scripter tool for a list of all available PyQT actions
actions_list = Krita.actions()

for i in actions_list:
  name = i.objectName()
  tooltip = i.toolTip()
  print(f'{name=}\n {tooltip=}')
```
#  PyQt Actions listed

  
>save_incremental_version

+ Save Incremental Version (Ctrl+Alt+S)

>save_incremental_backup

+ Save Incremental Backup (F4)

>tablet_debugger

+ Toggle Tablet Debugger (Ctrl+Shift+T)

>create_template

+ Create Template From Image

>create_copy

+ Create Copy From Current Image

>open_resources_directory

+ Opens a file browser at the location Krita saves resources such as brushes to.

>rotate_canvas_right

+ Rotate Canvas Right (Ctrl+])

>rotate_canvas_left

+ Rotate Canvas Left (Ctrl+[)

>reset_canvas_rotation

+ Reset Canvas Rotation

>wrap_around_mode

+ Wrap Around Mode (Shift+W)

>wrap_around_hv_axis

+ Wrap Around Both Directions

>wrap_around_h_axis

+ Wrap Around Horizontally

>wrap_around_v_axis

+ Wrap Around Vertically

>level_of_detail_mode

+ Instant Preview Mode (Shift+L)

>softProof

+ Turns on Soft Proofing (Ctrl+Y)

>gamutCheck

+ Turns on warnings for colours out of proofed gamut, needs soft proofing to be turned on. (Ctrl+Shift+Y)

>showStatusBar

+ Show or hide the status bar

>view_show_canvas_only

+ Show just the canvas or the whole window (Tab)

>ruler_pixel_multiple2

+ Use multiple of 2 for pixel scale

>view_ruler

+ Show Rulers

>rulers_track_mouse

+ Rulers Track Pointer

>zoom_to_100pct

+ Zoom to 100% (Ctrl+0)

>view_zoom_in

+ Zoom In (Ctrl+=)

>view_zoom_out

+ Zoom Out (Ctrl+-)

>zoom_to_fit

+ Fit Canvas to View

>zoom_to_fit_width

+ Fit Canvas to View Width

>zoom_to_fit_height

+ Fit Canvas to View Height

>toggle_zoom_to_fit

+ Toggle Fit to View

>reset_display

+ Reset zoom, rotation, and mirroring to their default states.

>view_print_size

+ Map the canvas display to print size, based on the image resolution.

>settings_active_author

+ Active Author Profile

>view_pixel_grid

+ Show Pixel Grid

>toggle_fg_bg

+ Swap foreground and background colours (X)

>reset_fg_bg

+ Set foreground and background colours to black and white (D)

>toggle_brush_outline

+ Disable the brush outline, or enable the previously used brush outline shape if already disabled

>filter_apply_again

+ Apply Filter Again (Ctrl+F)

>filter_apply_reprompt

+ Reapply Last Used Filter with Prompt for Configuration

>adjust_filters

+ Adjust

>krita_filter_asc-cdl

+ Slope, Offset, Power Filter

>krita_filter_autocontrast

+ Auto Contrast

>blur_filters

+ Blur

>krita_filter_blur

+ Blur

>krita_filter_burn

+ Burn

>krita_filter_colorbalance

+ Colour Balance (Ctrl+B)

>color_filters

+ Colours

>krita_filter_colortoalpha

+ Colour to Alpha

>krita_filter_colortransfer

+ Colour Transfer

>krita_filter_crosschannel

+ Cross-channel adjustment Filter

>krita_filter_desaturate

+ Desaturate (Ctrl+Shift+U)

>krita_filter_dodge

+ Dodge

>edge_filters

+ Edge Detection

>krita_filter_edge detection

+ Edge Detection

>emboss_filters

+ Emboss

>krita_filter_emboss

+ Emboss with Variable Depth

>krita_filter_emboss all directions

+ Emboss in All Directions

>krita_filter_emboss horizontal and vertical

+ Emboss Horizontal & Vertical

>krita_filter_emboss horizontal only

+ Emboss Horizontal Only

>krita_filter_emboss laplascian

+ Emboss (Laplacian)

>krita_filter_emboss vertical only

+ Emboss Vertical Only

>krita_filter_gaussian blur

+ Gaussian Blur

>krita_filter_gaussianhighpass

+ Gaussian High Pass Filter

>enhance_filters

+ Enhance

>krita_filter_gaussiannoisereducer

+ Gaussian Noise Reduction

>map_filters

+ Map

>krita_filter_gradientmap

+ Gradient Map Filter

>artistic_filters

+ Artistic

>krita_filter_halftone

+ Halftone Filter

>krita_filter_height to normal

+ Height to Normal Map Filter

>krita_filter_hsvadjustment

+ HSV Adjustment (Ctrl+U)

>krita_filter_indexcolors

+ Index Colours

>krita_filter_invert

+ Invert (Ctrl+I)

>krita_filter_lens blur

+ Lens Blur

>krita_filter_levels

+ Levels (Ctrl+L)

>krita_filter_maximize

+ Maximise Channel

>krita_filter_mean removal

+ Mean Removal

>krita_filter_minimize

+ Minimise Channel

>krita_filter_motion blur

+ Motion Blur

>other_filters

+ Other

>krita_filter_noise

+ Random Noise

>krita_filter_normalize

+ Normalise Filter

>krita_filter_oilpaint

+ Oilpaint

>krita_filter_palettize

+ Palettise Filter

>krita_filter_perchannel

+ Colour Adjustment curves (Ctrl+M)

>krita_filter_phongbumpmap

+ Phong Bumpmap

>krita_filter_pixelize

+ Pixelise

>krita_filter_posterize

+ Posterise

>krita_filter_raindrops

+ Raindrops

>krita_filter_randompick

+ Random Pick

>krita_filter_resettransparent

+ Reset Transparent

>krita_filter_roundcorners

+ Round Corners

>krita_filter_sharpen

+ Sharpen

>krita_filter_smalltiles

+ Small Tiles

>krita_filter_threshold

+ Threshold Filter

>krita_filter_unsharp

+ Unsharp Mask

>krita_filter_wave

+ Wave

>krita_filter_waveletnoisereducer

+ Wavelet Noise Reducer

>edit_cut

+ Cut selection to clipboard (Ctrl+X)

>edit_copy

+ Copy selection to clipboard (Ctrl+C)

>edit_paste

+ Paste clipboard content (Ctrl+V)

>copy_sharp

+ Copy (sharp)

>cut_sharp

+ Cut (sharp)

>paste_new

+ Paste into New Image (Ctrl+Shift+N)

>paste_at

+ Paste at cursor (Ctrl+Alt+V)

>paste_into

+ Paste into Active Layer

>paste_as_reference

+ Paste as Reference Image (Ctrl+Shift+R)

>paste_shape_style

+ Paste Shape Style

>copy_merged

+ Copy merged (Ctrl+Shift+C)

>select_all

+ Select All (Ctrl+A)

>deselect

+ Deselect (Ctrl+D)

>clear

+ Clear (Del)

>reselect

+ Reselect (Ctrl+Shift+D)

>invert_selection

+ Invert current selection (Ctrl+Shift+I)

>copy_selection_to_new_layer

+ Copy Selection to New Layer (Ctrl+Alt+J)

>cut_selection_to_new_layer

+ Cut Selection to New Layer (Ctrl+Shift+J)

>fill_selection_foreground_color

+ Fill with Foreground Colour (Shift+Backspace)

>fill_selection_background_color

+ Fill with Background Colour (Backspace)

>fill_selection_pattern

+ Fill with Pattern

>fill_selection_foreground_color_opacity

+ Fill with Foreground Colour (Opacity) (Ctrl+Shift+Backspace)

>fill_selection_background_color_opacity

+ Fill with Background Colour (Opacity) (Ctrl+Backspace)

>fill_selection_pattern_opacity

+ Fill with Pattern (Opacity)

>stroke_shapes

+ Stroke selected shapes

>toggle_display_selection

+ Display Selection (Ctrl+H)

>resizeimagetoselection

+ Trim to Selection

>edit_selection

+ Edit Selection

>convert_to_vector_selection

+ Convert to Vector Selection

>convert_to_raster_selection

+ Convert to Raster Selection

>convert_shapes_to_vector_selection

+ Convert Shapes to Vector Selection

>convert_selection_to_shape

+ Convert to Shape

>toggle-selection-overlay-mode

+ Toggle Selection Display Mode

>stroke_selection

+ Stroke selection

>view_show_guides

+ Show or hide guides

>view_lock_guides

+ Lock or unlock guides

>view_snap_to_guides

+ Snap cursor to guides position

>show_snap_options_popup

+ Show Snap Options Popup (Shift+S)

>view_snap_orthogonal

+ Snap Orthogonal

>view_snap_node

+ Snap Node

>view_snap_extension

+ Snap Extension

>view_snap_intersection

+ Snap Intersection

>view_snap_bounding_box

+ Snap Bounding Box

>view_snap_image_bounds

+ Snap Image Bounds

>view_snap_image_center

+ Snap Image Centre

>view_snap_to_pixel

+ Snap Pixel

>flatten_image

+ Flatten image (Ctrl+Shift+E)

>merge_layer

+ Merge with Layer Below (Ctrl+E)

>flatten_layer

+ Flatten Layer

>save_groups_as_images

+ Save Group Layers

>convert_group_to_animated

+ Convert child layers into animation frames

>resizeimagetolayer

+ Trim to Current Layer

>trim_to_image

+ Trim to Image Size

>layer_style

+ Layer Style

>copy_layer_style

+ Copy Layer Style from the Current Node

>paste_layer_style

+ Paste Layer Style into the Current Node

>mirrorNodeX

+ Mirror Layer Horizontally

>mirrorNodeY

+ Mirror Layer Vertically

>mirrorAllNodesX

+ Mirror All Layers Horizontally

>mirrorAllNodesY

+ Mirror All Layers Vertically

>activateNextLayer

+ Activate next layer (PgUp)

>activateNextSiblingLayer

+ Activate next sibling layer

>activatePreviousLayer

+ Activate previous layer (PgDown)

>activatePreviousSiblingLayer

+ Activate previous sibling layer

>switchToPreviouslyActiveNode

+ Activate previously selected layer (;)

>save_node_as_image

+ Save Layer/Mask

>save_vector_node_to_svg

+ Save Vector Layer as SVG

>duplicatelayer

+ Duplicate Layer or Mask (Ctrl+J)

>copy_layer_clipboard

+ Copy layer to clipboard

>cut_layer_clipboard

+ Cut layer to clipboard

>paste_layer_from_clipboard

+ Paste layer from clipboard

>create_quick_group

+ Create a group layer containing selected layers (Ctrl+G)

>create_quick_clipping_group

+ Group selected layers and add a layer with clipped alpha channel (Ctrl+Shift+G)

>quick_ungroup

+ Remove grouping of the layers or remove one layer out of the group (Ctrl+Alt+G)

>select_all_layers

+ Select all layers

>select_visible_layers

+ Select all visible layers

>select_locked_layers

+ Select all locked layers

>select_invisible_layers

+ Select all invisible layers

>select_unlocked_layers

+ Select all unlocked layers

>new_from_visible

+ New layer from visible

>pin_to_timeline

+ If ticked, layer becomes pinned to the timeline, making it visible even when inactive.

>add_new_paint_layer

+ Add a new Paint Layer (Ins)

>add_new_group_layer

+ Add a new Group Layer

>add_new_clone_layer

+ Add a new Clone Layer

>add_new_shape_layer

+ Add a new Vector Layer (Shift+Ins)

>add_new_adjustment_layer

+ Add a new Filter Layer

>add_new_fill_layer

+ Add a new Fill Layer

>add_new_file_layer

+ Add a new File Layer

>add_new_transparency_mask

+ Add a new Transparency Mask

>add_new_filter_mask

+ Add a new Filter Mask

>add_new_colorize_mask

+ Add a new Colourise Mask

>add_new_transform_mask

+ Add a new Transform Mask

>add_new_selection_mask

+ Add a new Local Selection

>convert_to_paint_layer

+ to Paint Layer

>convert_to_selection_mask

+ to Selection Mask

>convert_to_filter_mask

+ to Filter Mask

>convert_to_transparency_mask

+ to Transparency Mask

>convert_to_animated

+ Convert layer into animation frames

>convert_to_file_layer

+ Saves out the layers into a new image and then references that image.

>isolate_active_layer

+ Isolate Active Layer

>isolate_active_group

+ Isolate Active Group

>toggle_layer_visibility

+ Toggle layer visibility

>toggle_layer_lock

+ Toggle layer lock

>toggle_layer_inherit_alpha

+ Toggle layer alpha inheritance

>toggle_layer_alpha_lock

+ Toggle layer alpha

>split_alpha_into_mask

+ Alpha into Mask

>split_alpha_write

+ Write as Alpha

>split_alpha_save_merged

+ Save Merged

>import_layer_from_file

+ Import Layer

>image_properties

+ Properties

>import_layer_as_paint_layer

+ as Paint Layer

>import_layer_as_transparency_mask

+ as Transparency Mask

>import_layer_as_filter_mask

+ as Filter Mask

>import_layer_as_selection_mask

+ as Selection Mask

>image_color

+ Change the background colour of the image

>view_grid

+ Show Grid (Ctrl+Shift+')

>view_snap_to_grid

+ Snap To Grid (Ctrl+Shift+;)

>view_toggle_painting_assistants

+ Show Painting Assistants

>view_toggle_assistant_previews

+ Show Assistant Previews (Ctrl+Alt+Num+0)

>view_toggle_reference_images

+ Show Reference Images

>make_brush_color_lighter

+ Make brush colour lighter (L)

>make_brush_color_darker

+ Make brush colour darker (K)

>make_brush_color_saturated

+ Make brush colour more saturated

>make_brush_color_desaturated

+ Make brush colour more desaturated

>shift_brush_color_clockwise

+ Shift brush colour hue clockwise

>shift_brush_color_counter_clockwise

+ Shift brush colour hue counter-clockwise

>make_brush_color_redder

+ Make brush colour more red

>make_brush_color_greener

+ Make brush colour more green

>make_brush_color_bluer

+ Make brush colour more blue

>make_brush_color_yellower

+ Make brush colour more yellow

>increase_opacity

+ Increase brush Opacity (Shift+D)

>decrease_opacity

+ Decrease brush Opacity (Shift+E)

>increase_flow

+ Increase brush Flow

>decrease_flow

+ Decrease brush Flow

>increase_fade

+ Increase brush Fade

>decrease_fade

+ Decrease brush Fade

>increase_scatter

+ Increase brush Scatter strength

>decrease_scatter

+ Decrease brush Scatter strength

>mirror_canvas

+ Mirror View (M)

>mirror_canvas_around_cursor

+ Mirror View Around Cursor (Alt+M)

>mirror_canvas_around_canvas

+ Mirror View Around Canvas

>patterns

+ Patterns

>gradients

+ Gradients

>dual

+ Colour

>erase_action

+ Set eraser mode (E)

>eraser_preset_action

+ Toggle eraser preset

>reload_preset_action

+ Reload Original Preset

>preserve_alpha

+ Preserve Alpha

>mirrorX-hideDecorations

+ Hide Mirror X Line

>mirrorX-lock

+ Lock X Line

>mirrorX-moveToCenter

+ Move to Canvas Centre X

>mirrorY-hideDecorations

+ Hide Mirror Y Line

>mirrorY-lock

+ Lock Y Line

>mirrorY-moveToCenter

+ Move to Canvas Centre Y

>hmirror_action

+ Horizontal Mirror Tool

>vmirror_action

+ Vertical Mirror Tool

>Next Blending Mode

+ Next Blending Mode (Alt+Shift++)

>Previous Blending Mode

+ Previous Blending Mode (Alt+Shift+-)

>Select Normal Blending Mode

+ Select Normal Blending Mode (Alt+Shift+N)

>Select Dissolve Blending Mode

+ Select Dissolve Blending Mode (Alt+Shift+I)

>Select Behind Blending Mode

+ Select Behind Blending Mode (Alt+Shift+Q)

>Select Clear Blending Mode

+ Select Clear Blending Mode (Alt+Shift+R)

>Select Darken Blending Mode

+ Select Darken Blending Mode (Alt+Shift+K)

>Select Multiply Blending Mode

+ Select Multiply Blending Mode (Alt+Shift+M)

>Select Color Burn Blending Mode

+ Select Colour Burn Blending Mode (Alt+Shift+B)

>Select Linear Burn Blending Mode

+ Select Linear Burn Blending Mode (Alt+Shift+A)

>Select Lighten Blending Mode

+ Select Lighten Blending Mode (Alt+Shift+G)

>Select Screen Blending Mode

+ Select Screen Blending Mode (Alt+Shift+S)

>Select Color Dodge Blending Mode

+ Select Colour Dodge Blending Mode (Alt+Shift+D)

>Select Linear Dodge Blending Mode

+ Select Linear Dodge Blending Mode (Alt+Shift+W)

>Select Overlay Blending Mode

+ Select Overlay Blending Mode (Alt+Shift+O)

>Select Hard Overlay Blending Mode

+ Select Hard Overlay Blending Mode (Alt+Shift+P)

>Select Soft Light Blending Mode

+ Select Soft Light Blending Mode (Alt+Shift+F)

>Select Hard Light Blending Mode

+ Select Hard Light Blending Mode (Alt+Shift+H)

>Select Vivid Light Blending Mode

+ Select Vivid Light Blending Mode (Alt+Shift+V)

>Select Linear Light Blending Mode

+ Select Linear Light Blending Mode (Alt+Shift+J)

>Select Pin Light Blending Mode

+ Select Pin Light Blending Mode (Alt+Shift+Z)

>Select Hard Mix Blending Mode

+ Select Hard Mix Blending Mode (Alt+Shift+L)

>Select Difference Blending Mode

+ Select Difference Blending Mode (Alt+Shift+E)

>Select Exclusion Blending Mode

+ Select Exclusion Blending Mode (Alt+Shift+X)

>Select Hue Blending Mode

+ Select Hue Blending Mode (Alt+Shift+U)

>Select Saturation Blending Mode

+ Select Saturation Blending Mode (Alt+Shift+T)

>Select Color Blending Mode

+ Select Colour Blending Mode (Alt+Shift+C)

>Select Luminosity Blending Mode

+ Select Luminosity Blending Mode (Alt+Shift+Y)

>composite_actions

+ Brush composite

>brushslider1

+ Brush option slider 1

>brushslider2

+ Brush option slider 2

>brushslider3

+ Brush option slider 3

>brushslider4

+ Brush option slider 4

>next_favorite_preset

+ Next Favourite Preset (,)

>previous_favorite_preset

+ Previous Favourite Preset (.)

>previous_preset

+ Switch to Previous Preset (/)

>show_brush_presets

+ Show Brush Presets (F6)

>mirror_actions

+ Mirror

>workspaces

+ Workspaces

>show_brush_editor

+ Show Brush Editor (F5)

>disable_pressure

+ Use Pen Pressure

>paintops

+ Painter's Tools

>chooseForegroundColor

+ Choose Foreground Colour

>chooseBackgroundColor

+ Choose Background Colour

>imagesize

+ Scale Image To New Size (Ctrl+Alt+I)

>canvassize

+ Resize Canvas (Ctrl+Alt+C)

>layersize

+ Scale Layer to new Size

>scaleAllLayers

+ Scale All Layers to new Size

>selectionscale

+ Scale

>buginfo

+ Show Krita log for bug reports.

>sysinfo

+ Show system information for bug reports.

>crashlog

+ Show crash log for bug reports.

>clones_array

+ Clones Array

>colorrange

+ Select from Colour Range

>selectopaque

+ Select Opaque

>selectopaque_add

+ Select Opaque (Add)

>selectopaque_subtract

+ Select Opaque (Subtract)

>selectopaque_intersect

+ Select Opaque (Intersect)

>imagecolorspaceconversion

+ Convert Image Colour Space

>layercolorspaceconversion

+ Convert Layer Colour Space

>unifylayerscolorspace

+ Convert all the layers into the image colour space (if they happen to have a different colour space)

>dbexplorer

+ Resources Cache Database

>imagesplit

+ Image Split

>LayerGroupSwitcher/previous

+ Move into previous group

>LayerGroupSwitcher/next

+ Move into next group

>layersplit

+ Split Layer

>EditLayerMetaData

+ Edit metadata

>growselection

+ Grow Selection

>shrinkselection

+ Shrink Selection

>borderselection

+ Border Selection

>featherselection

+ Feather Selection (Shift+F6)

>smoothselection

+ Smooth

>offsetimage

+ Offset Image

>offsetlayer

+ Offset Layer

>QMic

+ Start G'Mic-Qt

>QMicAgain

+ Apply the last G'Mic-Qt action again

>manage_bundles

+ Manage Resource Libraries

>manage_resources

+ Manage Resources

>rotateimage

+ Rotate Image

>rotateImageCW90

+ Rotate Image 90° to the Right

>rotateImage180

+ Rotate Image 180°

>rotateImageCCW90

+ Rotate Image 90° to the Left

>mirrorImageHorizontal

+ Mirror Image Horizontally (Ctrl+9)

>mirrorImageVertical

+ Mirror Image Vertically

>rotatelayer

+ Rotate Layer

>rotateLayer180

+ Rotate Layer 180°

>rotateLayerCW90

+ Rotate Layer 90° to the Right

>rotateLayerCCW90

+ Rotate Layer 90° to the Left

>rotateAllLayers

+ Rotate All Layers

>rotateAllLayersCW90

+ Rotate All Layers 90° to the Right

>rotateAllLayersCCW90

+ Rotate All Layers 90° to the Left

>rotateAllLayers180

+ Rotate All Layers 180°

>sample_screen_color

+ Sample a colour from the screen

>sample_screen_color_real_canvas

+ Sample a colour from the screen while sampling a real colour from the canvas if the cursor is over it

>separate

+ Separate Image

>shearimage

+ Shear Image

>shearlayer

+ Shear Layer

>shearAllLayers

+ Shear All Layers

>waveletdecompose

+ Wavelet Decompose

>KritaFill/KisToolFill

+ Fill a contiguous area of colour with a colour, or fill a selection. (F)

>increase_brush_size

+ Increase Brush Size (Shift+R)

>decrease_brush_size

+ Decrease Brush Size (Shift+F)

>rotate_brush_tip_clockwise

+ Rotate brush tip clockwise

>rotate_brush_tip_clockwise_precise

+ Rotate brush tip clockwise (precise)

>rotate_brush_tip_counter_clockwise

+ Rotate brush tip anticlockwise

>rotate_brush_tip_counter_clockwise_precise

+ Rotate brush tip anticlockwise (precise)

>KarbonCalligraphyTool

+ Calligraphy

>calligraphy_increase_width

+ Calligraphy: increase width

>calligraphy_decrease_width

+ Calligraphy: decrease width

>calligraphy_increase_angle

+ Calligraphy: increase angle

>calligraphy_decrease_angle

+ Calligraphy: decrease angle

>KritaSelected/KisToolColorSampler

+ Sample a colour from the image or current layer (P)

>KisToolSelectPolygonal

+ Polygonal Selection Tool

>selection_tool_mode_add

+ Selection Mode: Add

>selection_tool_mode_replace

+ Selection Mode: Replace

>selection_tool_mode_subtract

+ Selection Mode: Subtract

>selection_tool_mode_intersect

+ Selection Mode: Intersect

>undo_polygon_selection

+ Undo Polygon Selection Points (Shift+Z)

>KisToolPencil

+ Freehand Path Tool

>KisToolTransform

+ Transform a layer or a selection (Ctrl+T)

>movetool-move-up

+ Move up (Up)

>movetool-move-down

+ Move down (Down)

>movetool-move-left

+ Move left (Left)

>movetool-move-right

+ Move right (Right)

>movetool-move-up-more

+ Move up more (Shift+Up)

>movetool-move-down-more

+ Move down more (Shift+Down)

>movetool-move-left-more

+ Move left more (Shift+Left)

>movetool-move-right-more

+ Move right more (Shift+Right)

>KisToolSelectElliptical

+ Elliptical Selection Tool (J)

>KritaShape/KisToolRectangle

+ Rectangle Tool (Shift+R)

>ToolReferenceImages

+ Reference Images Tool

>object_order_front

+ Bring to Front (Ctrl+Shift+])

>object_order_raise

+ Raise (Ctrl+Alt+])

>object_order_lower

+ Lower (Ctrl+Alt+[)

>object_order_back

+ Send to Back (Ctrl+Shift+[)

>object_transform_rotate_90_cw

+ Rotate object 90° clockwise

>object_transform_rotate_90_ccw

+ Rotate object 90° anticlockwise

>object_transform_rotate_180

+ Rotate object 180°

>object_transform_mirror_horizontally

+ Mirror object horizontally

>object_transform_mirror_vertically

+ Mirror object vertically

>object_transform_reset

+ Reset object transformations

>KisToolSelectContiguous

+ Contiguous Selection Tool

>KisToolSelectSimilar

+ Similar Colour Selection Tool

>KisToolSelectMagnetic

+ Magnetic Curve Selection Tool

>KisToolPolyline

+ Polyline Tool. Shift-mouseclick ends the polyline.

>KisToolEncloseAndFill

+ Enclose and Fill Tool

>KritaFill/KisToolGradient

+ Draw a gradient. (G)

>KritaShape/KisToolMeasure

+ Measure the distance between two points

>KritaShape/KisToolBrush

+ Freehand Brush Tool (B)

>set_no_brush_smoothing

+ Brush Smoothing: Disabled

>set_simple_brush_smoothing

+ Brush Smoothing: Basic

>set_weighted_brush_smoothing

+ Brush Smoothing: Weighted

>set_stabilizer_brush_smoothing

+ Brush Smoothing: Stabiliser

>toggle_assistant

+ Toggle Snap to Assistants (Ctrl+Shift+L)

>KritaTransform/KisToolMove

+ Move a layer (T)

>movetool-show-coordinates

+ Show absolute coordinates and offset while move action (Ctrl+Alt+Shift+C)

>KritaShape/KisToolSmartPatch

+ Smart Patch Tool

>ZoomTool

+ Zoom Tool

>InteractionTool

+ Select Shapes Tool

>object_align_horizontal_left

+ Align Left

>object_align_horizontal_center

+ Horizontally Centre

>object_align_horizontal_right

+ Align Right

>object_align_vertical_top

+ Align Top

>object_align_vertical_center

+ Vertically Centre

>object_align_vertical_bottom

+ Align Bottom

>object_distribute_horizontal_left

+ Distribute left edges equidistantly

>object_distribute_horizontal_center

+ Distribute centres equidistantly horizontally

>object_distribute_horizontal_right

+ Distribute right edges equidistantly

>object_distribute_horizontal_gaps

+ Make horizontal gaps between objects equal

>object_distribute_vertical_top

+ Distribute top edges equidistantly

>object_distribute_vertical_center

+ Distribute centres equidistantly vertically

>object_distribute_vertical_bottom

+ Distribute bottom edges equidistantly

>object_distribute_vertical_gaps

+ Make vertical gaps between objects equal

>object_group

+ Group

>object_ungroup

+ Ungroup

>object_unite

+ Create boolean union of multiple objects

>object_intersect

+ Create boolean intersection of multiple objects

>object_subtract

+ Subtract multiple objects from the first selected one

>object_split

+ Split objects with multiple sub paths into multiple objects

>KisToolPath

+ Bezier Curve Tool. Shift-mouseclick or double-click ends the curve.

>KisAssistantTool

+ Assistant Tool (Ctrl+Alt+Num+2)

>PanTool

+ Pan Tool

>KisToolSelectPath

+ Bezier Curve Selection Tool

>PathTool

+ Edit Shapes Tool

>pathpoint-corner

+ Corner point

>pathpoint-smooth

+ Smooth point

>pathpoint-symmetric

+ Symmetric Point

>pathpoint-curve

+ Make curve point

>pathpoint-line

+ Make line point

>pathsegment-line

+ Segment to Line (F)

>pathsegment-curve

+ Segment to Curve (Shift+C)

>pathpoint-insert

+ Insert point (Ins)

>pathpoint-remove

+ Remove point (Backspace)

>path-break-at-selection

+

>path-break-point

+ Break at point

>path-break-segment

+ Break at segment

>path-break-selection

+ Break at selection (Ctrl+B)

>pathpoint-join

+ Join with segment (J)

>pathpoint-merge

+ Merge points

>convert-to-path

+ To Path (P)

>KritaShape/KisToolMultiBrush

+ Multibrush Tool (Q)

>KritaShape/KisToolLazyBrush

+ Colourise Mask Tool

>KisToolSelectRectangular

+ Rectangular Selection Tool (Ctrl+R)

>KisToolCrop

+ Crop the image to an area (C)

>KritaShape/KisToolLine

+ Line Tool

>KritaShape/KisToolDyna

+ Dynamic Brush Tool

>KritaShape/KisToolEllipse

+ Ellipse Tool (Shift+J)

>KisToolSelectOutline

+ Freehand Selection Tool (S)

>KisToolPolygon

+ Polygon Tool. Shift-mouseclick ends the polygon.

>SvgTextTool

+ Text Tool

>add_scalar_keyframes

+ Adds keyframe to control scalar property

>remove_scalar_keyframe

+ Removes the selected scalar keyframe

>interpolation_constant

+ Hold constant value. No interpolation.

>interpolation_linear

+ Linear interpolation.

>interpolation_bezier

+ Bezier curve interpolation.

>tangents_sharp

+ Sharp interpolation tangents.

>tangents_smooth

+ Smooth interpolation tangents.

>zoom_to_fit_range

+ Zoom view to fit channel range.

>zoom_to_fit_curve

+ Zoom view to fit curve.

>drop_frames

+ Drop Frames, enable to preserve playback timing.

>show-global-selection-mask

+ Shows global selection as a usual selection mask in <interface>Layers</interface> docker

>RenameCurrentLayer

+ Rename current layer (F2)

>layer_properties

+ Properties (F3)

>remove_layer

+ Remove Layer (Shift+Del)

>move_layer_up

+ Move Layer or Mask Up (Ctrl+PgUp)

>move_layer_down

+ Move Layer or Mask Down (Ctrl+PgDown)

>set-copy-from

+ Set the source for the selected clone layer(s).

>toggle_layer_soloing

+ Toggle layer soloing, temporarily disabling visibility of all non-child layers.

>toggle_onion_skin

+ Toggle onion skin

>create_snapshot

+ Create Snapshot

>switchto_snapshot

+ Switch to selected snapshot

>remove_snapshot

+ Remove Selected Snapshot

>insert_column_left

+ Insert column to the left of selection, moving the tail of animation to the right

>insert_column_right

+ Insert column to the right of selection, moving the tail of animation to the right

>insert_multiple_columns

+ Insert several columns based on user parameters.

>remove_columns_and_pull

+ Remove columns moving the tail of animation to the left

>remove_columns

+ Remove columns without moving anything around

>insert_hold_column

+ Insert a hold column into the frame at the current position

>insert_multiple_hold_columns

+ Insert N hold columns into the frame at the current position

>remove_hold_column

+ Remove a hold column from the frame at the current position

>remove_multiple_hold_columns

+ Remove N hold columns from the frame at the current position

>mirror_columns

+ Mirror columns' position

>clear_animation_cache

+ Clear entire animation cache. Useful for debugging.

>copy_columns_to_clipboard

+ Copy columns to clipboard

>cut_columns_to_clipboard

+ Cut columns to clipboard

>paste_columns_from_clipboard

+ Paste columns from clipboard

>add_blank_frame

+ Add blank frame

>add_duplicate_frame

+ Add duplicate frame

>insert_keyframe_left

+ Insert keyframes to the left of selection, moving the tail of animation to the right.

>insert_keyframe_right

+ Insert keyframes to the right of selection, moving the tail of animation to the right.

>insert_multiple_keyframes

+ Insert several keyframes based on user parameters.

>remove_frames_and_pull

+ Remove keyframes moving the tail of animation to the left

>remove_frames

+ Remove keyframes without moving anything around

>insert_hold_frame

+ Insert a hold frame after every keyframe

>insert_multiple_hold_frames

+ Insert N hold frames after every keyframe

>remove_hold_frame

+ Remove a hold frame after every keyframe

>remove_multiple_hold_frames

+ Remove N hold frames after every keyframe

>mirror_frames

+ Mirror frames' position

>copy_frames

+ Copy frames to clipboard

>copy_frames_as_clones

+ Clone frames to clipboard

>make_clones_unique

+ Convert clones to unique keyframe instances.

>cut_frames

+ Cut frames to clipboard

>paste_frames

+ Paste frames from clipboard

>set_start_time

+ Set Start Time

>set_end_time

+ Set End Time

>update_playback_range

+ Update Playback Range

>toggle_playback

+ Play / pause animation

>stop_playback

+ Stop animation

>previous_frame

+ Change time to previous frame

>next_frame

+ Change time to next frame

>previous_keyframe

+ Change time to previous keyframe

>next_keyframe

+ Change time to next keyframe

>previous_matching_keyframe

+ Change time to previous keyframe of the same colour

>next_matching_keyframe

+ Change time to next keyframe of the same colour

>previous_unfiltered_keyframe

+ Change time to previous keyframe that has visible onion skin

>next_unfiltered_keyframe

+ Change time to next keyframe that has visible onion skin

>first_frame

+ First Frame

>last_frame

+ Last Frame

>auto_key

+ Auto Frame Mode

>show_wg_color_selector

+ Show colour selector (Shift+O)

>show_wg_shade_selector

+ Show shade selector

>show_wg_mypaint_selector

+ Show MyPaint selector

>show_wg_color_history

+ Show colour history

>wgcs_lighten_color

+ Increase value, lightness, intensity or luma of the selected colour, depending on selected colour model

>wgcs_darken_color

+ Decreases value, lightness, intensity or luma of the selected colour, depending on selected colour model

>wgcs_increase_saturation

+ Increase saturation of the selected colour

>wgcs_decrease_saturation

+ Decrease saturation of the selected colour

>wgcs_shift_hue_clockwise

+ Shift hue of the selected colour clockwise

>wgcs_shift_hue_counterclockwise

+ Shift hue of the selected colour counter-clockwise

>file_new

+ Create new document (Ctrl+N)

>file_open

+ Open an existing document (Ctrl+O)

>file_quit

+ Quit application (Ctrl+Q)

>options_configure_toolbars

+ Configure Toolbars

>fullscreen

+ Display the window in full screen (Ctrl+Shift+F)

>file_open_recent

+ Open a document which was recently opened

>file_save

+ Save

>file_save_as

+ Save document under a new name (Ctrl+Shift+S)

>edit_undo

+ Undo last action (Ctrl+Z)

>edit_redo

+ Redo last undone action (Ctrl+Shift+Z)

>file_import_animation

+ Import animation frames

>file_import_video_animation

+ Import video animation

>render_animation

+ Render Animation to GIF, Image Sequence or Video

>render_animation_again

+ Render Animation Again

>file_close_all

+ Close All (Ctrl+Shift+W)

>file_import_file

+ Open existing Document as Untitled Document

>file_export_file

+ Export

>file_export_advanced

+ Advanced Export

>file_documentinfo

+ Document Information

>theme_menu

+ Themes

>view_toggledockers

+ Show Dockers

>reset_configurations

+ Reset All Settings to Default

>view_detached_canvas

+ Show the canvas on a separate window

>view_toggledockertitlebars

+ Show Docker Titlebars

>settings_dockers_menu

+ Dockers

>window

+ Window

>style_menu

+ Styles

>windows_cascade

+ Cascade

>windows_tile

+ Tile

>windows_next

+ Next

>windows_previous

+ Previous

>view_newwindow

+ New Window

>file_close

+ Close (Ctrl+W)

>file_sessions

+ Open session manager

>command_bar_open

+ Open the command bar to search through actions. (Ctrl+Return)

>options_configure

+ Configure Krita

>expanding_spacer_0

+ Expanding Spacer

>expanding_spacer_1

+ Expanding Spacer

>help_contents

+ Krita Handbook (F1)

>help_report_bug

+ Report Bug

>switch_application_language

+ Switch Application Language

>help_about_app

+ About Krita

>help_about_kde

+ About KDE

>color_space

+ Plugin to change colour space of selected documents.

>document_tools

+ Plugin to manipulate properties of selected documents.

>export_layers

+ Plugin to export layers from a document.

>filter_manager

+ Plugin to filters management.

>plugin_importer_file

+ Import Python Plugin from File

>plugin_importer_web

+ Import Python Plugin from Web

>python_scripter

+ Scripter

>ten_brushes

+ Assign ten brush presets to ten shortcuts.

>activate_preset_1

+ (Ctrl+Alt+1)

>activate_preset_2

+ (Ctrl+Alt+2)

>activate_preset_3

+ (Ctrl+Alt+3)

>activate_preset_4

+ (Ctrl+Alt+4)

>activate_preset_5

+ (Ctrl+Alt+5)

>activate_preset_6

+ (Ctrl+Alt+6)

>activate_preset_7

+ (Ctrl+Alt+7)

>activate_preset_8

+ (Ctrl+Alt+8)

>activate_preset_9

+ (Ctrl+Alt+9)

>activate_preset_0

+ (Ctrl+Alt+0)

>ten_scripts

+ Assign ten scripts to ten shortcuts.

>execute_script_1

+ (Ctrl+Shift+1)

>execute_script_2

+ (Ctrl+Shift+2)

>execute_script_3

+ (Ctrl+Shift+3)

>execute_script_4

+ (Ctrl+Shift+4)

>execute_script_5

+ (Ctrl+Shift+5)

>execute_script_6

+ (Ctrl+Shift+6)

>execute_script_7

+ (Ctrl+Shift+7)

>execute_script_8

+ (Ctrl+Shift+8)

>execute_script_9

+ (Ctrl+Shift+9)

>execute_script_10

+ (Ctrl+Shift+0)

>recorder_record_toggle

+ Record Timelapse

>recorder_export

+ Export Timelapse...

>mainToolBar

+ Hide File Toolbar

>editToolBar

+ Hide Edit Toolbar

>BrushesAndStuff

+ Hide Brushes and Stuff Toolbar
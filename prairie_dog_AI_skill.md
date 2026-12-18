---
name: prairie-dog-ai
description: Create or revise Prairie Dog AI floor layouts in Rhino and Grasshopper from a brief, annotated plan, or Crayon sketch. Use the project's premade groups to place furniture, partitions, doors, cubicles, and corridors and check the result against the sketch.
---

# Prairie Dog AI

## 1. How the Grasshopper groups work

**Copy a complete purple group, place points and curves on the matching Rhino layers, and set the blue inputs on the copy.** The functions enforce the project's design rules. Keeping them intact lets the user revise the layout through the same points, curves, and settings.

| Group color | Role | What the agent can do |
| --- | --- | --- |
| Blue | Inputs | Set sliders, toggles, lists, and Geometry Pipeline filters. Supply the points and curves they expect. |
| Red | Functions | Read the logic and diagnostics. Leave scripts, components, internal values, and wiring unchanged. |
| Green | Outputs | Inspect the generated geometry and data. Leave components and wiring unchanged. Bake the requested result only when the user asks. |

![Grasshopper legend showing blue inputs, red functions, and green outputs](images/Screenshot%202026-11-30%20055559.png)

Use the **group background** to decide what is editable. A yellow panel inside a red group is part of the function.

Open a working copy of [the Grasshopper definition](prairie_dog_AI-gh_components.gh). Copy the full group from **Layout Components** into **Make Layout Script Here!** Include its nested groups, labels, and wires. Keep the originals intact.

For a revision, trace the affected objects back to their existing inputs. Check which other placements share those controls. Isolate the requested subset before changing a shared setting.

![Complete chair group with separate blue controls for choosing a chair and placing it, linked by the supplied functions and outputs](images/Screenshot%202026-12-01%20043932.png)

*Keep “Choose a chair” and “Place chairs” together. The first selects the model and detail. The second reads locations and rotation angles.*

Use extra Grasshopper components only to supplement a copied group, for example to rotate a finished arrangement. Keep them outside the group and preserve its internal connections. Never replace or bypass the supplied logic. If a request exceeds what the group supports, explain the limitation.

## 2. Read the sketch in the context of the plan

1. **Locate the brief.** Read the user's instructions and inspect the attached drawing or the relevant Rhino layers under `Sketch` and `Comments`, including hidden groups. Preserve the original marks and layer visibility. Keep different sketch groups separate unless the user wants them combined.
2. **Resolve annotations.** Match `Sketch::Group 1` with `Comments::Group 1`, for example. Read the `SketchingTool.CommentText` user string on comment points. When `SketchingTool.CommentOn` contains a sketch object ID, follow it to the stroke. Otherwise use the marker's position and nearby marks. Exclude comment points from placement geometry.
3. **Align the drawing.** Use the Rhino plan for scale, orientation, and fixed boundaries. For a screenshot, match two recognizable corners or openings, then check a third landmark. Use written dimensions where given. Ask about unresolved scale or conflicting notes when the answer would change the layout.
4. **Identify what repeats.** A large circle surrounded by four small marks may represent a table with four seats. Check the labels and context. For a “repeat” note, identify one complete unit, its spacing, facing, and stopping edge. Preserve the intended count, adjacencies, and open paths while straightening rough strokes.

| User's sketch | Rhino layout |
| --- | --- |
| ![Purple sketch over a floor plan showing central desk banks, round tables on both sides, and perimeter seating](images/Screenshot%202026-11-30%20095748.png) | ![Rhino plan showing the corresponding desk banks, three round tables to the left, and four to the right](images/Screenshot%202026-11-30%20110340.png) |

*Check the pattern as well as the count. The three tables on the left form a line. The four on the right form a square with the chairs on diagonals.*

## 3. Set up Rhino and supply the inputs

Activate the user's Rhino floor plan. The [Rhino base file](prairie_dog_AI-rh_baseFile.3dm) supplies the library and layers. If they are missing, point the blue file panel in **Setup your Rhino file!** to the base file and press the setup button. Relative paths resolve from the saved `.gh` file. If setup skips the import, verify the required layers and blocks exist.

Use millimeters and World XY at `Z = 0` for plan geometry. Verify units before placing anything in an existing model. Preserve the library blocks, guides, and each type's `outline`, `detail`, and `reference_point` layers.

### Match each copied group to its Rhino geometry

| Design element | Rhino input layer and geometry | Controls to set on the copy |
| --- | --- | --- |
| Freestanding chairs | One point per chair on `chairs::chair-01::chair_positions` for type 1. Types run from `chair-01` to `chair-08`. | Match **Index** to the type. Set **Outline**, **Detail**, and one rotation angle in degrees per point, in the order the pipeline returns them. |
| Tables with optional seating | One point per table on its type's `table_positions` layer, such as `tables::table-01-rectangle::table_positions`. | Choose the type and dimensions. Set chair types, counts, gap, and display options. Use zero counts for a table without chairs. |
| Partitions and doors | Draw wall centerlines on `partitions::centerlines`. Add points on `doors::positions` at the intended door centers along the host curves. | Set wall thickness, door width, snap distance, hinge flip, and swing flip. Check the opening and swing together. |
| Cubicles | Use closed clear-interior curves on `cubicles::boundaries` **or** center points on `cubicles::locations` for rectangles. Place door points on `cubicles::door_positions`. | Choose the matching assembly. For rectangles set width, depth, and angle. Allow for walls growing outward and match each door point to its intended edge. |
| Corridors | Draw route centerlines on `corridors::routes`. | Set width and inspect the full clear region at bends and intersections. |

Set each blue **Geometry Pipeline** to the full layer path and object type. Enable the copied input if disabled and check its object count. Changing a furniture index can leave the pipeline pointing at the previous type. Keep walls, doors, and corridors on the paths above because those functions also read the layers directly.

### Configure tables and seating

The table index follows the sublayers of `tables` in the supplied library.

| Index | Type layer | Dimensions |
| --- | --- | --- |
| 1 | `table-01-rectangle` | Width and depth |
| 2 | `table-02-square` | Width sets the side length |
| 3 | `table-03-circle` | Width sets the diameter |
| 4 | `table-04-ellipse` | Width and depth |
| 5 | `table-05-l-shaped` | Width and depth overall, plus Width2 for the vertical arm and Depth2 for the horizontal arm |

For **Place chairs around a table**, enter chair types and counts in matching boundary segment order. A rectangle with counts `2, 0, 2, 0` seats four on opposite sides. A circle or ellipse takes one type and one total count. Verify the seated edges in preview. **Do not add freestanding chair points for seats the table group already generates.**

One group can serve many points with the same settings. For sets that need different settings or rotations, give each a separate copy and a distinct position sublayer under the furniture type. Check that the filters do not overlap.

### Worked example with seven round tables

In [example 2](examples/example-2/example-2.gh) and its [Rhino model](examples/example-2/example-2.3dm), the two sets in the sketch use table index `3`, diameter `1300` mm, chair type `1`, count `4`, and gap `100` mm.

- **West** uses three points on `tables::table-03-circle::positions_g3_west`. Keep the standard orientation.
- **East** uses four points on `tables::table-03-circle::positions_g3_east`. Use a supplemental **Rotate Axis** to turn each arrangement 45° about its own vertical centerline. Use only the rotated result for this set.

Expect **7 tables and 28 chairs** in these two sets. The dimensions and counts belong to this example. Use the current brief for a new layout.

![Example Grasshopper layout with copied groups arranged vertically in the designated work area](images/Screenshot%202026-12-18%20064159.png)

## 4. Verify the layout before handing it back

1. **Test one unit before repeating it.** Recompute and inspect the preview, counts, and warnings. For missing or duplicate geometry, check the active document, pipeline, and overlapping copies. If a custom table pipeline returns no points, the group can fall back to the type's default `table_positions` layer. Verify the actual anchors even when a preview appears.
2. **Compare in Top view.** Verify counts, facing, spacing, actual footprints, door swings, entrances, and continuous routes against the sketch. Confirm that untouched areas stayed in place. Resolve conflicts through placement points, curves, and blue controls.
3. **Check floor fit when using Layout Data & Analysis.** Supply one closed curve on `floor::boundary`, disjoint closed exclusions strictly inside it on `floor::obstacles`, and straight open threshold lines on `floor::entrances`. Set the seat target and aisle width. Put closed outlines of the proposed objects on `validation::footprints`. **Validate Floor Fit** treats boundary contact as failure and checks fixed exclusions. Check furniture collisions and circulation separately.
4. **Report what was verified.** Summarize the resulting counts, any assumptions or departures from the sketch, and unresolved issues. Distinguish the live preview from baked geometry. If baking was requested, bake only the final geometry once, away from all input layers.

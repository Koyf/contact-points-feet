# Contact Points Feet

A free Blender add-on for the feet of Rigify and Auto-Rig Pro characters.

- **Snap** rests a foot on a surface you pick: a floor, a step, a slope or uneven ground.
- **Stick Feet** removes foot sliding from a keyed walk.

Both write the rig's own controls, so the result is ordinary poses and keys that you can tweak and undo.

[Install](#install) · [Stand a foot on a surface](#stand-a-foot-on-a-surface) · [Fix a sliding walk](#fix-a-sliding-walk) ·
[The panel](#the-panel) · [Limits](#limits) · [Messages](#messages) · [Report a bug](#report-a-bug)

## Requirements

- Blender 5.0 or newer.
- A generated Rigify rig or an Auto-Rig Pro rig.
- For Snap: a mesh deformed by that rig through an Armature modifier.

## Install

1. Download the `.zip` from the [latest release](https://github.com/Koyf/contact-points-feet/releases/latest). Leave it packed.
2. In Blender, open **Edit > Preferences > Get Extensions**.
3. In the drop-down menu at the top right, choose **Install from Disk...** and select the `.zip`.
4. In the 3D View, press `N` and open the **Contact** tab.

## Stand a foot on a surface

1. Select the rig and enter Pose Mode.
2. Select the control of a foot: `foot_ik.L` on Rigify, `c_foot_ik.l` on Auto-Rig Pro.
3. Press **Find Points**. Orange dots appear on the foot.
4. Press **Pick Surfaces** and click the mesh the foot should stand on.
5. Press **Snap**.

The foot moves until its points rest on the surface. With Auto Keying on, Snap also keys the controls it moved.

## Fix a sliding walk

Stick Feet needs no contact points and no surfaces.

1. Select the rig and enter Pose Mode.
2. Select the IK controls of the feet to fix. With no foot selected, both are fixed.
3. Set the frame range of the scene, or a preview range.
4. Press **Stick Feet**.

Each foot now stays put while it stands on the floor. The heel-to-toe roll is kept, and so is the movement between
steps.

Stick Feet keys the location and rotation of the feet's IK controls, with Auto Keying on or off. One press is one
undo step.

## The panel

| Button | What it does |
|---|---|
| **Points** | How many points to find per side of the foot: 1 to 40, or every vertex. The default, 3, is enough for most feet. |
| **Find Points** | Finds contact points on the selected feet. Pressing it again replaces them. |
| **Show Points** | Shows or hides the points. Orange dots belong to the selected feet, grey dots to the others. |
| **Pick Surfaces** | Click a mesh to make it the only surface of the selected feet. For several, `Shift`-click each one, then press `Enter`; `Shift`-click again takes one away. |
| **Snap** | Stands the selected feet on their surfaces on the current frame. |
| **Stick Feet** | Holds the feet still where they stand, over the frame range. |
| **Manual** | Opens this page in your browser. |

Each foot keeps its own surfaces, saved in the `.blend` file and listed under the button. A surface is any mesh
without an armature. Hidden surfaces are skipped.

## Limits

**Rigs**

- A leg must be fully on IK or fully on FK.
- The rig needs the same scale on all axes.
- A linked rig needs a library override.

**Snap**

- Works on the current frame.
- The toes ride along with the foot.
- The ankle stays within its natural range, and legs do not stretch.
- There are no collision checks with other objects.

**Stick Feet**

- Flat, level floor. For stairs, set a preview range where the feet stand on one level.
- Legs on IK.
- Tested on walks. Runs, jumps and dances are untested.
- The toes keep their own animation.
- Bake NLA strips first.

## Messages

Messages appear in the status bar, or in the tooltip of a greyed-out button. `...` stands for a name or a number.

**Snap**

| Message | What it means |
|---|---|
| leg.L stands | Done. |
| held at its ankle's limit | The ankle cannot turn further to follow the surface. |
| does not reach | The leg is too short. Move the body closer. |
| it has no visible surface | Pick a surface, or show the hidden one. |
| none of its contact points has a surface under it | Move the foot over its surface. |
| The selected bones have no contact points | Press **Find Points** first. |

**Stick Feet**

| Message | What it means |
|---|---|
| Stuck ... stances of leg.L | Done. |
| has no animation | Key the walk first. |
| is on FK on frame ... | Switch the leg to IK. |
| has no keys: left as it was | That foot's IK control has no keys. |
| never comes down to the floor | The foot stays in the air over the whole range. |
| no stance in frames ... | No foot rests on the floor for 4 frames or more. Widen the frame range. |
| the knee of leg.L went straight in its stance | The foot may be out of the leg's reach there. Lower the hips, or undo. |

**Rig**

| Message | What it means |
|---|---|
| is not a rig Contact Points can move | Use a generated Rigify rig or an Auto-Rig Pro rig. |
| is scaled unevenly | Apply the rig's scale. |
| is linked from ... | Make a library override first. |
| is between IK and FK | Set the leg's IK/FK switch to 0 or 1. |
| no visible mesh ... is deformed by the rig | Show the character's mesh and check its Armature modifier. |

## Changelog

**0.1.4**

- Stick Feet: keeps the feet from sliding during a walk.
- Manual opens the documentation on GitHub.

**0.1.3**

- Points you switched off stay off when the frame changes.

## Report a bug

[Open an issue](https://github.com/Koyf/contact-points-feet/issues) with a bug or a question. Please include:

- the Blender version and the add-on version;
- the rig: Rigify or Auto-Rig Pro;
- the steps, and the message from the status bar.

## License

GNU General Public License v3.0 or later.

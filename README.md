# Camera Shakify

An addon for Blender that lets you easily add [realistic camera shake](https://youtu.be/4lCm_jqoBrI) to your cameras.

Versions 0.3.x and 0.4.x of this addon require Blender 4.2 or 4.3.

Versions 0.5.0 or later require Blender 4.4 or later.

# Baking camera shake

To bake shake into a camera's transform keyframes, use Blender's **Bake Action** with **Visual Keying** enabled and **Bake Data** set to **Object**. If the camera is duplicated for comparison or backup, first run **Fix All Camera Shakes** in Camera Shakify's **Misc Utilities**, before baking. Duplicated cameras can otherwise share the helper objects created for the shake; removing a shake from one camera can remove the other camera's shake too, even if its baked animation is correct.

After baking, remove the shake items from the baked camera so the shake is not applied on top of the baked keys. Blender's **Clear Constraints** bake option also removes constraints, including any unrelated ones, so use it only if that is intended. Keep the unbaked backup for comparison.

# License

The code in this addon is licensed under the GNU General Public License, version 3.  Please see LICENSE_CODE.md for details.

The camera shake data is [CC0](https://creativecommons.org/publicdomain/zero/1.0/).  Please see LICENSE_DATA.md for details.

# Contributing

Although we are not specifically looking for contributions right now, if you would like to contribute please keep in mind the following things:

- By submitting any work for inclusion in this addon, you agree to license it under the same terms as above, and you assert that you have the rights to do so.
- Larger changes to the addon are likely to be rejected unless by pure coincidence they happen to align with our goals for the project.  So if you are considering a larger change, please either file an issue or otherwise contact us to discuss your idea before starting work on it, so that you don't inadvertantly waste your time.

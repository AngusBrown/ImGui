# ImPlot3DLibrary

Vendored copy of [ImPlot3D](https://github.com/brenocq/implot3d) by Breno Cunha Queiroz,
packaged the same way this plugin packages ImPlot: an `External` module that contributes
only an include path, with the sources compiled into the `ImGui` module from
`Source/ImGui/Private/ImGuiConfig.cpp` so they export through `IMPLOT3D_API=IMGUI_API`.

## Pinned version

**v0.4** (`git checkout v0.4` in a clone of `brenocq/implot3d`).

Copy these six files into this folder, alongside `ImPlot3DLibrary.Build.cs`:

    implot3d.h
    implot3d.cpp
    implot3d_internal.h
    implot3d_items.cpp
    implot3d_meshes.cpp
    implot3d_demo.cpp

`LICENSE` (MIT) should be copied across too.

## Required one-line source fix

ImPlot3D and ImPlot both define helper templates named `ImHasFlag` / `ImFlipFlag`.
ImPlot's pair is at **global** scope; ImPlot3D's is inside `namespace ImPlot3D`. Because
ImPlot3D's public flag enums are declared at global scope, argument-dependent lookup drags
`::ImHasFlag` into the overload set at every ImPlot3D call site and the calls become
ambiguous once both libraries share a translation unit.

`ImGuiConfig.cpp` resolves the bulk of this by compiling ImPlot3D **before** ImPlot, so
`::ImHasFlag` does not exist yet when those call sites are parsed. One call cannot be
fixed that way -- `ImPlot3D::ImFlipFlag`'s own body, which is a template and is therefore
resolved at instantiation time, after ImPlot has been parsed. Qualify it:

    # from this folder, after copying the sources in:
    sed -i 's/ImFlipFlag(TSet& set, TFlag flag) { ImHasFlag(/ImFlipFlag(TSet\& set, TFlag flag) { ImPlot3D::ImHasFlag(/' implot3d_internal.h

Verify with:

    grep -n 'ImFlipFlag(TSet' implot3d_internal.h
    # expect: ... { ImPlot3D::ImHasFlag(set, flag) ? ...

This is the only edit made to upstream ImPlot3D sources. If you re-vendor a newer release,
re-apply it (or drop the qualification upstream -- it is a correct fix in its own right).

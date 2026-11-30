- 📖 Colour choice on custom placeables: `<colorConfigurations price="0"><material slotName="…"/><colorConfiguration name="…"
  color="r g b 1" uiColor="…" isDefault="true"/>…` (base game `rudolfHormann/cargoHangarBig`). The slot name must be stored on the paint
  shapes in the .shapes file; the colour acts as the vehicleShader `colorScale`. Variants with/without an add-on can share one .shapes
  file with two i3d files (one simply omits the nodes). Untested in game.

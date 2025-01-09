# How to Use TiledImporter

The **TiledImporter** feature allows importing tilesets from zip files, generating TSX files for the imported tilesets, and creating a Tiled project file. It also includes tools to check and open the Tiled application.

---

## Main Files
- **TiledImporter.cs**
- **TiledImporterEditorWindow.cs**
- **TiledLinker.cs**

---

## How to Use

### Import Tilesets:
1. Open Unity and go to **FingTools > Importer > Tilesets Importer**.
2. Select the packs you want to import.
3. Choose a sprite size to import.
4. Click on **Import Assets**.

### Check and Open Tiled:
1. Go to **FingTools > Open Tiled** to open the Tiled application with the specific project.
2. If Tiled is not found, you will be prompted to:
   - Provide the path to the Tiled executable.
   - Visit the Tiled website to download it.

### Clear Tiled Path:
1. Go to **Tools > Clear Tiled Path** to clear the saved path of the Tiled executable.

---

## Additional Notes
- Ensure that the tileset zip files are correctly named:
  - **moderninteriors-win.zip** for interiors.
  - **modernexteriors-win.zip** for exteriors.
- The auto-fix textures feature requires **SuperTiled2Unity**.
- The Tiled project file will be generated in `Assets/FingTools/Tiled/` with the Unity product name.

---

This documentation covers the main usage steps of the **TiledImporter** feature. For additional details, please refer to the source code.

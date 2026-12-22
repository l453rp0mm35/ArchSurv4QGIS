<p align="center">
  <img src="media/as4qgis_logo.png" alt="AS4QGIS logo" width="180">
</p>

# AS4QGIS

**[ArchSurv4QGIS](https://www.archsurv4qgis.com/home) (AS4QGIS)** is an open source solution for automated archaeological feature drawings from in-field GNSS / total station point measurements in QGIS.

It is a suite of two adjustable `.model3` algorithm pipelines for the QGIS Processing Toolbox:

- **Synthesis** turns measured points into a classified drawing: points, lines and polygons with true 3D geometry, attributes and styles.
- **Psyche** adds the same attribute structure to existing lines and polygons, so data from other sources can be merged with Synthesis output.

> Looking for a CAD-based solution (AutoCAD / BricsCAD)? **[AS4CAD](https://github.com/l453rp0mm35/ArchSurv4CAD)** reads the same survey files and the same point-ID scheme.

![Excavation plan drawn with AS4QGIS Synthesis](media/excavation_plan.png)

### See it work

[![AS4QGIS on YouTube – click to play](https://img.youtube.com/vi/gIjIeYVAfY4/maxresdefault.jpg)](https://www.youtube.com/watch?v=gIjIeYVAfY4)

---

## What is ArchSurv?

ArchSurv works on the basis of point data exported as delimited text from a surveying device. It processes pointID-strings such as `0001A03001`:

- feature `0001`
- line container / point property `A`
- shape type `03`
- sequence number `001`

Depending on the entered shape type, Synthesis (and AS4CAD) classifies each measurement into one of four output categories: **polygons**, **polylines**, **pointdata**, **vertices**.

### Shape type spectrum

| Category | Codes |
|---|---|
| feature | `01` heights, `02` polyline, `03` polygon, `33` closed polyline (rendered as a line, not a polygon) |
| sample | `51` sample point, `52` sample polyline, `53` sample polygon |
| posthole | `06` / `61` buffered point measurement |
| finds | `71` find point, `72` find polyline, `73` find polygon |
| 3D markers | `81` 3D marker point (e.g. photogrammetry target) |
| trench | `91` fixed point, `92` trench polyline, `93` trench polygon |
| section nails | `00` section nail point |

### ArchSurv-Code guide

A point_ID follows the scheme `XXXXYZZ001`, entered into the point ID field of the surveying device:

| Segment | Length | Meaning |
|---|---|---|
| `XXXX` | 4 to 6 digits | feature number (up to 999,999 features) |
| `Y` | 1 letter | line container (separates multiple lines/polygons of the same feature) or point property; upper or lower case |
| `ZZ` | 2 digits | shape type |
| `001` | 3 to 6 digits | sequence number, starting at 1 for every new line; for finds and samples the find/sample number |

The classic ID has 10 characters (4 + 1 + 2 + 3) and stays the normal case.

### Longer IDs (new in Synthesis 1.2.1)

Until Synthesis 1.2.0 the ID had exactly 10 characters. Synthesis now uses the **letter as an anchor**: everything before it is the feature number, the two digits after it are the shape type, and the rest is the sequence number.

| point_ID | Feature | Letter | Shape type | Sequence | Meaning |
|---|---|---|---|---|---|
| `0037A03005` | 37 | A | 03 | 5 | classic 10-character ID, unchanged |
| `10462A02001` | 10462 | A | 02 | 1 | 1st point of a polyline of feature 10,462 |
| `0009E71078453` | 9 | E | 71 | 78453 | find no. 78,453 from feature 9, silex |
| `0037A021204` | 37 | A | 02 | 1204 | 1,204th point of a very long line |
| `123456E71123456` | 123456 | E | 71 | 123456 | the longest possible ID (15 characters) |

**Good to know:**

- All existing 10-character IDs keep exactly the same meaning. Old and long IDs can be mixed in one file.
- Feature numbers with fewer than 4 digits need leading zeros: `0041A03001`, not `41A03001`.
- IDs that do not follow the scheme are left out of the output and [listed in the log](#warnings-and-summary-in-the-log).

### Point properties

Sample, posthole and find point measurements can carry an additional property in the letter of the string.

| Letter | sample (`51`) | posthole (`06` / `61`) | finds (`71`) |
|---|---|---|---|
| `A` | undeclared | 1 cm | undeclared |
| `B` | brick sample | 2 cm | metal |
| `C` | C14 sample | 3 cm | coin |
| `D` | dendro sample | 4 cm | stone object |
| `E` | soil, bulk sample | 5 cm | silex |
| `F` | soil, block sample | 6 cm | iron |
| `G` | soil, core sample | 7 cm | glass |
| `H` | soil, monolith sample | 8 cm | homo |
| `I` | soil, kubiena sample | 9 cm | animal bones |
| `J` | soil, waterlogged sample | 10 cm | architectural ceramics |
| `K` | excav.specif.meth.1 | 11 cm | ceramics |
| `L` | excav.specif.meth.2 | 12 cm | burnt daub |
| `M` | excav.specif.meth.3 | 13 cm | mortar |
| `N` | excav.specif.meth.4 | 14 cm | slag |
| `O` | excav.specif.meth.5 | 15 cm | organic |
| `P` – `Y` | excav.specif.meth.6 – 15 | 16 – 25 cm | excav.specif.cat.1 – 10 |
| `Z` | excav.specif.meth.16 | 26 cm | misc |

- **Postholes** always need the letter: Synthesis draws a circle with this **diameter** around the measured centre.
- `excav.specif.` letters are free for the categories of your own excavation.

### Example codes

| point_ID | Meaning |
|---|---|
| `0037A03005` | 5th point of a polygon around feature 37 |
| `0037A02027` | 27th point of a polyline within feature 37 |
| `0037B02003` | 3rd point of a *second* polyline within feature 37 |
| `0123C51056` | 56th sample of the excavation, a C14 sample from feature 123 |
| `0061D61003` | 3rd posthole measurement of feature 61, 4 cm diameter |
| `0467E71537` | 537th find, from feature 467, material "silex" |
| `0404A81008` | 8th 3D marker of feature 404 |
| `0000A91027` | Fixed point 27 (pseudo-feature `0000`/`9999` recommended for fixed points, trench boundaries, unstratified finds) |
| `0738A33002` | 2nd point of a closed polyline (rendered as a line, not filed as a polygon) |
| `10462A02001` | 1st point of a polyline of feature 10462 (long ID, see above) |

### Best practices for field data collection

- Give every line its own container letter. Synthesis does not separate two lines measured with the same ArchSurv string; it joins their points and reports the duplicates in the log.
- Closed lines (`03`) should describe the *largest* extent of a feature; upper, receding edges should be measured as open polylines (`02`) instead.
- Find/sample lines (`72`/`73`/`52`/`53`) should be supplemented with a point measurement (`71`/`51`) within the same line.
- Posthole measurements (`06`/`61`) use a single central point; group them by diameter letter for survey efficiency.
- Excavation boundaries (`92`/`93`) are ideally measured under feature `0000` or `9999`, with the trench name in the code field.
- Use `33` for a closed line that should render as a polyline rather than a polygon.
- Section nails (`00`) with the same feature number and letter are also connected to a section line.
- **Station setups** can be recorded too: a point name that contains `.`, `-` or `_` (e.g. `20251019_1`) is written to `pointdata` as `station_setup`.

### Input data

Any surveying device that exports points as delimited text will do. File format (`.csv`, `.txt`, `.asc` …) and delimiter do not matter, as long as QGIS can read the file. It needs:

- **point_ID** – the ArchSurv string
- **x, y, z** – easting, northing, elevation, in a CRS with **metres** as unit (postholes are drawn in centimetres)
- **code** (optional) – additional information about the feature, e.g. `VF` or `GR`. Spaces are removed and an empty code becomes `---`.

Example line (tab-delimited, no header):

```
0037A03005	-54355.252	363976.921	203.577	VF
```

Two files QGIS reads without changes – tab-separated without header, and semicolon-separated with a header line:

<p align="center">
  <img src="media/input_example_tab.png" alt="Tab-separated input file" width="45%">
  &nbsp;
  <img src="media/input_example_semicolon.png" alt="Semicolon-separated input file with header line" width="45%">
</p>

---

## Converting raw total station data (AS4RAW)

Many instruments cannot export a plain `point_ID,x,y,z,code` table: they write Leica GSI, Sokkia SDR, Nikon RAW, Carlson RW5 or their own text layout, drop the leading zeros of point IDs or keep codes on separate lines. **[AS4RAW](https://github.com/l453rp0mm35/AS4RAW)** reads these files and writes the point list Synthesis needs.

In QGIS, add `AS4RAW_QGIS.py` to the Processing Toolbox (Python icon → *Add Script to Toolbox…*). It appears under **Scripts → AS4QGIS**, reads the raw file and creates an editable point layer that goes straight into Synthesis. Alternatively, the AS4RAW desktop program writes a CSV that you load as a Delimited Text layer.

For long IDs use **AS4RAW 1.1.0 or later** – older versions only recognise 10-character IDs.

---

## Installation

### 1. Add the models

1. Download this repository (**Code → Download ZIP**) and unpack it.
2. In QGIS, open the **Processing Toolbox**, click the **Models** icon → **Add Model to Toolbox…** and select the Synthesis file. Repeat this for Psyche.
3. Both models now appear under **Models → AS4QGIS**.

![AS4QGIS models in the Processing Toolbox](media/install_toolbox.png)

### 2. Assign the styles

The styles draw every point type with its own symbol and label, and every feature in its own color.

1. Right-click the Synthesis model → **Edit Rendering Styles for Outputs…**
2. Select the style file for each output:

| Output | Style file |
|---|---|
| `polylines` | `AS4QGIS_polylinestyles.qml` |
| `polygons` | `AS4QGIS_polygonstyle.qml` |
| `vertices` | `AS4QGIS_pointstyles.qml` |
| `pointdata` | `AS4QGIS_pointstyles.qml` |

![Assigning the style files to the Synthesis outputs](media/install_styles.png)

Keep the style files in a permanent folder – QGIS stores only their path.

### Updating from an older version

Add the new models, remove the old ones from the toolbox and assign the styles again. Synthesis 1.2.1 no longer has the output `point_id_conflicts`; a warning in the log replaces it. If you call Synthesis from a script or another model, remove this parameter.

### Compatibility

The models were saved with QGIS 4.2.2 and also tested with QGIS 3.34 and 4.4.

---

## Quick start

You can try all steps with `AS4_Testdata.csv` from this repository (delimiter: comma, no header line, CRS: `EPSG:31256`).

1. Open the **Data Source Manager → Delimited Text** and select your text file.
2. Under **File Format**, choose *Custom delimiters* and tick the delimiter of your file. The **Sample Data** table shows whether it fits. If the file has no header line, untick *First record has field names*.
3. Under **Geometry Definition**, choose *Point coordinates* and set `X` = easting, `Y` = northing, `Z` = elevation. Select the CRS of your survey and click **Add**.
4. Double-click **Synthesis** in the Processing Toolbox. Select the point layer, the field with the point_ID (**ArchSurv-String**) and, optionally, the field with the **Code**.
5. Click **Run** and read the [warnings and the summary](#warnings-and-summary-in-the-log) in the log.
6. The four output layers are temporary. Save them, or copy and paste their features into your project.

| 1. Import the text file | 2. The measured points |
|---|---|
| ![Delimited Text dialog](media/quickstart_1_import.png) | ![Measured points in QGIS](media/quickstart_2_points.png) |
| **3. Run Synthesis** | **4. The result** |
| ![Synthesis dialog](media/quickstart_3_dialog.png) | ![Synthesis output layers in QGIS](media/quickstart_4_result.png) |

**Close up** – features with number, heights, and a section line with its nails:

![Detail of an excavation plan with labels](media/quickstart_5_detail.png)

---

## Synthesis

### Parameters

| Parameter | Meaning |
|---|---|
| `Import` | the point layer with X, Y and Z |
| `ArchSurv-String` | the field with the point_ID |
| `Code` (optional) | the field with the code; without it, every code is `---` |
| `Mirror polygon geometries to polylines` | also writes the outline of every polygon and posthole to `polylines`, so this layer holds all lines |

### Warnings and summary in the log

Synthesis checks the survey data and lists all problems at the end of the log – each with its effect, how to fix it and up to 20 entries:

| Warning | Meaning |
|---|---|
| `W.3` duplicate Point-IDs | the same ID was used for more than one point of a line or polygon, which may therefore be drawn incorrectly |
| `W.5` invalid Point-IDs | the ID is missing, does not follow the scheme or has an unknown shape type; the point is left out |
| `W.6` points without valid coordinates | coordinates are missing, or x equals y; the point is left out |

The summary shows the number of features per output and the number of problems. Correct the source file and run Synthesis again.

![Warnings and summary in the Synthesis log](media/log_warnings.png)

### Output layers

Synthesis creates four layers in the group `charted_spatial_records`:

| Layer | Shape types |
|---|---|
| **vertices** | the vertex points of all lines and polygons |
| **pointdata** | `00`, `01`, `51`, `71`, `81`, `91`, the centre points of `06` / `61`, and station setups |
| **polylines** | `00`, `02`, `33`, `52`, `72`, `92`; with *Mirror* also `03`, `06`, `53`, `61`, `73`, `93` |
| **polygons** | `03`, `06`, `53`, `61`, `73`, `93` |

### Attributes

All four layers share these fields:

| Field | Description |
|---|---|
| `ID` | feature number as an integer, e.g. `41` |
| `IDstring` | feature number as entered on the surveying device, e.g. `0041` |
| `code` | code as entered on the surveying device |
| `ID_code` | `IDstring` and `code`, e.g. `0041_VF` |
| `code_ID` | `code` and `IDstring`, e.g. `VF_0041` |
| `shptype` | shape type as an integer |
| `maxH` / `minH` | highest / lowest elevation of the whole feature |
| `maxHtemp` / `minHtemp` | pseudo-dates of `maxH` / `minH` for the [Temporal Controller](#temporal-controller) |
| `originfile` | name of the processed input layer |
| `of_epsg` | EPSG code of the input layer |

**vertices** and **pointdata** also have:

| Field | Description |
|---|---|
| `point-ID` | original ID of the measurement |
| `x`, `y`, `z` | easting, northing, elevation |

Only **pointdata** has:

| Field | Description |
|---|---|
| `shptype_n` | shape type as text, e.g. `height`, `find`, `sample`, `station_setup` |
| `point_prop` | letter and shape type, e.g. `E71` |
| `f_ma/s_me` | find material or sample method, resolved from the letter |
| `find-nr.` / `sample-nr.` | find number / sample number |
| `contin-nr.` | sequence number of the measurement |

| Attributes of `polygons` | Attributes of `pointdata` |
|---|---|
| ![Attributes of a polygon](media/attributes_polygons.png) | ![Attributes of a point](media/attributes_pointdata.png) |

---

## Psyche

Psyche gives existing lines and polygons – CAD plans, digitised 3D models, exports from other GIS projects – the attributes Synthesis generates from point data. The datasets can then be merged and analysed together.

![Psyche dialog](media/psyche_dialog.png)

| Parameter | Meaning |
|---|---|
| `Input_Layer` | line or polygon layer with **Z-values** |
| `ID_Field` | the field with the feature number, alone or together with the code |
| `Identifier_Composition` | how `ID_Field` is built, see below |
| `Code_Field` (optional) | the field with the code, for `'ID'+'Code'` |

| Identifier_Composition | Content of `ID_Field` | Read as |
|---|---|---|
| `'ID'+'Code'` | `1` or `0001`, code in a field of its own | ID `1`, code from `Code_Field` |
| `'ID_Code'` | `1_VF` or `0001_PS` | ID `1`, code `VF` / `PS` |
| `'Code_ID'` | `F7_1` or `F7_0001` | ID `1`, code `F7` |

Codes may contain underscores (`41_VF_2` → ID `41`, code `VF_2`). Features without a valid ID or without Z-values are kept and listed in the log; the attributes that cannot be determined stay empty.

---

## Working with the results

### Temporal Controller

`maxHtemp` and `minHtemp` translate the elevation of a feature into a date. The QGIS Temporal Controller then works as an **elevation slider**: it shows all features whose elevation range includes the selected value.

| `1164-10` | `1165-01` | `1165-03` |
|---|---|---|
| ![Features at 164.9 m](media/temporal_1164-10.png) | ![Features at 165.0 m](media/temporal_1165-01.png) | ![Features at 165.2 m](media/temporal_1165-03.png) |
| 164.90 – 164.99 m | 165.00 – 165.09 m | 165.20 – 165.29 m |

How an elevation becomes a date:

- **Year** = metres + 1000
- **Month** = decimetre: x.00 – x.09 m is January, x.10 – x.19 m is February … x.90 – x.99 m is October
- **Day** = always 1

To switch it on:

1. Double-click the layer, open **Temporal** and tick **Dynamic Temporal Control**.
2. Enter these settings and click **OK**:

| Setting | Value |
|---|---|
| Configuration | Separate Fields for Start and End Date/Time |
| Limits | Include Start, Include End |
| Start field | `minHtemp` |
| End field | `maxHtemp` |

3. Open the **Temporal Controller Panel** (clock icon), choose **Animated Temporal Navigation** and move the slider. If nothing changes, click the blue refresh icon *Set to Full Range*.

![Temporal settings of a layer](media/temporal_settings.png)

### 3D view with Qgis2threejs

All outputs are true 3D data. The plugin **[Qgis2threejs](https://github.com/minorua/Qgis2threejs)** by Minoru Akagi shows them as a rotatable model: install it via **Plugins → Manage and Install Plugins…**, open its viewer and tick `polygons` and `polylines`.

![Excavation in the Qgis2threejs viewer](media/qgis2threejs.jpg)

### CAD export (DXF)

1. Open **Project → Import/Export → Export Project to DXF…** and choose where to save the file.
2. **Symbology mode**: `Symbol Layer Symbology`.
3. **Encoding**: `ISO-8859-1`, or `Big5` if you work with GeoPackage.
4. **Output Layer Attribute** decides on which CAD layer an object ends up: `ID`, `IDstring` or `ID_code` for `polylines` and `polygons`, `shptype_n` for `pointdata`.
5. Tick **Export labels as MTEXT elements** and click **OK**.

| DXF Export in QGIS | The result in AutoCAD |
|---|---|
| ![DXF Export dialog](media/dxf_dialog.png) | ![Exported drawing in AutoCAD](media/dxf_autocad.jpg) |

---

## Inside the models

Both models can be opened and changed in the QGIS Model Designer (right-click → **Edit Model…**). Every step is numbered and commented.

**Synthesis**

![Synthesis in the Model Designer](media/pipeline_synthesis.png)

**Psyche**

![Psyche in the Model Designer](media/pipeline_psyche.png)

---

## About this project

### Origin of the point-ID scheme

The 10-character point-ID string predates AS4QGIS and AS4CAD. It has been in use since the 2010s across eastern Austria for spatial recording, via ArchServ, an aging CAD plugin written by R. Thoma. AS4QGIS and AS4CAD keep the same point-ID string so that field archaeologists do not have to learn a new coding scheme, and so that existing raw survey data stays usable with the current tools. The longer IDs extend it without changing the meaning of any existing ID.

### FOSS

Spatial recording is a routine, everyday task in archaeological fieldwork. It should be accessible to every colleague in the field, not reserved for those whose institution or firm can afford a proprietary software license - the quality of a survey's or excavation's results should not depend on that. AS4QGIS and AS4CAD are released under the MIT license; the source code is open specifically to encourage its distribution and independent further development.

AS4QGIS is an independent project, not affiliated with or endorsed by QGIS.

### Implementation

AS4QGIS was designed and built by the author, an archaeologist, in the QGIS Model Designer. Synthesis 1.2.1 and Psyche 1.1.1 were revised with the help of Claude (Anthropic). Disclosed here in the interest of methodological transparency, as archaeological tools generally should be.

### Related projects

Two other open source tools cover related ground:

- **[survey2gis](https://github.com/survey2gis)** ([survey-tools.org](https://www.survey-tools.org)) - also parses delimited survey text into GIS geometry.
- **[Tachy2GIS](https://tachygis.github.io)** (TachyGIS/T2G) - a live bridge for direct visualization of total-station measurements in QGIS.

---

## License

MIT - see `LICENSE`.

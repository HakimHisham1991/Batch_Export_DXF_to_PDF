# BatchExportPdf

Command-line tool that batch-exports drawings (DXF, SOLIDWORKS drawings and other formats eDrawings can open) to PDF. It drives the eDrawings control and prints each file to the **Microsoft Print to PDF** printer, without needing SOLIDWORKS.

Based on the codestack.net example by Artem Taturevych (see [License](#license-and-credits)), modified so the output is a valid, fit-to-page, black-only PDF.

## What it does

- Opens every matching file in a folder (including subfolders), or a single file.
- Zooms the view to fit the sheet.
- Prints to PDF scaled to fit an A4 landscape page.
- Prints in black and white, so all lines, text and dimensions come out black.
- Saves each PDF under the source file's name with a `.pdf` extension.

## Requirements

- Windows 10 or 11, 64-bit
- [eDrawings](https://www.solidworks.com/support/free-downloads) x64 installed (the free viewer is enough)
- The **Microsoft Print to PDF** printer (built into Windows; enable it under *Windows Features* if it is missing)
- Visual Studio with .NET Framework 4.8 targeting, to build from source

## Build

1. Open `BatchExportPdf.sln` in Visual Studio.
2. Make sure the reference to `eDrawings.Interop.EModelViewControl.dll` points to your eDrawings install. In `BatchExportPdf.vbproj`:

   ```xml
   <HintPath>C:\Program Files\SOLIDWORKS Corp\eDrawings\eDrawings.Interop.EModelViewControl.dll</HintPath>
   ```

   Use an absolute path. A relative path breaks when the project is moved.
3. Build with platform target **x64** (`PlatformTarget` is x64 for the Debug configuration). The interop DLL and the eDrawings control must be the same bitness as the exe.
4. The output is `bin\Debug\ExportPdf.exe`.

## Usage

```
ExportPdf.exe <input> <filter> [outputDir]
```

| Argument | Description |
|---|---|
| `input` | A folder (searched recursively) or a single file |
| `filter` | File pattern such as `*.dxf` or `*.slddrw`. Required, but ignored when `input` is a single file |
| `outputDir` | Optional. Created if it does not exist. If omitted, each PDF is saved next to its source file |

Example:

```
ExportPdf.exe "C:\temp\HAIMER_DXF" "*.dxf" "C:\Users\hakim.hisham\Downloads"
```

Console output lists each file as it is opened and exported. Errors are printed in red.

## How the export is configured

The key settings are in `OnDocumentLoaded` in `Module1.vb`:

```vb
Const PRINTER_NAME As String = "Microsoft Print to PDF"

m_Ctrl.SetPageSetupOptions(EMVPrintOrientation.eLandscape, CInt(PaperKind.A4), 100, 100, 1, AUTO_SOURCE, PRINTER_NAME, 0, 0, 0, 0)

m_Ctrl.ViewOrientation = EMVViewOrientation.eMVOrientationZoomToFit

' Print5(ShowDialog, JobName, Shaded, DraftQuality, Color, PrintType, Scale, OffsetX, OffsetY, PrintAll, FirstPage, LastPage, PrintToFileName)
m_Ctrl.Print5(False, fileName, False, False, False, EMVPrintType.eScaleToFit, 1, 0, 0, True, 1, 1, pdfFilePath)
```

| Setting | Value | Why |
|---|---|---|
| Printer | `Microsoft Print to PDF` | It writes real PDF when printing to a file. Printers such as PDF24 are PostScript-based and produce files with a `.pdf` extension that do not open. |
| Print type | `eScaleToFit` | `eOneToOne` prints at actual size, so large drawings are cut off on A4 and the PDF looks blank. |
| View | `eMVOrientationZoomToFit` | Fits the sheet in the view before printing. |
| Color (5th argument) | `False` | Prints in black and white. |
| Paper and orientation | A4, landscape | Change in `SetPageSetupOptions` if you need another size. |

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| PDFs will not open or are corrupted | The printer is not writing PDF. Use `Microsoft Print to PDF`. Check the file's first bytes: a valid PDF starts with `%PDF-`, while `%!PS-Adobe` means PostScript. |
| PDFs are blank or show only a few line fragments | The drawing is printed at 1:1. Make sure the print type is `eScaleToFit` and the zoom-to-fit line is present. |
| Colored lines or text in the output | `Color` must be `False` in the `Print5` call. |
| Build succeeds but the exe fails to start, or the control does not load | Platform mismatch. Build for x64 and use the x64 eDrawings interop DLL. |
| Console prints `Unable to find FNP security runtime shared object` | This is a harmless FlexNet licensing message from eDrawings. The exports still work. |

## Known limitations

- Pages are always A4 landscape. Portrait drawings are scaled down to fit.
- There is no per-file timeout. If a file never raises the printed or failed event, the batch waits indefinitely.
- Only the first sheet of multi-sheet drawings is exported (`FirstPage` and `LastPage` are both 1).

## License and credits

Original sample: Copyright (C) 2019 [www.codestack.net](https://www.codestack.net/edrawings-api/output/print-to-pdf/). License: https://github.com/codestack-net-dev/solidworks-api-examples/blob/master/LICENSE

Keep the license notice in the source files if you redistribute this code.

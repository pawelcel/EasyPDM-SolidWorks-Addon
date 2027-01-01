# Changelog

All notable changes to EasyPDM for SolidWorks are documented in this file. Until 0.9 the macros
and the drawing sheet were released with EasyPDM itself; see the
[EasyPDM changelog](https://github.com/pawelcel/EasyPDM/blob/main/CHANGELOG.md) for that history.

## [27.1.3]

**In short:** you can send your version of a part or assembly as a candidate beside the valid file, files can keep one name through all revisions, drawings can be items of their own, and Download can fetch just the drawing of a part with its model.

Update: close SOLIDWORKS, unpack the new zip over the old add-in folder and run `install.cmd` again as administrator. The add-in and both macros changed. Update the EasyPDM server to 27.1.3 first; with an older one the add-in works as before, without the functions that need it.

### Added
- **Candidate.** With the new Candidate button pressed, Upload does not replace the item's file: your part or assembly, with its STEP, picture, 3D view, mass, material and components, goes beside it as your candidate, and the project's lead picks in EasyPDM which one becomes valid. It works also while somebody else has the item locked or the item is released. Only the active document is sent, so an assembly's components have to be in EasyPDM already; a drawing is uploaded as before, once the candidate has been picked. Needs EasyPDM 27.1.2 and the Upload macro from this zip.
- **One file name for the life of an item.** When EasyPDM is set to leave the revision out of the CAD file name (Settings → Numbering, from EasyPDM 27.1.2), the part, assembly and drawing files of items created from then on are called `C0005.SLDPRT` in every revision, so assemblies and drawings need no repointing after a new one. STEP and PDF files keep the revision in their name. With an older EasyPDM nothing changes.
- **Drawings as items of their own.** The first Upload of a drawing asks one thing in the browser: whether it becomes a drawing item with a number, revision and status of its own, or goes to a part or an assembly as before. A drawing item is linked to the parts and assemblies shown on any of its sheets. Later uploads go to the same item without asking, and the PDF always goes along. Download offers drawing items too and fetches the models they show. Needs EasyPDM 27.1.2; with an older one drawings are sent as before.
- **Download drawing.** When the item picked for Download has a SOLIDWORKS drawing, the browser offers "Download drawing" beside "Download". The model comes along, because the drawing is empty without it, and the drawing is opened. Needs EasyPDM 27.1.3.

### Changed
- **A drawing of a released item can be uploaded.** Upload asks for a new revision first, as it does for the part itself. Until now the server refused the file.
- **The part a drawing shows is picked beforehand** when the drawing is attached to an item in the browser; another one can be picked instead.
- **A drawing sent again is confirmed** with a message that names the item and the revision.

### Fixed
- **No component is left out of the BOM without a word.** A candidate of an assembly now loads lightweight components first, as an ordinary upload does; without that they were missing from its BOM. Upload also names the components SOLIDWORKS has not loaded, and the files that are linked to the same EasyPDM item and therefore make one line of the BOM, as happens after "Save As" of a linked file. Suppressed components stay out of the BOM as before.
- **Download takes the item's CAD file.** An ordinary attachment of the same revision, such as a certificate in PDF, or the file of another CAD program, could be fetched instead of the SOLIDWORKS file. It is now taken only when the item has no CAD file. Of two CAD files of one revision, the newer one is fetched.

## [26.12.29]

**In short:** the macros show an item's number the way EasyPDM does, with prefix and zeros, also when it is hexadecimal. If you skipped 26.12.28, this version includes it: Download no longer overwrites designs you have changed, and an interrupted upload no longer costs the item its file.

Update: close SOLIDWORKS, unpack the new zip over the old add-in folder and run `install.cmd` again. Both macros changed. The EasyPDM server stays as it is.

### Changed
- **The number as EasyPDM shows it.** The macros' windows and the file property `EasyPDM_ItemNumber` now carry the whole number, e.g. `C0005` or the hexadecimal `E001F`. Before, they gave the plain decimal number: `5`, and `31` for `E001F`. A title block of your own that prints this property shows the prefix and the zeros from the next Upload on.

## [26.12.28]

**In short:** Download no longer overwrites designs you have changed, and an interrupted upload no longer costs the item its file. Updating is recommended for everyone.

Update: close SOLIDWORKS, unpack the new zip over the old add-in folder and run `install.cmd` again. Both macros changed. The EasyPDM server stays as it is; only hexadecimal numbers need EasyPDM 26.12.29.

### Added
- **Hexadecimal item numbers.** Upload and Download recognise files named after a hexadecimal number, e.g. `E001F(Bracket).A.SLDPRT`, which EasyPDM 26.12.29 can give (Settings → Numbering).

### Fixed
- **An interrupted upload keeps the previous file.** Upload deleted the item's CAD file of the same revision, or its drawing, before sending the new one, so a lost connection left the item without a file. It is now deleted only once the new one is on the server. An attachment without a role that happens to have the same name is no longer deleted along with it.
- **Download keeps your changes.** A file in the download folder was judged by its size alone: changed and of another size, it was overwritten without a word; changed and of the same size, it passed for current. Download now compares the content of parts, assemblies and drawings. For files that differ you are asked once per download, and even when you agree your file is kept beside it as `… (mine date time)`; a file that is open or locked stays as it is.

## [26.12.22]

**In short:** after uploading an assembly, every component shows its own 3D model again.

Update: close SOLIDWORKS, unpack the new zip over the old add-in folder and run `install.cmd` again. Only the Upload macro changed. Components that already show the whole assembly get their own 3D view with the next Upload of the assembly together with its components.

### Fixed
- **3D view of an assembly's components.** After uploading an assembly, every component showed the whole assembly in 3D instead of itself, and the upload took very long, because SolidWorks makes the GLB from the active window. Upload now makes each component's document active for that export and then returns to the one you were working in. The next Upload of the assembly with its components replaces the wrong 3D views. ([#4](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/issues/4))

## [26.12.21]

**In short:** the 3D view no longer stays empty when SolidWorks writes a GLB without the model.

Update: close SOLIDWORKS, unpack the new zip over the old add-in folder and run `install.cmd` again. Only the Upload macro changed. An item that already shows an empty 3D view gets a new one with its next Upload.

### Fixed
- **Empty 3D view.** SolidWorks can report a successful GLB export and write a file of a few kilobytes without the model (seen with SolidWorks 2025); Upload sent it, and EasyPDM showed "The 3D model could not be loaded". Upload now looks into the GLB and sends an STL instead when the model is missing or incomplete, and the run log says so. Needs EasyPDM 26.12.6 or later, with `.stl` among the allowed file types if the server has a list. ([#3](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/issues/3))

## [26.12.18.1]

**In short:** a Report button for the open document.

Update: close SOLIDWORKS, unpack the new zip over the old add-in folder and run `install.cmd` again. The macros are the same as in 26.12.18. Update the EasyPDM server to 26.12.18 first.

![The EasyPDM tab in SOLIDWORKS with the new Report button](https://raw.githubusercontent.com/wiki/pawelcel/EasyPDM-SolidWorks-Addon/images/ribbon.png)

### Added
- **Report a problem.** The EasyPDM tab and the document panel have a new **Report** button: it opens the active document's item in the browser with EasyPDM's report form on it, where you say what is wrong and add a photo or a file. Needs EasyPDM 26.12.18; an older server shows just the item. Only the add-in changed, the macros did not.

## [26.12.18]

**In short:** a Folder button chooses once where downloaded and uploaded files go, and downloads can no longer be written outside that folder.

Update: unpack the new zip over the old add-in folder and run `install.cmd` again (SOLIDWORKS closed), then use the new `EasyPDMUpload.swp` and `EasyPDMDownload.swp` from the zip — both macros changed. Update the EasyPDM server to 26.12.17 too.

![The EasyPDM tab in SOLIDWORKS with the new Folder button](https://raw.githubusercontent.com/wiki/pawelcel/EasyPDM-SolidWorks-Addon/images/ribbon.png)

### Security
- **Downloads stay in the download folder.** The Download macro joined the file name the server sent to the download folder as it came; a name with a path in it (`..\..\Desktop\x.sldprt`, `C:\x.sldprt`), stored by an older EasyPDM server, would have been written outside that folder. Only the name's last part is used now, without `:`; a name with nothing usable left is skipped with a message. Needs the new `EasyPDMDownload.swp`.

### Added
- **A Folder button.** The add-in's new Folder command picks the folder downloaded and uploaded files go to, once; Upload and Download use it without asking for a folder on every run, and ask only while none is set (the first run, or a macro used without the add-in). A drive's root (`D:\`) chosen in the macros' own prompt is no longer refused and asked for again each time.

## [26.12.7]

The first release numbered by date — year.month.day of the release, as EasyPDM and the other add-ons are since December 2026. It follows 0.9.2.

**In short:** Upload now sends a light 3D model with the STEP, which EasyPDM shows as a model to turn in the item panel.

Update: close SOLIDWORKS, unpack the new zip over the old folder and run `install.cmd` as administrator again. The 3D view needs [EasyPDM 26.12.1](https://github.com/pawelcel/EasyPDM/releases/tag/v26.12.1) or later (the STL fallback [26.12.6](https://github.com/pawelcel/EasyPDM/releases/tag/v26.12.6)); on a server with a list of allowed file types, add `.glb` and `.stl` to it.

### Added
- **A model to turn in 3D in EasyPDM.** Next to the STEP and the picture, Upload sends a light 3D model: SolidWorks' own Extended Reality export (.glb, SolidWorks 2019 and later, Draco-compressed in newer versions, which EasyPDM decodes), or an STL when that export is not available, which the server converts. A refused or failed export only leaves the item without the 3D view; the run log (`%TEMP%\EasyPDM_macro.log`, lines starting "3D view:") says why. Tried on a live SolidWorks with a part and an assembly (Draco-compressed GLB); the STL fallback has not met a SolidWorks that needed it yet.

## [0.9.2]

**In short:** the target folder of Download and Upload no longer nests a new subfolder on every run.

Update: close SOLIDWORKS, unpack the new zip over the old folder and run `install.cmd` as administrator again.

### Fixed
- **Nested target folders.** A target folder typed as a bare name (e.g. `test`) was taken relative to the current SolidWorks folder, which is the folder last downloaded into, so every Download or Upload added another level (`D:\Documents\test\test\test…`). Both macros now ask for a full path (`D:\…` or `\\server\…`) and no longer offer a relative one remembered by an older version. ([#1](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/issues/1))

## [0.9.1]

**In short:** assembly drawings get a parts list, and their balloons follow it. Upload draws the assembly's direct components as a table above the processes table, numbered by their position in the structure in EasyPDM, and sets the drawing's balloons to the same numbers. Needs [EasyPDM 0.9.4](https://github.com/pawelcel/EasyPDM/releases/tag/v0.9.4) or later.

![An assembly drawing in SOLIDWORKS: the parts list above the title block, balloons numbered from it](https://raw.githubusercontent.com/pawelcel/EasyPDM-SolidWorks-Addon/v0.9.1/docs/images/drawing-parts-list.png)

Update: close SOLIDWORKS, unpack the new zip and both new `.swp` macros over the old folder and run `install.cmd` as administrator again.

### Added
- **Parts list on assembly drawings.** On the first sheet of an assembly's drawing, Upload builds a parts list above the processes table, as EasyPDM for FreeCAD 0.9.9 does: number, drawing number (with the name's translations under it), manufacturer / standard, order numbers and quantity of each direct component, numbered by its position in the assembly's structure in EasyPDM, 156 mm wide against the frame's right edge, continued in a column to the left when it would reach the revisions table or the top of the frame. Needs EasyPDM 0.9.4 or later.
- **Balloons numbered from the parts list.** Every balloon on the drawing gets the number of the component it is attached to (through the component's EasyPDM item), so the balloons, the list and the structure in EasyPDM agree; a balloon on something not on the list keeps its text. The number becomes the balloon's own text (as "Balloon text: Text" in its properties), so the balloon keeps its place, leader, style and size.

## [0.9.0]

**In short:** the first release of EasyPDM for SolidWorks on its own, and the first with an add-in. An EasyPDM tab in the CommandManager with Upload, Download, Lock and Log in/out; a document panel in the Task Pane with the item's record, revision, status and lock, and for an assembly the tree of its components marked current or outdated; an Upload that refuses work built on outdated files; signing in through the browser, so SOLIDWORKS never sees your password; English, Polish and German, following SOLIDWORKS' language.

![The EasyPDM tab in SOLIDWORKS: Upload, Download, Lock (pressed: you hold the lock) and Log in/out (pressed: signed in)](https://raw.githubusercontent.com/pawelcel/EasyPDM-SolidWorks-Addon/v0.9.0/docs/images/ribbon.png)

![A part with the EasyPDM document panel in the Task Pane: its record, revision, status and who holds the lock](https://raw.githubusercontent.com/pawelcel/EasyPDM-SolidWorks-Addon/v0.9.0/docs/images/panel-part.png)

![The document panel for an assembly not uploaded yet: its component, twice, is the newest file in EasyPDM](https://raw.githubusercontent.com/pawelcel/EasyPDM-SolidWorks-Addon/v0.9.0/docs/images/panel-assembly-closeup.png)

**Install** (Windows, SOLIDWORKS 2024 SP5 tested; needs an [EasyPDM 0.9](https://github.com/pawelcel/EasyPDM/releases) server):

1. Download `EasyPDM_SolidWorks_Addin_v0.9.0.zip` and the two compiled macros `EasyPDMUpload.swp` and `EasyPDMDownload.swp` below.
2. Unpack the zip into a folder that stays (for example `C:\EasyPDM\SolidWorks`) and put both `.swp` files into the same folder.
3. Close SOLIDWORKS, right-click `install.cmd` → **Run as administrator**.
4. Start SOLIDWORKS: the **EasyPDM** tab appears for parts, assemblies and drawings (other Windows users tick EasyPDM under Tools → Add-Ins). **Log in/out** signs you in through the browser.

Updating from a test build: close SOLIDWORKS, replace the files in the same folder and run `install.cmd` again. `uninstall.cmd` (as administrator) removes the add-in.

The EasyPDM drawing sheet formats and templates are not attached; take them from [`templates/` at this release](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/tree/v0.9.0/templates). Until now the SolidWorks macros and sheets were released with EasyPDM itself, up to [EasyPDM 0.9.0](https://github.com/pawelcel/EasyPDM/blob/main/CHANGELOG.md).

### Added
- **The EasyPDM add-in**: an EasyPDM tab in the CommandManager for parts, assemblies and drawings, and a Tools → EasyPDM menu. Upload, Download and Log in/out run the EasyPDM macros, compiled next to the add-in, so they behave exactly like the macros; the add-in finds the macro's module by itself, whatever it was named when the macro was compiled.
- **Document panel** in the Task Pane: who is signed in and where, the active document's item (record, name, revision, status, who holds the lock) with Refresh, Open in browser, Lock / Release, Upload and Log in / Log out, and for an assembly the tree of its components marked ✓ newest, • changed here, – not in EasyPDM yet or ⚠ newer file in EasyPDM, with who uploaded it and when. It follows the active document and asks the server in the background.
- **Lock** and **Log in/out**, one button each: Lock is pressed while you hold the lock and greyed out for a released item or someone else's lock; Log in/out is pressed while you are signed in.
- **Upload refuses work built on outdated files**: when the document or one of its components has a newer file in EasyPDM (a new revision, or the same revision uploaded again), Upload lists them with who uploaded the newer file and when, instead of sending. Needs an EasyPDM 0.9 server.
- **Version stamp on every upload.** The Upload macro writes a new `EasyPDM_ContentVersion` custom property into the part or assembly before sending it, so EasyPDM recognises the file also after SOLIDWORKS saves it again unchanged. For files the macro copies into EasyPDM's shared storage the server keeps the stamp from the next EasyPDM release; until then those files are recognised by their content and revision.
- **Signing in through the browser everywhere**: when the login is missing or expired, Upload and Download (from the add-in or as macros) open the browser sign-in instead of asking for a login and password. The password login remains only for EasyPDM servers before 0.9.
- English, Polish and German, in SOLIDWORKS' own language (English when "Use English language menus" is ticked); the macros follow it too instead of the Windows display language.
- The add-in writes what it asked the server and decided to `%TEMP%\EasyPDM_addin.log`, beside the macros' logs.
- **A repository of its own**, moved out of EasyPDM (`EasyPDM.SolidWorks/`) with its history.

### Fixed
- **Signing in through the browser left the macros logged out** (the macros of EasyPDM 0.9.0). They talked to the server through WinINet, whose cookie jar, shared with Internet Explorer, kept the cookie of an earlier password login and sent it beside the new token; the server took the old, revoked one. They now use WinHTTP (`MSXML2.ServerXMLHTTP.6.0`), which has no shared jar and no cache.
- **Log in on a server before 0.9** said the login failed; it now says the server is too old for the browser sign-in.

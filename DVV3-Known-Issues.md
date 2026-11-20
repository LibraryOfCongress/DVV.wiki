# DVV3 Known Issues
## Version 3.0.0

### Known issues: 

1. DVV 3.0.0 will not display section labels in the issue list pane for batches where the MODS XML is encoded as "MODS" in uppercase. This case-sensitivity issue will be fixed in the next release. Please use DVV 2.3.1 for batches that have section labels.
 
1. PDF rendering. While not required to view a preview of PDF files in DVV3, a separate PDF viewer is required for zooming, selecting text, and other advanced manipulation of PDFs. A new embedded PDF viewer will be added in the next release. 

1. Page selector controls cause the DVV to revert back to the TIFF format when navigating between pages of an issue. When viewing the JP2, PDF, or OCR tab of a page, selecting the right and left page arrows or page number drop-down selector takes the user to the TIFF format of that page rather than retain the current tab's format. This is fixed in the next release. 
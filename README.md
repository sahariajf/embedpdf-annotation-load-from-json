# Fix: Save & Load PDF Annotations as JSON in @embedpdf/react-pdf-viewer

A working solution for extracting, saving, and loading PDF annotations using a database, bypassing the library's native limitations and frequent crashes.

## The Core Problem

If you are building an app with `@embedpdf/react-pdf-viewer`, you quickly realize a massive limitation: There is no built-in system to export or import annotations as JSON data. This leads to three major headaches:

1. **Server Bloat:** The library expects you to save the entire modified PDF file to your server every time a user makes a single highlight. This eats up massive amounts of storage space and bandwidth.
2. **The Import Crash:** If you attempt to extract the annotation data and feed it back into the viewer using bulk load/import methods, the viewer crashes every time with the error: `Cannot read properties of undefined (reading 'pageIndex')`
3. **Silent Failures:** Trying to inject annotations inside standard `onReady` or `onDocumentLoad` events results in the annotations disappearing into the void because the physical pages haven't rendered yet.

## The Solution: Re-create, Don't Import

Since trying to natively "load" annotations crashes the viewer, the solution is to manually re-create them. Instead of saving the whole PDF:

1. Extract the raw annotation coordinates (JSON) and save only that to your database.
2. Serve the original, unmodified, lightweight PDF to the user.
3. Wait for the `scroll.onLayoutReady` event so the pages actually exist in the DOM.
4. Loop through your database records and manually redraw them onto the PDF using `annotationApi.createAnnotation()`.

## Working Code Example

Below is the complete, working React component that bypasses the bugs and safely re-creates database records on top of your PDF.

```jsx
import { useRef, useCallback } from "react";
import { PDFViewer } from "@embedpdf/react-pdf-viewer";

export default function PDFAnnotationViewer({ fileUrl }) {
  const viewerRef = useRef(null);
  const annotationsLoadedRef = useRef(false); // Prevents infinite loops

  const handleReady = useCallback(async () => {
    const container = viewerRef.current?.container;
    if (!container) return;

    const registry = await container.registry;
    const scroll = registry.getPlugin("scroll")?.provides();
    const annotationApi = registry.getPlugin("annotation")?.provides();

    if (scroll && annotationApi) {
      // FIX 1: Wait for the physical layout to be painted before injecting
      scroll.onLayoutReady(async (event) => {
        // Ensure this only runs once on initial load
        if (event.isInitial && !annotationsLoadedRef.current) {
          // 1. Fetch your JSON from your backend/database
          // Example: const mySavedAnnotations = await fetchMyAnnotationsFromDB()
          const mySavedAnnotations = []; // Replace with your fetch logic

          if (mySavedAnnotations && mySavedAnnotations.length > 0) {
            // 2. Loop through and RE-CREATE manually to bypass import crashes
            for (const dbRecord of mySavedAnnotations) {
              try {
                // Ensure double-stringified JSON is parsed safely
                let parsed = dbRecord.rects;
                while (typeof parsed === 'string') {
                  parsed = JSON.parse(parsed);
                }

                if (parsed && typeof parsed === 'object') {
                  // FIX 2: Extract pageIndex and pass it as the FIRST argument
                  const pageIdx = Number(dbRecord.pageIndex);
                  
                  // Re-create the annotation programmatically
                  annotationApi.createAnnotation(pageIdx, parsed);
                }
              } catch (err) {
                console.warn("Skipped invalid annotation:", err);
              }
            }
          }
          annotationsLoadedRef.current = true;
        }
      });

      // (Your standard save/delete listeners go here)
    }
  }, []);

  return (
    <PDFViewer
      ref={viewerRef}
      config={{ src: fileUrl }}
      style={{ width: "100%", height: "800px" }}
      onReady={handleReady}
    />
  );
}
```
## 🗄️ Database Structure Note

To make this work, when you extract the annotation data to save to your server, ensure your database schema stores at least these two fields:

* `pageIndex` (Integer)
* `rects` / `annotationData` (JSON or Stringified JSON containing the coordinates/text)

# Migrate Chrome Extension to TypeScript

This plan organizes your Chrome Extension project to use TypeScript cleanly and efficiently. It sets up `tsc` (TypeScript compiler) to build your files from a `src` directory into a `dist` directory, which your extension will then load.

## Resumen
Se sigue cargando la extensión desde el directorio chrome-extension/ con el manifest.json ahí mismo. El html 
apunta a dist/popup.js que es el archivo compilado de popup.ts.

## Proposed Changes

### Configuration Updates

#### [MODIFY] package.json
- Add npm scripts to make it easy to compile your TypeScript code.
- We will add `"build": "tsc"` and `"watch": "tsc -w"` to your `package.json`.

### File Structure Cleanup

#### [NEW] src/popup.ts
- Move your root `popup.ts` into the `src/` directory. This aligns with your `tsconfig.json` which expects source files in `./src`.

#### [MODIFY] hello.html
- Move `src/hello.html` to the root directory so `manifest.json` can find it (it currently expects `hello.html` in the root).
- Update the `<script>` tag inside `hello.html` to point to `dist/popup.js` (the compiled output) instead of `popup.js`.

#### [DELETE] popup.js
- Remove the stray JavaScript file in the root.

#### [DELETE] src/popup.js
- Remove the stray JavaScript file in the source folder. All JavaScript will be generated inside the `dist/` folder by TypeScript.

#### [DELETE] popup.ts
- We will move this to `src/popup.ts` as described above.

## Verification Plan

### Automated/Manual Verification
- Run `npm run build` (or `tsc`) to ensure it successfully generates `dist/popup.js`.
- Provide instructions on how to load the unpacked extension in Google Chrome (`chrome://extensions/`) to verify the popup works and the script executes correctly without errors.

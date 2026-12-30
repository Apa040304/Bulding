AURELIA HEIGHTS — SIGNATURE INTERIORS

Hostinger: Upload and extract this ZIP directly into the assigned subdomain document root. Back up previous index.html, and ensure the new index.html is at the root, not inside a parent folder. Open the subdomain and use Ctrl+F5. No build step or server dependencies.

INTERACTIVE FEATURES
- Tower: drag to rotate, select floors and units; above floors lift away to reveal the cutaway.
- Inside: use room list, floor plan or connected-space controls.
- Auto adjusts camera FOV by room type; 0.8x is wide, 1x normal. Drag to inspect and use WASD/arrows to walk. Reset restores room entry framing.
- Design photo shows the original embedded reference without cropping. Live furniture and materials are modeled after these concept images.
- Embedded living-room AI concept panorama can be rotated manually or automatically.

DEMO NOTES
3D rooms are interpretations, not exact scans or measured building plans; size, layout and sample inventory are illustrative. Door transitions switch between room scenes. No actual full-motion cinematic video or additional panoramic assets are included. Requires WebGL. Enquiry remains a demo workflow. JS syntax and room construction verified; browser WebGL render not tested.

AURELIA AR EXPERIENCE — NEW
===========================
Upload all files in this archive (including the ar/ folder and hidden .htaccess)
to the same document root as index.html. If you already have a custom .htaccess,
merge the new MIME and Permissions-Policy directives rather than replacing your
existing rewrite/security rules. Enable valid SSL/HTTPS in Hostinger. Clear the
site cache, then open the real HTTPS URL (not a local file or embedded iframe).
No build step, API key, paid AR API, CDN, or custom app is required.

ENTRY POINTS
- Hero: View building in AR.
- Select a residence in Floor Plans: View flat in AR. Models map to the selected
  unit's 2 BHK, 3 BHK, 4 BHK or sky-villa concept layout.
- Walkthrough sidebar: Place furniture in AR. Choose sofa, bed, lounge chair,
  or coffee table.
- The desktop/unsupported-device fallback is an interactive 3D preview with
  rotation, zoom and GLB download. This is not camera AR.

MOBILE
- Android: compatible browsers with immersive WebXR hit testing can use Start
  camera AR. Allow camera permission, slowly scan a flat surface and tap to
  place. In WebXR, rotate/resize/reposition controls are available when the
  device supports DOM overlay; otherwise use the device's native exit control.
- Android native fallback: Open in Android AR invokes Google Scene Viewer
  (Google app + compatible ARCore / Google Play Services for AR). It can fall
  back to 3D on unsupported phones.
- iPhone/iPad: open in Safari and use Open in Apple AR to launch Quick Look
  using the corresponding packaged USDZ file. Availability depends on device
  and OS. Native viewers supply their own placement and manipulation controls.
- All AR assets are static local files. Camera permission and tracking are
  managed by the browser/native viewer, not a custom camera-upload service.
- AR models use simplified color/material geometry. Building and floor plans
  are tabletop miniatures from the original Three.js architecture. Furniture
  uses stand-alone design-matching models with estimated life-size dimensions.
  These are not measured architectural or manufactured-product models.

VALIDATION AND DEVICE ACCEPTANCE
- JavaScript syntax checked; original inline scripts preserved except for the
  AR-selection getter and new flat button. Nine GLB files checked for geometry,
  material, index integrity, and imported into Blender. Nine USDZ packages
  checked for uncompressed ZIP structure, 64-byte alignment, CRC, and scene
  records. USDZ contains USDA scenes; actual iOS Quick Look rendering is not
  verified. 
- UI selection, GLB loading, native launch URLs, and WebXR hit-test placement /
  rotate / scale / reposition / session end were checked with mocked browser/XR
  APIs. Full browser WebGL rendering could not be tested in this environment.
- Before client delivery, on a physical ARCore Android phone over HTTPS,
  test each AR mode and return to the website. On a compatible iPhone/iPad
  in Safari, test each USDZ model in Quick Look. Confirm placement, scale,
  camera permission, model rendering and close/reopen. Desktop: verify the
  existing tower, floor selection, walkthrough, gallery, and AR preview.
- Required server response types: .glb = model/gltf-binary;
  .usdz = model/vnd.usdz+zip. Example directives are included.

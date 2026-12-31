HDRI ENVIRONMENT FILE
=====================

The game loads its sky + reflections from the .hdr file in this folder:

    night-highway.hdr    (bundled late-evening sunset HDRI,
                          from the three.js example assets)

TO USE YOUR OWN .HDR FILE
-------------------------
1. Copy your .hdr file into this "environment" folder.
2. Open ../index.html and change the HDRI_URL setting near the
   top of the script, e.g.:

       const HDRI_URL = 'environment/my-night.hdr';

That one image is used for BOTH the sky background and the
environment lighting (image-based reflections on the cars).

Note: serve this project with a web server (e.g.
`python3 -m http.server`) — browsers refuse to read local files
when the page is opened directly via file://.

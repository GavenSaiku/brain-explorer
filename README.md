# 3D brain explorer

Open `index.html` in a WebGL-enabled browser. Three.js is bundled into the file, so the explorer can run offline. The preview image is `brain-preview.png`.

## Add to Substack

1. Upload `index.html` to a public static host and open its HTTPS URL to check the live view.
2. Insert `brain-preview.png` in your post and add a link labeled **Explore the interactive 3D brain** to the hosted URL.
3. Check the link in the post preview.

Substack's post editor [does not accept custom HTML or iframes](https://support.substack.com/hc/en-us/articles/360037463152-Can-I-edit-the-CSS-or-HTML-on-Substack). Readers open the interactive view from the link.

## Data and controls

Drag to rotate. Hover over a region for an estimate or tap to select it. The region buttons also work with the keyboard. **Separate regions** exposes the structures below the cortex.

The [2009 study](https://pubmed.ncbi.nlm.nih.gov/19226510/) reported 16.34 billion cortical neurons, 69.03 billion cerebellar neurons and 0.69 billion in the remaining structures. The 3D view uses FreeSurfer fsaverage5 pial surfaces distributed by Nilearn and the MNI Structural and Harvard–Oxford atlases distributed by FSL. The templates are overlaid in approximate standard-space alignment. The remainder is shown through representative structures. The tool applies 7,000 incoming connections per neuron, FP16 weights and two FP32 activation buffers to every region. Selecting a different address size changes RAM. Compute is one multiply plus one add per incoming connection at 20 full updates per second.

Three.js 0.160.1 is distributed under the MIT license. See `THREE-LICENSE.txt`.

# Changed from the plan

None. Implemented the artifact as a single `index.html` with inline CSS and vanilla JavaScript, without dependencies or a build step. All six campaigns execute synchronously on load using mulberry32 and a fixed seed. Individual reruns and the run-all control use fresh Date.now()-based seeds and animate the computed trace rows. Reduced-motion preferences are respected.

The six deliberately buggy functions cover integer increment and absolute value, array sum and sort, and string echo and encoding/decoding. Generators produce integers with large magnitudes, arrays of 18–34 entries, and strings of 35–60 characters. These concrete toy functions and seed inputs fill in the examples left unspecified by the plan. Every random trial and shrink check is retained, with trial histories expandable in each card. Minimality is explicitly scoped to the available shrinking strategies.

Validation: executed the actual inline script in a Node VM with a minimal DOM harness. Initial state produced six campaigns and 142 trace rows, with counterexamples 17, -9, [0], [9,9], "!", and a two-space string. Verified strict size reduction, failing properties, accepted/rejected trace correctness, and no remaining single-element deletion or toward-zero integer reduction at the final examples. Tested 600 individual reruns and the run-all interaction. Checked rendered card markup, size attributes, meaningful initial HTML text, and absence of local asset references or runtime network calls.

# Could not do

None.

# Omitted for lack of a service

None. The experiment runs entirely in the browser and requires no external service or generated images.

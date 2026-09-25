FlowMap
=======

.. raw:: html

   <section class="flowmap-hero">
     <p class="flowmap-kicker">Single-cell RNA velocity geometry</p>
     <p class="flowmap-lede">
       FlowMap embeds single-cell gene expression and RNA velocity data into a
       smooth low-dimensional geometry where cell-state flow can be visualized,
       compared, and analyzed.
     </p>
     <p>
       Hu, J., Singh, H., Das, J., Pinello, L., and Ma, R. (2026).
       <a href="https://www.biorxiv.org/content/10.64898/2026.09.21.753192v1">FlowMap: Geometry Dynamics Consistent Embedding of RNA Velocity for Interpretable Cellular Trajectories</a>.
       <em>bioRxiv preprint</em>.
       DOI: <a href="https://doi.org/10.64898/2026.09.21.753192">10.64898/2026.09.21.753192</a>.
     </p>
     <div class="flowmap-actions">
       <a href="installation.html">Install</a>
       <a href="tutorials/index.html">Tutorials</a>
     </div>
   </section>

.. figure:: _static/figures/fig2.png
   :alt: FlowMap overview schematic
   :class: flowmap-main-figure

   FlowMap integrates single-cell expression and RNA velocity, fits smooth
   manifold geometry, maps vector fields into embedding space, and supports
   downstream dynamical analysis.

.. raw:: html

   <section class="flowmap-capabilities">
     <div>
       <h2>Embed flow</h2>
       <p>Construct embeddings that respect both cell-state similarity and velocity direction.</p>
     </div>
     <div>
       <h2>Map velocity</h2>
       <p>Use splines and Jacobians to project high-dimensional dynamics into embedding space.</p>
     </div>
     <div>
       <h2>Analyze geometry</h2>
       <p>Study trajectories, fixed points, curvature, and gene-level gradients.</p>
     </div>
   </section>

.. toctree::
   :maxdepth: 2
   :hidden:

   introduction
   installation
   tutorials/index
   api
   references

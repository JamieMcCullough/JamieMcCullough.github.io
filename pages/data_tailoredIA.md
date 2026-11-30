---
layout: page
#title:  "Tailored intrinsic-alignment priors to galaxy demographics for next-generation weak lensing"
teaser: "<h3>Leverage astrophysical information about galaxies to learn their dynamics</h3>Galaxies align with each other locally due to their neighbors exerting tidal forces. Using direct measurements of this effect, we can estimate its impact on cosmological surveys."
header:
    title: "<h6 style='color:white;font-size:2rem;'>Tailored intrinsic alignment priors<br>to galaxy demographics<h6>"
    background-color: "#212a8b;"
    image_fullwidth: "galaxy_cluster_macs.jpg"
    caption: "NASA, ESA, and S. Rodney (JHU) and the FrontierSN team; T. Treu (UCLA), P. Kelly (UC Berkeley), and the GLASS team; J. Lotz (STScI) and the Frontier Fields team; M. Postman (STScI) and the CLASH team; and Z. Levay (STScI)"
    caption_url: https://commons.wikimedia.org/wiki/File:Galaxy_Cluster_MACS_J1149.6%2B2223_and_Supernova_Refsdal.jpg

sidebar_mod: left
permalink: "/data/tailoredIA/"
---
<script src='https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.4/MathJax.js?config=default'></script>
<style>.circular--square { border-radius: 50%; display: block; margin-left: auto; margin-right: auto;}</style>
### McCullough, Siegel, Amon, <em>et al.</em> 2026
## Abstract

The intrinsic alignment (IA) of galaxies is a major systematic limiting the precision of weak gravitational lensing cosmology. Although direct IA measurements now span increasingly diverse galaxy populations and reveal strong dependence on physical properties, cosmological analyses have typically adopted broad, survey-wide priors that do not reflect the demographics of the galaxies being analyzed. We propose an <mark>empirical approach to tailor the IA prior to the lensing galaxy sample according to their overlap with a library of existing direct measurements across a flexible number of astrophysical properties</mark> (in this work, stellar mass and specific star-formation rate). The method explicitly accounts for incomplete observational coverage, retaining broad priors for populations that lack direct calibration, and naturally extends to future measurements and different IA models. We demonstrate the framework using existing direct IA measurements interpreted with the nonlinear alignment (NLA) model to derive priors for selections of galaxies in the Dark Energy Survey COSMOS deep field. We incorporate the method into infrastructure used for photometric redshift calibration (SOMPZ), providing a pathway toward jointly informed redshift and IA calibration in future surveys. We find that approximately one-third of the full and blue source samples, but more than half of the red sample, falls outside the effective coverage of existing direct IA measurements – owing to sparse measurements at low stellar mass. Our approach enables empirical IA priors tailored to individual source samples and offers a practical tool for <mark>guiding future direct measurements</mark> and <mark>optimizing weak-lensing galaxy selection</mark>.

<!--The intrinsic alignment of galaxies remains a dominant systematic limiting the cosmological precision for weak gravitational lensing. While direct measurements of intrinsic alignments have expanded rapidly across diverse galaxy populations, cosmological analyses have typically adopted broad, survey-wide priors that do not reflect the physical properties of the galaxies being analyzed. We propose an <mark>empirical approach that leverages these direct measurements to tailor the prior on alignment to the demographics of the galaxies observed</mark> on alignment-essential axes (e.g., stellar mass and specific star-formation rate). Our method is conservative, adopting a flat prior where there are gaps in direct measurements, and agnostic to the underlying intrinsic-alignment model -- naturally accommodating future measurements and model developments as the observational library expands. We demonstrate the framework using existing direct measurements fit to the nonlinear alignment model to calibrate selections of galaxies in the Dark Energy Survey COSMOS deep field. We also showcase its simple integration with existing photometric redshift calibration infrastructure, thereby enabling the <mark>joint inference of redshift distributions and intrinsic alignment priors</mark> in future surveys. Beyond informing priors, this method enables a direct route for <mark>constructing and optimizing source samples</mark> with <mark>well-understood intrinsic alignment properties</mark> for weak-lensing surveys.-->

<img src="{{site.urlimg}}tailored_ia_summary.png" class="center" height=auto width=700px>

## Available data products
- Read the <strong>paper</strong>: <a href="https://arxiv.org/abs/2611.36460">arxiv</a>, <a href="">journal (TBA)</a>
- Read the previous direct measurements paper using DESI Y1:<br><a href="">_Siegel, McCullough, et al. (2025)_</a>
- To access the DESI $$w_{g+}$$ measurements for the sSFR and stellar mass splits in this work:<br>

<p style="text-align:center"><a class="radius button small" href="https://github.com/jmccull/jmccull.github.io/blob/main/dataproducts_tailoredIA/"><strong>Download FITS</strong> ›</a></p><br>   

## Major Collaborators
<div class="row t30">
  <div class="medium-4 columns b15">
        <img src="https://img1.wsimg.com/isteam/ip/2ade8e35-e5ea-4528-9ea9-a89813d0f72f/jared_2.jpg/:/cr=t:1.6%25,l:10.73%25,w:80.65%25,h:60.48%25/rs=w:365,h:365,cg:true,m" alt="" height=auto width=200px class="circular--square">
        <p style="text-align:center"><a href="https://jaredcsiegel.github.io/">Jared Siegel</a></p>
    </div><!-- /.medium-12.columns -->
  
    <div class="medium-4 columns b15">
        <img src="https://web.astro.princeton.edu/sites/g/files/toruqf1486/files/styles/3x4_750w_1000h/public/2023-10/alex.jpg?raw=true" alt="" height=200px width=180px class="circular--square">
        <p style="text-align:center"><a href="https://alexandraamon.com/">Alexandra Amon</a></p>
    </div><!-- /.medium-12.columns -->

    <div class="medium-4 columns b15">
        <img src="https://profiles.ucl.ac.uk/39879-benjamin-joachimi/thumbnail" alt="" height=auto width=200px class="circular--square">
        <p style="text-align:center"><a href="http://www.star.ucl.ac.uk/~joachimi/">Benjamin Joachimi</a></p>
    </div><!-- /.medium-12.columns -->
</div><!-- /.row -->

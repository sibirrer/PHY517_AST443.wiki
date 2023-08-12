# Your own archival proposal

The final lab is the full process for an observational astronomer:  you will write a project proposal, we will hold a Time Allocation Committee to rank all proposals, and your group will conduct your top-ranked project.  Because of Covid, we will only write archival proposals, in which you apply to analyze data that already exists in various data archives. These are actually quite common; there are a number of possibilities to apply for grant funding for archival research.

### An incomplete list of telescope archives

* [Hubble Legacy Archive](https://hla.stsci.edu/) - images from the Hubble telescope, nice interface
* [MAST](https://archive.stsci.edu/) - data from UV, optical, and infrared space telescopes; some High-Level Science Products; PanSTARRS
* [ESO](http://archive.eso.org/cms.html) - data from ESO telescopes, including the VLT
* [NOAO](https://astroarchive.noirlab.edu/) - data from NOAO telescopes; older site [here](http://archive1.dm.noao.edu/)
* [KOA](https://www2.keck.hawaii.edu/koa/public/koa.php) - some data taken with Keck telescopes
* [Gemini](https://archive.gemini.edu/searchform)
* [CFHT](https://www.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/search/?collection=CFHT&noexec=true)
* [telarchive](https://pypi.org/project/telarchive/) - python tool to query a number of these archives at one

### An incomplete list of sky surveys

* [SDSS](http://skyserver.sdss.org/dr16/en/home.aspx) - imaging and spectroscopy of the northern extragalactic sky
* [PanSTARRS](https://panstarrs.stsci.edu/) - imaging of everything at <img src="https://render.githubusercontent.com/render/math?math=\delta > -30^{\circ}">
* [Dark Energy Survey](https://des.ncsa.illinois.edu/home) - imaging of 5000 sq. deg. of southern extragalactic sky
* [2MASS](https://irsa.ipac.caltech.edu/Missions/2mass.html) - infrared all-sky survey
* [Gaia](https://gea.esac.esa.int/archive/) - astrometry and photometry for 1.8 billion stars, all-sky
* [TESS](https://archive.stsci.edu/missions-and-data/tess) - lightcurves of 200,000 stars, all-sky
* [OGLE](http://ogle.astrouw.edu.pl/ogle4/ews/ews.html) - lightcurves of stars in Galactic bulge and Magellanic Clouds
* [LIGO](https://www.gw-openscience.org/GWTC-2/) - Gravitational Wave events

### General databases

* [SIMBAD](http://simbad.u-strasbg.fr/simbad/) - mainly galactic
* [NED](https://ned.ipac.caltech.edu/) - NASA/IPAC Extragalactic Database

### Proposal Writing

Come up with an idea for a project.  Your aim needs to be to **measure** something, not just to make a pretty image or plot.  You can re-create "classic" measurements with updated data, or come up with your own ideas, or something in between.  Some possible examples:
* Determine the Hubble constant by identifying galaxies with direct distance measurements, downloading spectroscopic data for them to measure their redshifts.
* Measure the rotation curve of a spiral galaxy, estimate its stellar mass, and compare the two.

To fulfill the SBU Physics lab requirements, the project has to be distinct from Labs 1 and 2.  Your proposal has to be distinct from your lab-mates, so be sure to check with them.  They will automatically be Co-Investigators on your proposal.

The two main parts of the proposal are:
* Scientific Justification:  explain why your project is interesting - this is where you have to "sell" your idea to the reviewers.  If you are repeating a "classic" experiment, explain its importance for astronomy.  In this section, clearly explain what literature results you will compare your measurement to.
* Technical Justification:  be **very** specific about your plans to acquire and analyze the data.  Include calculations to show that your data have enough signal-to-noise for your measurement. E.g. identify the list of RR Lyrae stars you will work with.  Explain how you will measure the period, and the luminosity.  Look up the Gaia measurement uncertainties as function of magnitude, and estimate for how many of your RR Lyrae stars you will be able to measure the distance.

<!--Figure out the technical aspects of your project.  When is your target observable? What filter or grating do you need?  What should the exposure times be?  Use your experience from Labs 1 and 2, and the manuals of the instruments as guides.-->

% Use the latex template provided below to write your proposal. 

### LaTeX template

You have to use the following LaTeX template, which is adapted from the NOAO proposal template.  Pay attention to the comments in the tex file, too! 
 
[LaTeX template file](https://github.com/anjavdl/PHY517_AST443/blob/master/proposals/proposal_template_archival.tex)  
[LaTeX style file](https://github.com/anjavdl/PHY517_AST443/blob/master/proposals/nprop30.sty)  
[Reference file for template](https://github.com/anjavdl/PHY517_AST443/blob/master/proposals/proposal_refs.bib)  
[Figure for template](https://github.com/anjavdl/PHY517_AST443/blob/master/proposals/figure1a.eps)  
[PDF of template](https://github.com/anjavdl/PHY517_AST443/blob/master/proposals/proposal_template_archival.pdf)

Note that at most 1 page can be used for the scientific justification. The other pages may be used for figures, tables, and object list. You have to use an 11-pt font, 1-inch margins, and single spacing, otherwise your proposal will be disqualified!  Make sure to submit your proposal by the deadline - late submissions cannot be accepted!

### Blind review

The proposal review will be blinded - for the PI and CoIs, list only your SBU IDs, no names!

### Time Allocation Committee

For the Time Allocation Committee (TAC), you will be asked to read and evaluate all other proposals.  You will be primary referee for one proposal, and secondary referee for another.  The primary and secondary referee will lead the discussion of each proposal; we will then assign final scores by secret ballot.

### Lab 3

From the final ranking of proposals, your group will conduct the proposal that was ranked highest.  E.g. if your proposal ranked 5th, and your lab-mates ranked 2nd and 7th, you all will do the project that was ranked 2nd.

### Example proposals

Here are four successful example proposals:
* [Hobby Eberly Telescope, spectroscopy](https://drive.google.com/file/d/1PdCJC7Gk7JcBA8djpQuMwzNUrvGK-gYS/view?usp=sharing)
* [Lick Observatory, imaging](https://drive.google.com/file/d/1P0lDsrAL_GuWGQRu8-XOs4uWBAimzpfz/view?usp=sharing)
* [ESO, spectroscopy](https://drive.google.com/file/d/1WA0ezrxZcQ8EoT_ZfUAZWJsealOk8MT-/view?usp=sharing)
* [NOAO, imaging](https://drive.google.com/file/d/1hpquzuGVHe-546wfbmKld1j4tR3DGJ2r/view?usp=sharing)
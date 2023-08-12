# Lab reports

Lab reports are to be written in the style of a scientific journal article (Labs 2 and 3), or as a jupyter notebook (Labs 1).
Lab 2 and 3 also require each a jupyter notebook that reproduces all the figures and data.
Each student has to hand in their own lab report.  
Code and plots can be the same within a lab group; however, the description has to be entirely your own.

For both types of reports, the aim it to provide a _complete_ description of your work.  I.e. somebody who reads the report should be able to understand exactly _what_ you did, and _why_ you dit it, and - if you handed them your data - implement the same analysis steps and arrive at the same results.

Please send the report as pdf file *by e-mail* to the instructor (only).  Name the report as ``123456789_LabX_123456788_123456787.pdf``, replacing ``12345678?`` with your SBU ID, resp. your co-author's SBU ID, and the ``X`` with the Lab number.

# Paper-style lab reports

Paper-style lab reports have to be written in [Latex](https://github.com/sibirrer/PHY517_AST443/wiki/LaTeX) with the AASTeX template. 
The structure should be as follows (with examples referring to the Exoplanet Transit Lab):

### Title

Titles need to be descriptive.  "Lab 2 report" is not descriptive, state what you actually did.  E.g. for Lab 2, the title should contain the words "exoplanet", "transit" and the name of the target.

### Author List

Remember to use SBU IDs only for anonymous reports.  List your ID first, then those of your co-author(s).  Make sure to add your affiliations; ours is:    
*Department of Physics and Astronomy, Stony Brook University, Stony Brook, NY 11794, USA*

### Abstract

The abstract is your "30 second elevator speech" to somebody with a similar physics/astronomy background as yourself.  It is **NOT** the introduction.  
Make sure to include pertinent information about what you did (e.g. again "exoplanet", "transit" and the name of the target, as well as observatory name, date of observations, and the filter used), the results you obtained (e.g. the results for the measured transit depth, with uncertainty, as well as results on the duration and timing), and a statement whether these agree with expectations / results in the literature.

### Introduction

The introduction is the place where you need to describe the background and the motivation for you measurement, and a brief preview of your work.  
Start with the big picture (e.g. what are exoplanets?  Why are they interesting?).  Briefly describe what is known about your target.  
State what you are planning to do in the lab / report, e.g. confirm the predicted transit, measure the transit depth (+planet radius), as well as its timing.  
The last paragraph of the introduction is a brief outline of the paper, e.g. "In Section 2, we ..."

### Target selection

Can be its own section, or part of the introduction.

### Section:  "Data" / "Observations"

Describe how you acquired your data, and describe them.  You need to include the observatory name, the date of the observations, general conditions (clouds, moon), and any issues that you encountered (e.g. a focus shift).  
You generally also should include a table of observations that summarizes the data that you acquired. 
It should state e.g. the number of exposures, the exposure time, the filter, whether auto-dark was on or off.  
It is a good idea to include the calibration data here, as well.  (Remember that table captions go on top of a table, not below.)

### "Data Analysis" / "Data Reduction"

Describe how you analyzed the original data, in detail.  
E.g. state how you processed and applied the calibration data (note that "applying" the flat-field is too vague), your steps for astrometric calibration, running Source extractor, concatenating the lightcurve and correcting for atmospheric variability with the reference stars.  
Make sure to include pertinent figures that support the description, e.g. an image with the target star and reference stars labeled (and including a compass and scale bar), an image that illustrates your choice of photometric aperture, the lightcurves of the reference stars, and the calibrated lightcurve of the target star.

### "Results" -- note that there can be several (sub-)sections, e.g. "Transit Depth", "Transit Duration and Timing"

Describe your science measurements on the derived data (here, the lightcurve), and the results.  
Where available, state how your results compare to the literature.  Do **NOT** split up things unnecessarily into the analysis vs. results section, but rather make sure to keep a red thread.  
Example:  when describing your measurement of the transit depth, the measurement process (starting from the measured lightcurve), the result, and the comparison to the literature should all be within the same (sub-)section.

### "Summary" / "Discussion" / "Conclusion"  (or mix & match!)

In the last section, briefly summarize what you did, and your results (include the measured values and uncertainties).  (Re-)state how they compare to the literature.  Discuss any issues that you encountered, and how they might have affected your results.

### References

Make sure to use [BiBTeX](https://github.com/sibirrer/PHY517_AST443/wiki/LaTeX) to manage your citations; it will automatically produce the References section.

### Appendix

Extra stuff goes here.

Note: You are required to submit your code (e.g. in a notebook) along with your lab report.

# Notebook-style lab reports

Notebook-style reports should be written in the style of a tutorial, e.g. imagine you are instructing another student on how to work with the data in the lab.  
Note that we do **NOT** want to read your code (though we might need to in case your description is unclear).
The notebook should have a clear and logical workflow, should be cleaned and tidied up of un-used code, and without duplication of code as good as possible.

Title and author list are as for a paper-style report.

A notebook-style report does not need an abstract or introduction (though you're welcome to add them if you want).

The report will be composed of many small sub-sections. The structure should be as following:
- A markdown box which discusses what the goal of this subsection is, and how you are going to achieve this.  If the lab has subsection labels, please make sure to include the number (e.g. 4.1, part 1.).  Summarize the task at hand, and state _how_ you are going to do this. 
E.g. this is where you would state what the read noise is, and how you are going to measure read noise.
- A code box which does what you just described, and outputs (a) plot(s), number or other deliverable.
- A markdown box which summarizes the result (remember to use the correct number of scientific digits!) and places it into context (e.g. comparison to literature).

Note that notebook-style reports have to be submitted as pdfs.  One way of creating a pdf from the notebook is the "Print Preview" menu.  
Make sure that the pdf is complete, and none of your boxes got cut off!

# General guidance

- Make sure to understand your analysis.  It’s obvious when you don’t, and we will take points off.
- Your paper has to contain all information necessary to reproduce your analysis and your results.
- Write your report like a scientific paper: every sentence has to be precise and meaningful. 
Be concise in your language, don't use too much fluff.  Write in proper English.

# Resources

- [How to write and develop your astronomy research paper](https://arxiv.org/abs/2110.05503)
- [AAS Style Guide](https://journals.aas.org/aas-style-guide/)
- [LSST DESC Style Guide](https://github.com/LSSTDESC/Style_Guide/raw/compiled/Style_Guide.pdf)


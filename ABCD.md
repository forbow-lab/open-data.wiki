# [Adolescent Brain Cognitive Development Study](https://abcdstudy.org/)

### Description:

> The Adolescent Brain Cognitive Development (ABCD) Study® is the largest long-term study of brain development and child health in the United States. The National Institutes of Health (NIH) funded leading researchers in the fields of adolescent development and neuroscience to conduct this ambitious project. The ABCD Research Consortium consists of a Coordinating Center, a Data Analysis, Informatics & Resource Center, and __21__ research sites across the country (see map), which have invited __11,878 children ages 9-10__ to join the study. Researchers will track their biological and behavioral development through adolescence into young adulthood.

* ABCD [course](https://www.abcd-repronim.org/syllabus.html)
* Neuroimaging [lectures](https://abcd-repronim.github.io/materials/week-4/)

### Citations:

* [Casey, B. J., Cannonier, T., Conley, M. I., Cohen, A. O., Barch, D. M., Heitzeg, M. M., Soules, M. E., Teslovich, T., Dellarco, D. V., Garavan, H., Orr, C. A., Wager, T. D., Banich, M. T., Speer, N. K., Sutherland, M. T., Riedel, M. C., Dick, A. S., Bjork, J. M., Thomas, K. M., … ABCD Imaging Acquisition Workgroup. (2018). The Adolescent Brain Cognitive Development (ABCD) study: Imaging acquisition across 21 sites. Developmental Cognitive Neuroscience, 32, 43–54.](https://www.sciencedirect.com/science/article/pii/S1878929317301214)
* [Hagler, D. J., Hatton, S., Cornejo, M. D., Makowski, C., Fair, D. A., Dick, A. S., Sutherland, M. T., Casey, B. J., Barch, D. M., Harms, M. P., Watts, R., Bjork, J. M., Garavan, H. P., Hilmer, L., Pung, C. J., Sicat, C. S., Kuperman, J., Bartsch, H., Xue, F., … Dale, A. M. (2018). Image processing and analysis methods for the Adolescent Brain Cognitive Development Study. NeuroImage, 202, 457739.](https://www.sciencedirect.com/science/article/abs/pii/S1053811919306822?via%3Dihub)


### Data access:

* [NDA ABCD](https://nda.nih.gov/abcd)
* access renewed 2021-07-01

### RDS file:

* Formatted [RDS](https://nda.nih.gov/study.html?id=1042) file for working directly in `R`
* It is approximately 6.1 GB, 54594 rows,  and includes following 6 events:
  * Baseline: 11878,
  * 1 year: 11235,
  * 2 year: 6571,
  * 6-month:  11398,
  * 18-month:9911,
  * 30-month: 3601
* As of this writing, there are `70376` columns (variables). All tables used to merge are directly from DAIRC instead of NDA data repository for ABCD release 3.0. 

**Accessing RDS file**

1.	Go to [RDS download site](https://nda.nih.gov/study.html?id=1042)
2.	Click on the Release Notes or RDS folder. 
3.	Provide login and password to download.
4.	Uncompress the downloaded folder.
5.	To read RDS: `dat <- readRDS("nda3.0.Rds")`

---

### QC notes:

|     ABCD Recommended   Imaging Inclusion      |     abcd_imgincl01        |
|-----------------------------------------------|---------------------------|
|     ABCD MRI QC Raw   Part 1                  |     mriqc102              |
|     ABCD MRI QC Raw   Part 2                  |     mriqcp202             |
|     ABCD MRI QC Raw   Part 3                  |     mriqcp302             |
|     FreeSurfer QC                             |     freesqc01             |
|     ABCD dMRI Post   Processing QC            |     dmriqc01              |
|     Manual fMRI   Post-Processing QC          |     fmriqc01              |
|     Automated   Post-Processing QC Metrics    |     abcd_auto_postqc01    |


**MRI raw QC**

* 0 = reject, 1 = Accept
* Same with FreeSurfer, etc
* 0-3 absent to severe for artifact types
* Manual fMRI: covers 10% of subject and mainly internal QC measure

**ABCD recommendations for inclusion**

* T1w data meets all criteria for inclusion
* imgincl_t1w_include = 1
* imgincl_t2w_include = 1
* dMRI has 9 checks imgincl_dmri_include = 1

---

### Imaging data dictionary

Structural MRI links:

* data dictionary [sMRI part 1](https://nda.nih.gov/data_structure.html?short_name=abcd_smrip101)
    * desikan
* data dictionary [sMRI part 2](https://nda.nih.gov/data_structure.html?short_name=abcd_smrip201)
    * other

---

### Notes:

* Access renewed 2021-07-01
* More documents found at `Neuroimaging\open-data`

---

Watch for fMRI prep derivatives at this [link](https://osf.io/89pyd/):

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">The ABCC provides a community share for ABCD derived neuroimaging data. We currently have ABCD dataset processed:<br>1) ABCD-BIDS (<a href="https://t.co/6VnyPAjd4W">https://t.co/6VnyPAjd4W</a> ) out now!<br>2) fmriprep (<a href="https://t.co/4r6TDH87v1">https://t.co/4r6TDH87v1</a>)  coming soon!<br>3) QSIprep (<a href="https://t.co/9gMeok5Lmu">https://t.co/9gMeok5Lmu</a>) coming soon!</p>&mdash; Eric J Feczko (@EricFeczko) <a href="https://twitter.com/EricFeczko/status/1414723805747032067?ref_src=twsrc%5Etfw">July 12, 2021</a></blockquote> 

---

### To-do:

- [x] Update wiki and main page, include links to course
- [x] Acquire latest RDS file
- [x] Check load ram usage: 28GB
- [x] Plot age range: 8.9 years to 13.75 years
- [x] Check Desikan atlas name conventions
- [ ] Acquire release 4.0


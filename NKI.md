# The NKI-Rockland Sample
**Enhanced Nathan Kline Institute** - Rockland Sample.
A Model for Accelerating the Pace of Discovery Science in Psychiatry.

**Description:** Large-scale (N > 1000) community sample of participants across the lifespan. Measures include a wide array of physiological and psychological assessments, genetic information, and advanced neuroimaging. Ages (ages 6-85 years old): Sample [characteristics](http://fcon_1000.projects.nitrc.org/indi/enhanced/demo.html), [imaging protocol](http://fcon_1000.projects.nitrc.org/indi/enhanced/mri_protocol.html).

**Citation:** [Nooner, K. B., Colcombe, S. J., Tobe, R. H., Mennes, M., Benedict, M. M., Moreno, A. L., Panek, L. J., Brown, S., Zavitz, S. T., Li, Q., Sikka, S., Gutman, D., Bangaru, S., Schlachter, R. T., Kamiel, S. M., Anwar, A. R., Hinz, C. M., Kaplan, M. S., Rachlin, A. B., … Milham, M. P. (2012). The NKI-Rockland Sample: A Model for Accelerating the Pace of Discovery Science in Psychiatry. Frontiers in Neuroscience, 6, 152.](https://pubmed.ncbi.nlm.nih.gov/23087608/)

* Phase I: 250 pilot
* Phase II: Introduction of multiband inspired by HCP; A key innovation of the second phase NKI-RS is the implementation of fast repetition time (0.645 and 1.4 s TR) and high-resolution (3 and 2 mm isotropic voxels) multiband R-fMRI (10 min per scan)


**Raw data:**

* [Instructions](http://fcon_1000.projects.nitrc.org/indi/enhanced/neurodata.html)
* `s3://fcp-indi/data/Projects/RocklandSample/RawDataBIDSLatest`
* N = 1334 | BIDS: 1.0.0 | No fMRI prep


**Phenotypic data:**

* Accessing the Full Phenotypic NKI-RS Releases — Nathan Kline Institute - [Rockland Sample documentation](http://fcon_1000.projects.nitrc.org/indi/enhanced/phenotypicdata.html)
* http://fcon_1000.projects.nitrc.org/indi/enhanced/aws_links.csv
* Paperwork  + LORIS or COINS



**Notes:**

> “TR = 645msec (3mm isotropic voxels, 10 minutes) to provide optimal temporal resolution and another with TR = 1400msec (2mm isotropic voxels, 10 minutes) to provide optimal spatial resolution. A standard EPI sequence (TR = 2500msec, 3mm isotropic voxels, 5 minutes) is included also for reference.”

* QC check was done on [1400ms](http://fcon_1000.projects.nitrc.org/indi/enhanced/qc.html) data…
* Several papers including [one on brain age](https://www.sciencedirect.com/science/article/abs/pii/S1053811916306103?via%3Dihub) used [*645ms* func data.](https://ars.els-cdn.com/content/image/1-s2.0-S1053811916306103-mmc1.pdf)



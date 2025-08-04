# Welcome to the processing-phtoz-catalogs wiki

Here are some information and physical features extracted from the catalogs in Zou+ 2022 <https://ui.adsabs.harvard.edu/abs/2022RAA....22f5001Z/abstract>

## Fundamental Properties

We check some properties described in the paper.

phtoz Distribution:![alt text](<Photoz Distribution.png>)
![alt text](<Number of photoz's.png>)

specz Distribution:![alt text](<Specz Distribution.png>)
![alt text](<Number of specz's.png>)

It's clearly shown here that HSC is the deepest survey among all three.

Mass Distribution:![alt text](<Stellar Mass Distribution.png>)

## Details for DESI

Then we focus on the DESI catalog for some detailed features

### Redshifts

photoz accuracy:![alt text](<photo_z vs spec_z.png>)
![alt text](<photo_z vs spec_z (filtered).png>)
![alt text](<photo_z vs spec_z (discarded).png>)

As is described in the paper, photoz's with an error over 0.1(z_photo+1) are removed when they make the scattter plot. The plot labled with 'discarded' here shows these points that has been removed. Since the points with such large errors are only a small fraction of the total data (18,393/2,712,683), hardly any difference can be seen before/after filtering.

### Stellar Mass

Overall stellar mass distribution:
![alt text](<Stellar Mass Distribution (galaxies with z_spec vs all galaxies).png>)

Spectroscopic redshifts tend to look at more massive galaxies. The reason might be that more massive means brighter, and easier to obtain spectra. There should always be more galaxies in the lower mass region, so the catalog is actually incomplete.

### Relation between mass and redshifts

We divide $0<z<1$ into 10 subsets, each with a length of 0.1. Then we plot the mass distribution in each subsets to see how the redshifts (we do this to both photoz and specz) influences the mass distribution:
![alt text](<Stellar Mass Distribution classified with z_photo.png>)
![alt text](<Stellar Mass Distribution classified with z_spec.png>)
Here we can see that higher redshifts generally means more mass. A possible explanation is that galaxies with higher redshifts are farther away from us, and have to be brighter to be seen, which also means more massive.

To examine individual galaxies in details, we pick out top 100 massive galaxies in $0<z<0.1$ and plot their stellar mass and redshift distribution:
![alt text](<masses of top100 massive galaxies.png>)
![alt text](<redshifts of top100 massive galaxies.png>)
Since the galaxies with specz's are a subset of those with photoz's, the top 100 massive galaxies with specz's are less heavy than those with photoz's, as is shown in the first histogram.
